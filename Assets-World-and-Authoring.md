# Assets, World & Authoring

Atlantis separates offline deterministic assets, live editable authoring documents, and the flat baked Runtime ECS into three strictly isolated modules:

1. **Asset System (`src/asset_system/`)** — Core-only deterministic cook/decode, 128-bit GUID catalog, and lossless scene serialization.
2. **Authoring (`src/authoring/`)** — Live editable 3D scene document with copy-and-validate transactions, tracked apply, guarded save, Prefabs, and crash recovery. *(UI documents use the parallel pure-managed `Atlantis.Ui.Authoring` session — see [UI System](UI-System).)*
3. **World (`src/world/`)** — Flat 16 KiB Archetype/Chunk Runtime ECS (`BakedScene`) and GUID-addressed `RuntimeWorldAccess`.

---

## 1. Deterministic Asset Formats & GUID Catalog

Every cooked runtime artifact is little-endian, written atomically (temp + rename), and validated independently at cook time and decode time.

| Asset Type | Extension | Summary |
|---|---|---|
| **Static Mesh** | `.amesh` | Position, color, UV0, unit normal, tangent, `uint16`/`uint32` indices (Spec 0039). |
| **Scene Graph** | `.ascene` | Validated node hierarchy (`Transform`, `Camera`, `Renderable`, `Light`, post-processing, environment, Prefabs). `decodeScene()` is the sole constructor of `ValidatedSceneData`. |
| **Texture** | `.atex` | `Rgba8Srgb`/`Rgba8Unorm` PNGs and full mip-chain **BC7 DDS** passthrough (`.atex` v3). |
| **Material** | `.amat` | Closed `MaterialKind` (`UnlitTextured`..`PbrAnisotropic`), alpha modes, emissive HDR, texture GUIDs, samplers. |
| **Environment** | `.aenv` | Prefiltered IBL diffuse irradiance, cubemap-pyramid specular (v3 Smith-Joint GGX), sky radiance, BRDF LUT. |
| **Skin & Animation** | `.askin` / `.aanim` / `.clipmeta.json` / `.anim*.json` | Companion glTF 2.0 skeletal rig and keyframe tracks (Spec 0211) driving GPU vertex skinning (Spec 0251), plus Animation V1 + V1.1 persistent `(SourceGuid, ClipId)` libraries (`atlantis.anim_library/1`), canonical `.clipmeta.json` metadata (`atlantis.anim_clip_meta/1`), controllers (`atlantis.anim_controller/1`), override maps, character bindings, dependency manifests (`atlantis.anim_dependencies/1`), and standalone packages (`atlantis.anim_package/1`, Specs 0271–0315 — see [Animation System](Animation-System)). |
| **UI Font & Screens** | `.afont` / `.ui.json` | Deterministic SHA-256 CJK/ASCII RGBA8 font atlases (`atlantis_font_baker`) and declarative UI documents/components/themes/catalogs (`atlantis.ui/1`, Specs 0237–0268). |
| **Gameplay Sidecar** | `.scene_components.json` | Per-scene `atlantis.scene_components/1` `[AtlantisComponent]` & `BoxCollider`/`TriggerBox` data validated zero-load against PE metadata (Specs 0218, 0221). |

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_ofl_atlas.webp" alt="SIL OFL 1.1 NotoSansSC deterministic .afont atlas" width="760"/>
</p>
<p align="center"><em>Deterministic <code>.afont/1</code> SIL OFL 1.1 atlas baked by <code>atlantis_font_baker</code> for zero-OS-dependency CJK/ASCII rendering.</em></p>

- **Stable Identity (`AssetGuid` / `EntityGuid`)**: 128-bit RFC 9562 UUIDs persist from `.scene` source into the Runtime World boundary (`AssetId` 64-bit derived deterministically).
- **Catalog & `AssetConnection`**: `atlantis_asset_cooker --kind=assemble-catalog` merges hand-authored and imported fragments into `asset_catalog.txt`. Runtime's executable-private `AssetHost` serves read-only `assets.list`/`get`, thumbnails, static groups, and Prefabs uniformly across CLI, SDKs, Editor, and MCP.

---

## 2. Offline Host-Only Tools (`src/tools/`)

| Executable | Purpose |
|---|---|
| **`atlantis_shader_compiler`** | Invokes `slangc` + mandatory `spirv-val`, transforms reflection JSON, validates descriptor contracts, and emits `shader_manifest.json` + `.spv` atomically. |
| **`atlantis_asset_cooker`** | Cooks meshes, scenes, textures (PNG/BC7 DDS), materials, and `.aenv` v3; supports `assemble-catalog`, `lookup`, `mint-guid`, and per-GUID `--stamp` incremental cooking. |
| **`atlantis_gltf_importer`** | Parses glTF 2.0 `.gltf` and native binary **`.glb`** (Spec 0240, extracting embedded images) + skeletal skins/animations (Spec 0211), overlays, structural reimport reviews, persistent `(SourceGuid, ClipId)` libraries (`--existing-library`, `artifactPath`/`contentHash`), and meshless animation-only appends (`--append-to-library [--source-guid]`, Specs 0273, 0303, 0315). |
| **`atlantis_font_baker`** | Bakes TTF/OTF fonts via `stb_truetype` into deterministic SHA-256 `.afont/1` manifests and RGBA8 PNG atlas pages (Spec 0238). |
| **`atlantis_sdk_codegen`** | Generates staleness-checked C++ (`generated/world.h`) and C# (`Generated/World.g.cs`) typed bindings from schema tables. |
| **`atlantis_project` & `atlantis_doctor`** | CMake-free standalone game CLI (`create / build / run / test / check / import-gltf / publish` for Windows & Android) with incremental UI/animation/asset stamp caching, sibling `*.anim.gltf` auto-append cooking, authoring-binary publish isolation, and prerequisite diagnostics (Specs 0203, 0206, 0209, 0223, 0245, 0305, 0315). |

---

## 3. Schema Reflection, Runtime ECS Bake & Authoring Session

```mermaid
flowchart LR
    Src[".scene Source"] --> AuthDoc["AuthoringDocument<br/>(Hierarchy · Local TRS · Prefabs)"]
    AuthDoc -- "serializeSceneSource()<br/>+ cookSceneSource()" --> Validated["ValidatedSceneData"]
    Validated -- "bakeScene()" --> Baked["BakedScene<br/>(16 KiB ECS Chunks + EntityGuidMap)"]
    Baked --> Access["RuntimeWorldAccess<br/>(O(1) Hash + Bulk Fast Path)"]
    Baked --> Extract["Renderer Frame Extraction"]
```

- **Schema & Reflection (`atlantis::schema`, Specs 0048–0049)**: `worldSchema()`, `assetSystemSchema()`, and `sceneSchema()` describe all types, fields, enums, and asset reference constraints generically — CLI, Inspector, SDKs, and MCP never hardcode per-component RPC verbs.
- **Archetype/Chunk ECS & `RuntimeWorldAccess` (Specs 0050–0053, 0227)**: 16 KiB SoA chunks with generational `ecs::EntityId`, `O(1)` GUID hash lookup, owner direct bulk transform fast path (`live_batch_transform_10k` ~`1.25 ms/f`), closed command set (`Create/Destroy/Add/Remove/SetProperty`), atomic shadow-validated transactions, and non-reactive `drainEvents` / `drainFailures`.
- **Live `AuthoringSession` (`src/authoring/`, Specs 0065, 0083, 0112, 0132–0133)**:
  - **Lossless Round-Trip & Atomic Validation**: Shortest round-trip floats; copy-and-validate transactions keep or refuse whole (`authoring.drainFailures`).
  - **Correlated Tracked Apply**: `authoring.applyTracked` cooks in memory and swaps Runtime cleanly at the frame boundary (`sceneGeneration++`), polled via `authoring.applyStatus` without losing document history on failure.
  - **Guarded Save, Recovery & Static Prefabs**: `(documentId, documentRevision)` optimistic guards (`saveIfCurrent` / `reopenIfCurrent`), writable `saveAs` for imported scenes, crash-recovery snapshots, and `createPrefab` / `updatePrefab` / `syncPrefab` / `replayPrefab`.
