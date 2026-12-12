# Assets, World & Authoring

Atlantis maintains a crisp three-stage data architecture:

1. **Asset System (`src/asset_system/`)** — Deterministic, CPU-only authoring sources, GUID catalog, lossless scene serializer, and binary runtime artifacts.
2. **Authoring (`src/authoring/`)** — Live editable scene document with transactional validation, tracked Runtime apply, guarded atomic save, Prefabs, and crash recovery.
3. **World (`src/world/`)** — Baked, flat 16 KiB Archetype/Chunk Runtime ECS and the GUID-addressed `RuntimeWorldAccess` boundary.

---

## 1. Deterministic Asset Pipeline

`Atlantis::AssetSystem` depends **only on `Atlantis::Core`** (no RHI, Renderer, World, or Platform dependencies). Every cooked runtime artifact is unconditionally little-endian, written atomically (write-to-temp then rename), and validated independently at both cook time and decode time.

### Supported Asset Types

| Asset Type | Binary Extension | Metadata Sidecar | Summary |
|---|---|---|---|
| **Static Mesh** | `.amesh` | `.amesh.meta.txt` | Position, color, UV0, validated unit object-space normal, and tangent attributes; supports `uint16` and `uint32` indices (Spec 0039). |
| **Scene Graph** | `.ascene` | `.ascene.meta.txt` | Validated node hierarchy (`Transform`, `Camera`, `Renderable`, `Light`, fog, bloom, post-processing, environment, Prefab bindings). `decodeScene()` is the sole constructor of `ValidatedSceneData`. |
| **Texture** | `.atex` | `.atex.meta.txt` | `Rgba8Srgb`, `Rgba8Unorm`, and BC7 block-compressed textures with full DDS mip-chain passthrough (`.atex` v3). |
| **Material** | `.amat` | `.amat.meta.txt` | Closed `MaterialKind` enum (`UnlitTextured` through `PbrAnisotropic`), factors, alpha mode/cutoff, emissive factor, texture GUID references, and sampler parameters. |
| **Environment** | `.aenv` | `.aenv.meta.txt` | Preprocessed IBL diffuse irradiance, specular prefiltered cubemap, sky radiance, and BRDF LUT. |

### Stable Identity & Asset Catalog (Spec 0047)

- **`AssetGuid`** (128-bit RFC 9562 UUID): Permanently identifies every asset across sessions and rebuilds. `AssetId` (64-bit) is derived deterministically from the GUID.
- **`EntityGuid`** (128-bit RFC 9562 UUID): Persists stable node/entity identity from authoring `.scene` files all the way into the Runtime World boundary.
- **Asset Catalog (`asset_catalog.txt`)**: At build time, `atlantis_finalize_asset_catalog()` runs `atlantis_asset_cooker --kind=assemble-catalog` to merge all hand-authored catalog entries and imported glTF fragments into a single GUID-keyed build catalog (plus a closure catalog for Android packaging).
- **Read-Only `AssetConnection` (Spec 0081 / ADR-0143)**: `atlantis_runtime`'s executable-private `AssetHost` projects the cooked catalog once on first query and serves `assets.list`, `assets.get`, content metrics, mesh/material previews, static glTF groups, Prefabs, and project scans uniformly to CLI, C++/C# SDKs, Editor, and MCP.

---

## 2. Offline Build-Time Tools (`src/tools/`)

All four tools under `src/tools/` are **host-only** (built on Windows, never on Android):

| Tool Executable | Purpose |
|---|---|
| **`atlantis_shader_compiler`** | Invokes Vulkan SDK's `slangc` and mandatory `spirv-val`, transforms Slang reflection JSON into Atlantis's versioned `ReflectionMetadata`, validates descriptor contracts, and publishes `.vert.spv`, `.frag.spv`, and `.refl.json` atomically. |
| **`atlantis_asset_cooker`** | Cooks static meshes, scenes, textures (decoding PNGs via `stb_image` or passing through BC7 DDS mip chains), materials, and environments; supports `--kind=assemble-catalog`, `lookup`, `mint-guid`, and cook-manifest modes. |
| **`atlantis_gltf_importer`** | Parses glTF 2.0 (`.gltf`/`.glb` via `cgltf`), maps meshes/materials/textures/hierarchy into Atlantis assets, supports committed `--overlay` files (camera, lights, fog, bloom — used by Bistro), and supports managed static glTF group import & structural reimport review. |
| **`atlantis_sdk_codegen`** | Generates committed typed C++ (`src/gameplay_sdk/include/atlantis/gameplay/generated/world.h`) and C# (`src/csharp/Atlantis.Gameplay/Generated/World.g.cs`) component bindings from the schema descriptor tables. Staleness tests fail if tables change without regeneration. |

---

## 3. Schema & Reflection Foundation (`atlantis::schema`)

Introduced in [Spec 0048](https://github.com/slmao/Atlantis/blob/main/docs/specs/0048-schema-reflection-foundation.md) and [Spec 0049](https://github.com/slmao/Atlantis/blob/main/docs/specs/0049-schema-driven-authoring-scene.md):

- **Core Vocabulary**: Dependency-free `TypeId`, `FieldId`, `TypeDescriptor`, `FieldDescriptor`, `EnumDescriptor`, field flags (writable, read-only, asset reference constraints), and per-type `SchemaVersion`.
- **Module-Owned Descriptor Tables**:
  - `worldSchema()` — Describes live Runtime World components (`Transform`, `WorldMatrix`, `Camera`, `Renderable`, `Light`, etc.).
  - `assetSystemSchema()` — Describes asset DTOs (`MaterialAssetData`, sampler enums, GUID reference types).
  - `sceneSchema()` — Describes authoring-scene semantic components and property addresses (`scene::PropertyAddress`), pinned by a semantic fingerprint.
- **No Per-Component Verbs**: Because clients query the live schema over `connection.schema` / `authoring.schema`, the CLI, Editor Inspector, SDKs, and MCP address every property generically via `(EntityGuid, TypeId, FieldId)` without hardcoding component-specific RPC methods.

---

## 4. Runtime ECS & World Bake (`src/world/`)

```mermaid
flowchart LR
    Src[".scene Authoring Source"] --> AuthDoc["AuthoringDocument<br/>(Hierarchy · Local TRS ·<br/>Names · Prefabs)"]
    AuthDoc -- "serializeSceneSource()<br/>+ cookSceneSource()" --> Validated["ValidatedSceneData<br/>(Decoded & Checked)"]
    Validated -- "bakeScene()" --> Baked["BakedScene<br/>(16 KiB Archetype Chunks<br/>+ EntityGuidMap)"]
    Baked --> Access["RuntimeWorldAccess<br/>(Query · Command ·<br/>Event · Transaction)"]
    Baked --> Extract["Runtime Scene Extraction<br/>(DrawItems · Lights · Camera)"]
```

- **Archetype / Chunk ECS (`atlantis::world::ecs`, Spec 0050)**: Single-threaded, additive ECS storing components in 16 KiB SoA chunks keyed by `ComponentType<T>` (`schema::TypeId`), with generational `ecs::EntityId` handles (overflow-safe slot retirement), `query`, `CommandBuffer`, and creation-time `EntityGuidMap`.
- **Scene Bake (`bakeScene()`, Spec 0051)**: Resolves parent–child transforms into flat `world::WorldMatrix` components and populates the ECS deterministically in node order. Runtime frame extraction queries the ECS directly with no redundant per-frame hierarchy walk.
- **`RuntimeWorldAccess` (Specs 0052–0053)**:
  - **Queries**: `findEntity`, `listEntities` (sorted by GUID), `listComponents`, `getProperty`.
  - **Closed Command Set**: `CreateEntity`, `DestroyEntity`, `AddComponent`, `RemoveComponent`, `SetProperty`.
  - **Atomic Transactions (`submitTransaction`)**: Pre-validated against projected shadow state so a transaction commits whole or aborts whole (rollback = never started). Commands are applied at the start of `runFrame()` (or held while the Runtime is paused).
  - **Non-Reactive Drained Events & Failures**: Per-connection pull subscriptions (`EntityCreated`, `EntityDestroyed`, `ComponentAdded`, `ComponentRemoved`, `PropertyChanged`) and ticket-routed `CommandFailure` queues (`drainFailures`).

---

## 5. Live Authoring Session (`src/authoring/`)

`Atlantis Authoring` manages the single open authoring document hosted lazily by `atlantis_runtime` (Specs 0065, 0083, 0112, 0132, 0133):

- **Lossless Round-Trip Serialization**: `serializeSceneSource()` writes shortest round-trip floats and preserves optional camera groups bit-for-bit; `cookSceneToMemory()` refuses any document not representable in source text (`NotRepresentableInSource`).
- **Transactional Validation**: Every authoring transaction runs against a copy of the document, validates against `sceneSchema()` and an in-memory cook, and keeps or refuses the transaction atomically. Refusals are retrieved explicitly via `authoring.drainFailures`.
- **Correlated Tracked Apply (Spec 0083 / ADR-0144)**:
  - `authoring.applyTracked` snapshots the current document revision, hands the cooked `ValidatedSceneData` to Runtime's `requestSceneReload()` sink, and returns a receipt immediately.
  - At the frame swap boundary (after held commands apply), Runtime performs an all-or-nothing scene swap (reusing loaded assets, updating `BakedScene`, re-binding `InProcessEndpoint`, waiting idle before releasing unreferenced GPU resources, and incrementing `sceneGeneration`).
  - Clients poll `authoring.applyStatus` to observe terminal states (`Applied`, failure, or supersession) without losing document history on reload failure.
- **Guarded Persistence & Recovery (Spec 0112)**:
  - `authoring.documentState`, `authoring.saveIfCurrent`, and `authoring.reopenIfCurrent` guard saves and reopens against expected `(documentId, documentRevision)` tokens so stale writes never clobber concurrent edits.
  - Imported scenes (such as `bistro`) can be edited and applied in memory, saved as a new hand-authored scene (`authoring.saveAs`), and never overwrite their generated import source directly.
  - Automatic crash-recovery snapshots (`authoring.recoveryStatus`, `restoreRecovery`, `discardRecovery`) protect unsaved edits across unexpected exits.
- **Static Prefabs (Specs 0132–0133)**:
  - Register committed static subtrees as reusable Prefabs (`authoring.createPrefab`), update a Prefab source from a donor (`updatePrefab`), synchronize/instantiate Prefab roots (`syncPrefab`), and replay exact Prefab snapshots (`replayPrefab`) for lossless undo/redo.
