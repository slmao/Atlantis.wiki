# Engine Architecture

Atlantis enforces **hard compile/link module boundaries** verified by automated include-scanning and NuGet policy CTests. Lower-level modules never leak Vulkan, Win32/Android, or runtime internals upward or across siblings.

---

## 1. Module Dependency Graph (Native C++20 + Managed .NET 10)

```mermaid
flowchart TB
    subgraph ManagedApps["Managed Apps & Tools (.NET 10, outside native graph)"]
        EditorApp["Atlantis Editor App<br/>(Scene + Studio UI + Animation Editor)"]
        MCP["Atlantis MCP<br/>(3D + 9-Tool ui.* + 11-Tool anim.*)"]
        UiCli["Atlantis.Ui.Cli<br/>(SDK-Isolated UI Tool)"]
        AnimCli["Atlantis.Animation.Cli<br/>(Compile · Package · 4-Tier Verify · Release-Check)"]
        CSharpSDK["Atlantis.Gameplay<br/>(Remote C# SDK · 0 NuGet)"]
        UiAuth["Atlantis.Ui.Authoring<br/>(Single-Writer OCC · Batch · Review · 0 NuGet)"]
        AnimAuth["Atlantis.Animation.Authoring<br/>(ProjectIndex · Multi-Doc OCC · Compiler · Simulator · 0 NuGet)"]
        EditorApp --> CSharpSDK
        EditorApp --> UiAuth
        EditorApp --> AnimAuth
        MCP --> CSharpSDK
        MCP --> UiAuth
        MCP --> AnimAuth
        UiCli --> UiAuth
        AnimCli --> AnimAuth
    end

    subgraph ManagedRuntime["Local Managed Game Host (.NET 10 · 0 NuGet)"]
        GameLogic["GameLogic / Launcher<br/>(RuinsAdventure · TimedRacing · RpgInventory)"]
        EngineHost["Atlantis.Engine (+ Generators)<br/>(ECS · Physics · Anim · IUiView)"]
        UiCore["Atlantis.Ui.Core<br/>(17 Widgets · Responsive · Overlays · 0 B Batch)"]
        AndroidHost["Atlantis.Android<br/>(net10.0-android host)"]
        GameLogic --> EngineHost
        GameLogic --> UiCore
        AndroidHost --> EngineHost
        EngineHost --> UiCore
        UiAuth --> UiCore
    end

    subgraph Protocol["Client Boundary & Authoring (C++20)"]
        CLI["Atlantis CLI & atlantis.exe"]
        CppSDK["Atlantis Gameplay SDK (C++)"]
        Remote["Atlantis Remote (atlantis.remote/1)"]
        Authoring["Atlantis Authoring (AuthoringSession)"]
        Connection["Atlantis Connection<br/>(Runtime · Control · Authoring · Assets)"]
        CLI --> Connection
        CppSDK --> Connection
        Remote --> Connection
        Authoring --> Connection
    end

    subgraph RuntimeRoot["Composition Root"]
        CAPI["atlantis_runtime_capi (Pure C11 v1.23)"]
        Runtime["Atlantis Runtime<br/>(atlantis_runtime_host + atlantis_runtime)"]
        CAPI --> Runtime
    end

    subgraph CoreEngine["Core Engine Modules (C++20)"]
        World["Atlantis World (16 KiB ECS · Bake)"]
        AssetSystem["Atlantis Asset System (Cook/Decode · GUIDs)"]
        Renderer["Atlantis Renderer (SceneRenderPipeline · UI Pass)"]
        RenderGraph["Atlantis RenderGraph (Auto Barriers)"]
        ShaderSystem["Atlantis Shader System (Slang -> SPIR-V)"]
        RHI["Atlantis RHI (Backend-Agnostic)"]
        Vulkan["Atlantis Vulkan Backend (Sole Phase 1 Backend)"]
        Platform["Atlantis Platform (Windows / Android + AAudio)"]
        Core["Atlantis Core (Result · Schema · Profile)"]
    end

    CSharpSDK -. "TCP 127.0.0.1<br/>atlantis.remote/1" .-> Remote
    EngineHost -. "P/Invoke (Native/)" .-> CAPI
    Runtime --> Platform & RHI & Vulkan & Renderer & ShaderSystem & AssetSystem & World & Connection
    Runtime -. "exe only" .-> Remote & Authoring
    World --> AssetSystem & Core
    AssetSystem --> Core
    Renderer --> RenderGraph & RHI
    RenderGraph --> RHI
    Vulkan --> RHI
    RHI & Platform & ShaderSystem --> Core
```

---

## 2. Module Inventory & Hard Boundary Rules

### Native Modules (`src/`)

| Module | Responsibility | Enforced Boundary |
|---|---|---|
| **Core** (`src/core/`) | Logging, assertions, `Result<T, E>`, `atlantis::schema`, `ATL_PROFILE_*`. | Zero graphics, OS-windowing, or engine dependencies. |
| **Platform** (`src/platform/`) | Win32 / Android NDK windows (`WS_CHILD`), opaque `NativeWindowHandle`, input, touch, clock, Android AAudio. | Sole owner of OS window headers; zero graphics API knowledge. |
| **RHI** (`src/rhi/`) | Backend-agnostic `Device`, `Presentation`, `RenderTarget`, `CommandList`, `Buffer`, `Texture`, `Pipeline`. | Zero `Vk*` or Platform types in public headers. |
| **Vulkan Backend** (`src/vulkan_backend/`) | Sole Phase 1 GPU backend: dynamic rendering, fatal VVL, growable descriptor pools, private WSI. | Only module permitted to include Vulkan headers or call `vkCmd*`. |
| **RenderGraph** (`src/render_graph/`) | Pass dependency derivation, topological sort, automatic barriers, dynamic rendering scoping. | Core + RHI only; never calls `submit()` or `present()`. |
| **Renderer** (`src/renderer/`) | `SceneRenderPipeline`, Forward/Deferred orchestration, `drawFrame()`, `drawViewportOverlay()`, `drawUiBatches()`. | Core + RHI + RenderGraph only; no Window/Platform/Vulkan. |
| **Shader / Asset System** | Slang→SPIR-V reflection (`src/shader_system/`); deterministic `.amesh`/`.ascene`/`.atex`/`.amat`/`.aenv`/`.askin`/`.aanim` (`src/asset_system/`). | Core-only (`AssetSystem` never depends on `World` or GPU). |
| **World** (`src/world/`) | 16 KiB Archetype/Chunk ECS, `bakeScene()`, and GUID-addressed `RuntimeWorldAccess`. | Core + narrow Asset System value types only. |
| **Connection / Authoring / Remote** | Uniform interfaces (`Runtime`/`Control`/`Authoring`/`Assets`), `AuthoringSession`, and loopback `atlantis.remote/1` RPC. | No Runtime/ECS/GPU coupling; server linked only by `atlantis_runtime`. |
| **Runtime & C ABI** (`src/runtime/`) | Composition root (`atlantis_runtime_host`, `atlantis_runtime`) + pure-C11 **`atlantis_runtime_capi`** (v1.23, `src/runtime/capi/`). | Nothing may depend on `Runtime` except its C ABI facade. |
| **Host-Only Tools** (`src/tools/`) | `atlantis_shader_compiler`, `atlantis_asset_cooker`, `atlantis_gltf_importer`, `atlantis_sdk_codegen`, `atlantis_font_baker`, `atlantis_project`, `atlantis_doctor`. | Windows host-only (never declared on Android). |

### Managed Libraries & Apps (.NET 10)

| Assembly | Directory | Responsibility | Package Policy |
|---|---|---|---|
| **Atlantis.Gameplay** | `src/csharp/Atlantis.Gameplay/` | Remote C# SDK over `atlantis.remote/1` (`World`, `Control`, `Authoring`, `Assets`). | **0 NuGet**, no P/Invoke, no `unsafe`. |
| **Atlantis.Engine** (+ Generators) | `src/csharp/Atlantis.Engine/` | Local C# gameplay host over `atlantis_runtime_capi` (`Native/` quarantined): Roslyn `[AtlantisComponent]`, sparse-set ECS, `PhysicsWorld`, `AnimationGraph`, `AsyncAssetLoader`, `IUiView`, `IPlaytestTrace`. | **0 NuGet** (`check_csharp_rules.cmake`). |
| **Atlantis.Ui.Core** | `src/csharp/Atlantis.Ui.Core/` | Runtime 17-widget UI document/component/theme/catalog/binding/responsive-layout/CJK/overlay/timeline/DnD/gamepad/virtual-list/batch engine. | **0 NuGet**, zero OS/Vulkan deps; ships in games. |
| **Atlantis.Ui.Authoring / Cli** | `src/csharp/Atlantis.Ui.*/` | Single-writer OCC session, locks, batch ops, task-scoped context, preview diff, auto-repair, review queue, loopback server, offline CLI packager & benchmark. | **0 NuGet**; never shipped in published games. |
| **Atlantis.Animation.Authoring / Cli** | `src/csharp/Atlantis.Animation.*/` | `AnimationProjectIndex` (`.clipmeta.json` canonical), single-writer OCC sessions across controllers/clip-metadata/bindings/overrides, skeleton library/reimport diff, compiler/packager (`atlantis.anim_dependencies/1`), deterministic simulator & A/B compare, loopback server (`atlantis.anim.authoring/1`), 4-tier `batch-verify`, and `release-check --isolated-package`. | **0 NuGet**; never referenced by `Atlantis.Engine` or shipped in published games. |
| **Atlantis.Android** | `src/csharp/Atlantis.Android/` | `net10.0-android` host binding `libatlantis_runtime_capi.so` (`arm64-v8a`), touch, lifecycle, APK packaging. | **0 NuGet**. |
| **Atlantis.Editor** (+ Model) | `src/editor_app/` | Avalonia Windows Scene Editor, Studio UI Editor & Animation Editor (`Atlantis.Editor.Model` is 100% Avalonia-free). | Pinned allow-list (`packages.lock.json`). |
| **Atlantis.Mcp** | `src/mcp/Atlantis.Mcp/` | Stdio MCP server exposing 3D tools + mode-gated 9-tool `ui.*` & 11-tool `anim.*` tiers. | Single pinned package (official MCP C# SDK). |

---

## 3. Core Invariants & Phase 1 Scope

### Windowed & Headless Unification (`RenderTarget`)

```mermaid
flowchart LR
    Win["Windows (HWND)"] --> WSI1["VK_KHR_win32_surface"] --> RT["rhi::RenderTarget"]
    And["Android (ANativeWindow)"] --> WSI2["VK_KHR_android_surface"] --> RT
    Off["OffscreenTarget (Headless/Capture)"] --> RT
    RT --> Stack["RenderGraph + Renderer (100% shared)"]
```

- **Authoring Scene ≠ Runtime World ([ADR-0102](https://github.com/slmao/Atlantis/blob/main/docs/adr/0102-authoring-runtime-world-separation-and-scene-bake.md))**: `.scene` source → lossless serialize & in-memory cook → `ValidatedSceneData` → `bakeScene()` → flat 16 KiB ECS chunks (`BakedScene`). Runtime tweaks are disposable; persistent edits commit to `AuthoringSession`, apply at the frame swap point, and save atomically.
- **Single-Threaded Frame Orchestration ([ADR-0004](https://github.com/slmao/Atlantis/blob/main/docs/adr/0004-phase1-threading-baseline.md))**: Event pumping, command/reload swaps, RenderGraph compile, and RHI recording run on one frame thread (only `AsyncAssetLoader`'s CPU read/decode stage runs off-thread before budgeted frame-thread GPU commit).
- **RAII & Explicit Errors**: `PlatformSession` outlives all GPU resources; `Result<T, E>` for recoverable errors; fatal `VkResult` & Vulkan Validation Layers; no global engine singletons beyond log sink and profiling recorder.
- **Phase 1 Constraints**: Vulkan-only backend, mandatory RenderGraph, Windows + Android targets (Linux excluded in Phase 1; GPU-driven rendering, bindless, neural shading, 3DGS, and world-model workloads reserved for future phases).
