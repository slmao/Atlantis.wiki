# Remote Protocol & SDKs

Every external client of Atlantis — the standalone CLI, C++ gameplay clients, C# clients, the Windows Editor, and Atlantis MCP — speaks the exact same wire protocol (**`atlantis.remote/1`**) over loopback TCP, exposing `RuntimeConnection`, `RuntimeControl`, `AuthoringConnection`, and `AssetConnection` with zero protocol-invented semantics.

Full descriptive wire specification: [`docs/architecture/remote_protocol.md`](https://github.com/slmao/Atlantis/blob/main/docs/architecture/remote_protocol.md).

---

## 1. The `atlantis.remote/1` Wire Protocol

### Discovery: Session File

Starting `atlantis_runtime --listen <port>` (`0` for an ephemeral port) binds **`127.0.0.1` only** and writes a single-line JSON session file (default `./.atlantis/runtime.session.json`, or `--session-file <path>`):

```json
{"protocol":"atlantis.remote/1","port":51234,"token":"<32 lowercase hex>","pid":4242,"scene":"<asset GUID>"}
```

When started with `--parent-window <HWND>`, the session file is written once the embedded child window exists and includes `"window": <decimal HWND>`. Clean shutdown removes the file.

### Handshake, Framing & Limits

- **First Request Must Be `hello`**:
  ```json
  {"id":1,"method":"hello","params":{"protocol":"atlantis.remote/1","token":"<token>"}}
  ```
  Success returns `{"id":1,"result":{"protocol":"atlantis.remote/1","scene":"<asset GUID>"}}`. Bad token or protocol closes the socket (`BadToken` / `WrongProtocol`).
- **JSON-Lines Framing**: Compact RFC 8259 JSON, one message per `\n` line.
  - Max request line: **1 MiB** (1,048,576 bytes).
  - Max client response line: **256 MiB**; server per-client write queue cap: **64 MiB**.
- **Envelopes**:
  - Request: `{"id":<id>,"method":"<name>","params":{...}}`
  - Response: `{"id":<id>,"result":<value>}` (in-band boundary results use `{"ok":<val>}` or `{"err":"<ErrorName>"}`)
  - Protocol Error: `{"id":<id>,"error":{"code":"<Code>","message":"<text>"}}` (`BadRequest`, `WrongProtocol`, `BadToken`, `HelloRequired`, `NoControl`, `NoAuthoring`, `NoAssets`)
- **Frame-Boundary Polling**: The server polls after every frame, answers non-blocking queries immediately, and parks `control.step` and `control.captureRenderDoc` until their target frame(s) complete. Pipelined requests are matched by `id`.
- **Byte-Identical Conformance**: Both the C++ codec (`src/remote/`) and the C# codec (`src/csharp/Atlantis.Gameplay/Remote/`) are verified against generated golden vectors in [`tests/csharp/conformance/codec_vectors.jsonl`](https://github.com/slmao/Atlantis/blob/main/tests/csharp/conformance/codec_vectors.jsonl).

### RPC Method Families

| Prefix | Backing Interface | Highlights |
|---|---|---|
| `connection.*` | `RuntimeConnection` | `schema`, `findEntity`, `listEntities`, `listComponents`, `getProperty`, `submit`, `submitTransaction`, `subscribe`, `unsubscribe`, `drainEvents`, `drainFailures` |
| `control.*` | `RuntimeControl` | `status` (including optional `renderDocAttached`), `pause`, `resume`, `step` (with optional PNG capture + `withOverlay`), `captureRenderDoc` (frame-parked `.rdc` capture, Spec 0192), `diagnostics`, `setViewportCamera`, `viewportNavigation`, `setViewportOverlay`, `raycast`, `pickAlignmentFaces`, `viewportVisibility` / `setViewportVisibility`, `pickViewport` / `pickViewportRectangle`, `playtestView`, material/shadow/glass/normal-roughness/metal-environment/render-look diagnostics |
| `authoring.*` | `AuthoringConnection` | `open`, `document`, `documentState`, `schema`, `listNodes`, `listComponents`, `getProperty`, `activeCamera`, `submit`, `submitTransaction`, `subscribe`, `unsubscribe`, `drainEvents`, `drainFailures`, `apply`, `applyTracked`, `applyStatus`, `save`, `saveIfCurrent`, `reopenIfCurrent`, `saveAs`, `createScene`, `createPrefab`, `updatePrefab`, `syncPrefab`, `replayPrefab`, `recoveryStatus`, `restoreRecovery`, `discardRecovery` |
| `assets.*` | `AssetConnection` | `list`, `get`, `contentMetrics`, `staticGroup`, `prefab`, `prefabRevision`, `scanProject`, `projectScanStatus`, `previewMesh`, `previewMeshMaterial`, `materialRead*`/`Save*`/`Status`/`PreviewDraft*`, `import`/`*Import`/`*Status`, `rebuild`/`rebuildStatus`, `renameTexture`/`moveTexture`/`*TextureRemoval`, `staticGroupReimportReview`/`commitStaticGroupReimport` |

---

## 2. C++ Gameplay SDK (`src/gameplay_sdk/`)

`Atlantis::GameplaySdk` (namespace `atlantis::gameplay`, Spec 0057 / ADR-0110 & ADR-0111) is a client library over `RuntimeConnection` that links **Atlantis Connection only** (never World, ECS, Runtime, Platform, RHI, or Vulkan).

### Design Highlights

- **Client-Owned Control Flow**: Game logic runs in your own loop/thread; the SDK adds no runtime callback scheduler, clock, or plugin loader.
- **Two Layers**:
  1. **Reflective Layer (`atlantis::gameplay::World`)**: Queries/sets properties by string path (`"Light.intensity"`, `"Camera.fog.density"`) or `FieldId`, filters entities (`entitiesWith`), reads full `DynamicComponent`s, submits atomic `Transaction`s, subscribes to events (`Subscription`), and drains failures.
  2. **Generated Typed Layer (`atlantis/gameplay/generated/world.h`)**: Strongly typed component structs (`w::Light`, `w::WorldMatrix`, `w::Camera`, `w::Renderable`) and compile-time-checked field handles (`ReadOnlyField` rejects writes at compile time). Generated by `atlantis_sdk_codegen` and verified against the live Runtime schema via `checkCompatible<T>()` once per type.
- **Authoring & Assets Helpers**: Also ships `gameplay/assets.h` (`gameplay::Assets`) and `gameplay/authoring_apply.h`.

### Minimal C++ Example (from [`examples/gameplay_demo/main.cpp`](https://github.com/slmao/Atlantis/blob/main/examples/gameplay_demo/main.cpp))

```cpp
#include <atlantis/gameplay/generated/world.h>
#include <atlantis/gameplay/transaction.h>
#include <atlantis/gameplay/world.h>
#include <atlantis/remote/remote_client.h>

namespace gp = atlantis::gameplay;
namespace w  = atlantis::gameplay::world;

// 1. Discover & connect over atlantis.remote/1
auto info = atlantis::remote::readSessionFile(atlantis::remote::resolveSessionPath(std::nullopt, nullptr));
auto session = atlantis::remote::connectRemote(info.value());

gp::World world(session.value()->connection());
auto& control = session.value()->control();

// 2. Verify generated bindings against the Runtime's live schema
world.checkCompatible<w::Light>();
world.checkCompatible<w::WorldMatrix>();

// 3. Pause, spawn a point light in one atomic transaction, step, and check failures
control.pause();
gp::Transaction tx;
tx.create(beaconGuid)
  .add(beaconGuid, w::Light{w::LightKind::Point, {1.0f, 0.6f, 0.2f}, 4.0f, 4.0f})
  .add(beaconGuid, w::WorldMatrix{ /* identity + translation */ });

auto ticket = world.submit(tx).value();
auto report = control.step({.frames = 1}).value();
auto failures = world.drainFailures(); // verify no refusal for ticket
```

Run the bundled C++ demo against a listening Runtime:

```powershell
.\build\src\runtime\Debug\atlantis_runtime.exe --scene integrated_showcase_demo --listen 0
.\build\examples\gameplay_demo\Debug\atlantis_gameplay_demo.exe
```

---

## 3. C# SDK (`src/csharp/Atlantis.Gameplay/`)

**Atlantis C# SDK** (`Atlantis.Gameplay`, Spec 0058 / ADR-0112 & ADR-0113) brings the identical reflective + typed model to **.NET 10** (`global.json` pinned to `10.0.1xx`):

- **100% Pure Managed Code**: **Zero NuGet dependencies** (`NuGet.config` clears all sources), zero P/Invoke, zero `unsafe` blocks (enforced by `tests/csharp/check_csharp_rules.cmake`).
- **Full Surface on `RemoteSession`**:
  - `new GameplayWorld(session)` — Reflective & typed Runtime World queries, transactions, subscriptions, failure logs (`Generated/World.g.cs` generated via `atlantis_sdk_codegen --lang csharp`).
  - `session.Control` (`RemoteControl`) — Pause, resume, step + capture, RenderDoc `.rdc` frame capture (`CaptureRenderDoc`), viewport camera, raycast, alignment faces, overlays, visibility, playtest, diagnostics.
  - `session.Authoring` (`AuthoringSession`) — Reflective access to `authoring.*` (open, nodes, properties, transactions, tracked apply, guarded save, Prefabs, recovery).
  - `session.Assets` (`AssetSession`) — Read-only cooked catalog queries, previews, static groups, Prefabs, and managed asset jobs.

### Minimal C# Example (from [`examples/csharp/GameplayDemo/Program.cs`](https://github.com/slmao/Atlantis/blob/main/examples/csharp/GameplayDemo/Program.cs))

```csharp
using Atlantis.Gameplay;
using Atlantis.Gameplay.Remote;
using W = Atlantis.Gameplay.World;

string path = SessionFile.Resolve(null);
using RemoteSession session = RemoteSession.Connect(SessionFile.Read(path));

var world = new GameplayWorld(session);
RemoteControl control = session.Control;

// Query typed lights in the running scene
IReadOnlyList<EntityGuid> lights = world.EntitiesWith<W.Light, W.WorldMatrix>();
foreach (EntityGuid entity in lights)
{
    W.Light light = world.Read<W.Light>(entity);
    Console.WriteLine($"{entity}: kind={light.Kind}, intensity={light.Intensity}");
}

// Inspect authoring document state & cooked asset catalog
var doc = session.Authoring.Document();
var catalog = session.Assets.List();
```

Run the bundled C# demo against a listening Runtime:

```powershell
dotnet .\build\csharp\Debug\GameplayDemo\GameplayDemo.dll
```
