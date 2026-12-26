# Remote Protocol & SDKs

Atlantis exposes three clean, versioned integration boundaries depending on whether you are controlling a running 3D engine out-of-process, running high-frequency local C# gameplay, or co-editing declarative UI documents:

```mermaid
flowchart LR
    subgraph OutOfProc["Out-of-Process 3D Clients"]
        CLI["atlantis CLI"]
        Editor["Windows Scene Editor"]
        Mcp3D["Atlantis MCP (3D)"]
        Cpp["C++ Gameplay SDK"]
        CsRem["C# SDK (Atlantis.Gameplay)"]
    end
    subgraph LocalGame["In-Process C# Game Host (0 NuGet)"]
        Game["GameLogic (RuinsAdventure / TimedRacing / RpgInventory)"]
        Eng["Atlantis.Engine (+ Ui.Core)"]
    end
    subgraph UiEdit["UI & Animation Co-Editing Clients"]
        UiEd["Studio UI & Animation Editor"]
        McpUi["Atlantis MCP (ui.* / anim.*)"]
        UiCli["Atlantis.Ui.Cli / Animation.Cli"]
    end

    OutOfProc -- "TCP 127.0.0.1<br/>atlantis.remote/1 (JSON-lines)" --> RT["atlantis_runtime"]
    Game --> Eng -- "Pure C11 P/Invoke<br/>atlantis_runtime_capi v1.23" --> RT
    McpUi & UiCli -- "TCP 127.0.0.1<br/>ui_authoring/1 & anim.authoring/1" --> UiEd
```

---

## 1. The `atlantis.remote/1` Wire Protocol

Full descriptive specification: [`docs/architecture/remote_protocol.md`](https://github.com/slmao/Atlantis/blob/main/docs/architecture/remote_protocol.md).

- **Discovery (`runtime.session.json`)**: `atlantis_runtime --listen <port>` binds `127.0.0.1` only and writes `{"protocol":"atlantis.remote/1","port":...,"token":"<32 hex>","pid":...,"scene":"<guid>"}` (plus `"window": <HWND>` under `--parent-window`).
- **Handshake & Framing**: First request must be `hello` (`protocol` + `token`). Compact RFC 8259 JSON-lines (`\n` delimited; 1 MiB request cap, 256 MiB response cap, 64 MiB server write cap). Frame-boundary polling answers queries immediately and parks `control.step` / `control.captureRenderDoc` until target frames complete.
- **Byte-Identical Conformance**: C++ (`src/remote/`) and C# (`src/csharp/Atlantis.Gameplay/Remote/`) codecs are verified byte-identically against [`tests/csharp/conformance/codec_vectors.jsonl`](https://github.com/slmao/Atlantis/blob/main/tests/csharp/conformance/codec_vectors.jsonl).

| Prefix | Backing Interface | Key Operations |
|---|---|---|
| `connection.*` | `RuntimeConnection` | `schema`, `findEntity`, `listEntities`, `listComponents`, `getProperty`, `submit`, `submitTransaction`, `subscribe`/`drainEvents`, `drainFailures` |
| `control.*` | `RuntimeControl` | `status` (`renderDocAttached`), `pause`/`resume`/`step` (PNG capture), `captureRenderDoc`, `setViewportCamera`, `setViewportOverlay`, `raycast`, `pickAlignmentFaces`, `viewportVisibility`, `playtestView`, diagnostic captures |
| `authoring.*` | `AuthoringConnection` | `open`, `documentState`, `schema`, `listNodes`, `getProperty`, `submitTransaction`, `drainEvents`/`drainFailures`, `applyTracked`/`applyStatus`, `saveIfCurrent`/`saveAs`/`createScene`, `*Prefab`, `*Recovery` |
| `assets.*` | `AssetConnection` | `list`/`get`, `contentMetrics`, `staticGroup`, `prefab`, `scanProject`, `previewMesh*`, `material*`, `*Import*`, `rebuild*` |

---

## 2. Local C# Game Runtime (`Atlantis.Engine` & `atlantis_runtime_capi` v1.23)

For shipped games (`examples/csharp/RuinsAdventure`, `examples/csharp/TimedRacing`, `examples/csharp/RpgInventory`, Android APKs), gameplay runs **in-process** through the additive pure-C11 `atlantis_runtime_capi` v1.23 boundary (`src/runtime/capi/`) wrapped by zero-NuGet **`Atlantis.Engine`** (Specs 0205–0238, 0243, 0251, 0265, 0267, 0271–0315):

- **Fixed-Step & Render-Rate Loop**: Deterministic `IGameModule.OnFixedTick` + render-rate `OnUpdate` (`InterpolationAlpha`), batched transform/lifecycle C ABI fast paths, sparse `atlantis.input_replay/1` headless replay, and `IPlaytestTrace` / `GameplayProfiler`.
- **Zero-NuGet Gameplay Toolkit**: Roslyn `[AtlantisComponent]` source generator, sparse-set `ComponentStore` + zero-alloc `Query<T1..T4>` / `SystemScheduler` / `IEventBus`, deterministic `PhysicsWorld` + `CharacterController`, `EntityBehaviour`, **Animation `V1` + `V1.1`** (`AnimationGraph` / `AnimatorHost` / `AnimationGraphLoader` with load-time `(SourceGuid, ClipId)` compact-index binding, `IAnimationView` + `IAnimationPoseView` v1.14 + `IAnimationLayerView` v1.16 + `atlantis_rt_animation_get_clip_identity` v1.21 + `atlantis_rt_animation_get_stats` v1.23 + 300-tick `AnimatorTraceRecorder`), two-stage `AsyncAssetLoader`, `ISaveStore`, `IAudioView` (XAudio2 / Android AAudio), `IRenderDiagnostics`, and **`IGameContext.Ui`** (`Atlantis.Ui.Core`, `0 B/frame`).

See [`docs/sdk-quickstart.md`](https://github.com/slmao/Atlantis/blob/main/docs/sdk-quickstart.md), [UI System](UI-System), and [Animation System](Animation-System).

---

## 3. Remote C++ & C# SDK Examples (`atlantis.remote/1`)

Both `Atlantis::GameplaySdk` (`src/gameplay_sdk/`, C++20) and `Atlantis.Gameplay` (`src/csharp/Atlantis.Gameplay/`, .NET 10, **0 NuGet**, zero P/Invoke) expose identical reflective and `atlantis_sdk_codegen`-generated typed layers.

<details>
<summary><strong>Click to expand: Minimal C++ Gameplay SDK Example (<code>examples/gameplay_demo</code>)</strong></summary>

```cpp
#include <atlantis/gameplay/generated/world.h>
#include <atlantis/gameplay/transaction.h>
#include <atlantis/gameplay/world.h>
#include <atlantis/remote/remote_client.h>

namespace gp = atlantis::gameplay;
namespace w  = atlantis::gameplay::world;

auto info    = atlantis::remote::readSessionFile(atlantis::remote::resolveSessionPath(std::nullopt, nullptr));
auto session = atlantis::remote::connectRemote(info.value());
gp::World world(session.value()->connection());
auto& control = session.value()->control();

world.checkCompatible<w::Light>();
control.pause();
gp::Transaction tx;
tx.create(beaconGuid).add(beaconGuid, w::Light{w::LightKind::Point, {1.0f, 0.6f, 0.2f}, 4.0f, 4.0f});
auto ticket   = world.submit(tx).value();
auto report   = control.step({.frames = 1}).value();
auto failures = world.drainFailures();
```

</details>

<details>
<summary><strong>Click to expand: Minimal Remote C# SDK Example (<code>examples/csharp/GameplayDemo</code>)</strong></summary>

```csharp
using Atlantis.Gameplay;
using Atlantis.Gameplay.Remote;
using W = Atlantis.Gameplay.World;

using RemoteSession session = RemoteSession.Connect(SessionFile.Read(SessionFile.Resolve(null)));
var world = new GameplayWorld(session);

foreach (EntityGuid entity in world.EntitiesWith<W.Light, W.WorldMatrix>())
{
    W.Light light = world.Read<W.Light>(entity);
    Console.WriteLine($"{entity}: kind={light.Kind}, intensity={light.Intensity}");
}

var doc     = session.Authoring.Document();
var catalog = session.Assets.List();
```

</details>

---

## 4. UI & Animation Authoring Loopbacks (`atlantis.ui_authoring/1` & `atlantis.anim.authoring/1`)

- **`atlantis.ui_authoring/1`**: `Atlantis.Editor --ui` hosts a loopback-only JSON-RPC session (`ui-session.json`) for `Atlantis.Ui.Cli` and `Atlantis.Mcp --ui-session` with single-writer OCC, locks, task-scoped `ui.describe`, per-document review handoff, and preview-only + `AllowSharedTemplateWrites=false` default ceilings (Specs 0237, 0249, 0252, 0254, 0268–0275).
- **`atlantis.anim.authoring/1`**: `AnimationEditorWindow` hosts a parallel loopback-only JSON-RPC session (`anim-session.json`) for `Atlantis.Animation.Cli --session` and `Atlantis.Mcp --anim-session` enforcing single-writer OCC (`expectedRevision`/`StaleRevision`) across `documentKind` (`controller` | `clip` | `binding` | `override`), idempotent `requestId`, narrowing `AnimScope`, human lock guards (`TargetLocked`), `stageForReview` Studio review handoff, and forward-revision selective undo (Specs 0271, 0277–0308; [Animation System](Animation-System)).
