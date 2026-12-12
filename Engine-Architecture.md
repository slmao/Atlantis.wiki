# Engine Architecture

Atlantis is structured around **enforced module boundaries** rather than informal conventions. Include-scanning tests verify that lower-level modules never leak graphics API types, OS handles, or runtime internals into higher-level or sibling modules.

---

## 1. Two Orthogonal Views

Per [ADR-0032](https://github.com/slmao/Atlantis/blob/main/docs/adr/0032-conceptual-architecture-layers-versus-source-module-ownership.md), Atlantis separates its architecture into two complementary lenses:

1. **Conceptual Layers** — Product-level responsibilities from hardware abstraction up to external clients (Games, Editor, CLI, AI Agents).
2. **Source Module Ownership** — Authoritative CMake targets and allowed compile/link edges (`src/`).

```mermaid
flowchart TB
    subgraph Managed["Managed Clients (.NET 10, outside native module graph)"]
        EditorApp["Atlantis Editor App<br/>(Avalonia UI, src/editor_app)"]
        MCP["Atlantis MCP<br/>(stdio server, src/mcp)"]
        CSharpSDK["Atlantis C# SDK<br/>(Atlantis.Gameplay, zero NuGet)"]
        EditorApp --> CSharpSDK
        MCP --> CSharpSDK
    end

    subgraph NativeClients["Native Clients & Tools"]
        CLI["Atlantis CLI & atlantis.exe<br/>(src/cli)"]
        GameplaySDK["Atlantis Gameplay SDK<br/>(src/gameplay_sdk)"]
        ImGuiEditor["Atlantis Editor (frozen debug UI)<br/>(Dear ImGui core, src/editor)"]
        Tools["Atlantis Tools (host-only)<br/>shader_compiler · asset_cooker<br/>gltf_importer · sdk_codegen"]
    end

    subgraph Protocol["Client Boundary & Authoring"]
        Remote["Atlantis Remote<br/>(atlantis.remote/1 TCP JSON-lines)"]
        Authoring["Atlantis Authoring<br/>(AuthoringSession, src/authoring)"]
        Connection["Atlantis Connection<br/>(RuntimeConnection · RuntimeControl<br/>AuthoringConnection · AssetConnection)"]
    end

    subgraph RuntimeRoot["Composition Root"]
        Runtime["Atlantis Runtime<br/>(atlantis_runtime_host + atlantis_runtime)"]
    end

    subgraph CoreEngine["Core Engine Modules"]
        World["Atlantis World<br/>(World · BakedScene · ECS · RuntimeWorldAccess)"]
        AssetSystem["Atlantis Asset System<br/>(Cook/Decode · GUIDs · Catalog · Scene Schema)"]
        Renderer["Atlantis Renderer<br/>(Stateless frame orchestrator)"]
        RenderGraph["Atlantis RenderGraph<br/>(Passes · Dependencies · Auto Barriers)"]
        ShaderSystem["Atlantis Shader System<br/>(Slang -> SPIR-V · Reflection)"]
        RHI["Atlantis RHI<br/>(Backend-agnostic interfaces)"]
        Vulkan["Atlantis Vulkan Backend<br/>(Sole Phase 1 GPU backend + private WSI)"]
        Platform["Atlantis Platform<br/>(Windows / Android windowing & input)"]
        Core["Atlantis Core<br/>(Logging · Assert · Result · Schema · Profile)"]
    end

    CSharpSDK -. "TCP 127.0.0.1<br/>atlantis.remote/1" .-> Remote
    CLI --> Connection
    CLI -. "atlantis.exe" .-> Remote
    GameplaySDK --> Connection
    ImGuiEditor --> Connection
    Remote --> Connection
    Authoring --> Connection
    Authoring --> AssetSystem
    Connection --> World

    Runtime --> Platform
    Runtime --> RHI
    Runtime --> Vulkan
    Runtime --> Renderer
    Runtime --> ShaderSystem
    Runtime --> AssetSystem
    Runtime --> World
    Runtime --> Connection
    Runtime -. "executable only" .-> Remote
    Runtime -. "executable only" .-> Authoring
    Runtime -. "executable only" .-> ImGuiEditor

    World --> AssetSystem
    World --> Core
    AssetSystem --> Core
    Renderer --> RenderGraph
    Renderer --> RHI
    RenderGraph --> RHI
    Vulkan --> RHI
    RHI --> Core
    Platform --> Core
    ShaderSystem --> Core
    Tools --> AssetSystem
    Tools --> ShaderSystem
```

---

## 2. Top-Level Module Inventory

### Native Engine Modules (`src/`)

| Module | Directory / Target | Responsibility | Hard Boundary Rule |
|---|---|---|---|
| **Core** | `src/core/` (`Atlantis::Core`) | Logging, assertions, `Result<T, E>`, `atlantis::schema` vocabulary, `atlantis/profile.h` macros. | Zero graphics, OS-windowing, or engine-module dependencies. |
| **Platform** | `src/platform/` (`Atlantis::Platform`) | OS window lifecycle, child-window hosting (`WS_CHILD`), opaque `NativeWindowHandle`, input events, monotonic clock. | Only module allowed to own Win32 / Android NDK window headers. No graphics API knowledge. |
| **RHI** | `src/rhi/` (`Atlantis::RHI`) | Backend-agnostic GPU interfaces: `Device`, `Presentation`, `RenderTarget`, `CommandList`, `Buffer`, `Texture`, `SampledTexture`, `Sampler`, `Pipeline`, `SubmissionSignal`. | Zero Vulkan (`Vk*`) or Platform types in public headers. |
| **Vulkan Backend** | `src/vulkan_backend/` (`Atlantis::VulkanBackend`) | Sole Phase 1 RHI implementation on Vulkan (Core/Ext dynamic rendering, validation policy, growable descriptor pools up to 7 pools / 508 sets, private WSI surfaces). | Only module permitted to include Vulkan headers or call `vkCmd*`. |
| **RenderGraph** | `src/render_graph/` (`Atlantis::RenderGraph`) | Pass declaration, single-producer dependency derivation, deterministic topological ordering, automatic resource-state barriers, dynamic-rendering attachment scoping. | Depends on Core + RHI only. Never calls `submit()` or `present()`. |
| **Renderer** | `src/renderer/` (`Atlantis::Renderer`) | Stateless frame orchestrator (`drawFrame()`, `drawViewportOverlay()`, post-processing/deferred graph assembly) consuming a caller-supplied `RenderTarget`. | Depends on Core + RHI + RenderGraph only. Never touches Window, Platform, Swapchain, or Vulkan. |
| **Shader System** | `src/shader_system/` (`Atlantis::ShaderSystem`, `Atlantis::ShaderSystemRhiIntegration`) | Slang compilation/reflection metadata schema, descriptor-contract validation, `slangc`/`spirv-val` command builders, and RHI vertex-layout conversion. | Core-only (`ShaderSystem`); only `ShaderSystemRhiIntegration` bridges ShaderSystem + RHI. |
| **Asset System** | `src/asset_system/` (`Atlantis::AssetSystem`) | Deterministic cook/decode for meshes, scenes, textures, materials, environments; 128-bit `AssetGuid`/`EntityGuid`, `AssetCatalog`, `sceneSchema()`, lossless scene serialization. | Core-only. Never depends on World, RHI, Renderer, or Platform (enforced by boundary test). |
| **World** | `src/world/` (`Atlantis::World`) | Legacy slot-map `World` plus additive 16 KiB Archetype/Chunk ECS (`atlantis::world::ecs`), `bakeScene()` → `BakedScene`, and GUID-addressed `RuntimeWorldAccess` (Query/Command/Event/Transaction). | Depends on Core and narrow Asset System types (`AssetId`, `EntityGuid`, `ValidatedSceneData`). No GPU/Platform dependencies. |
| **Connection** | `src/connection/` (`Atlantis::Connection`) | Unified client interfaces: `RuntimeConnection`, `RuntimeControl`, `AuthoringConnection`, `AssetConnection`, `ViewportOverlay`, JSON codec, and client text forms. | Depends on Core, World access/schema headers, and narrow Asset System GUID/address headers. |
| **Authoring** | `src/authoring/` (`Atlantis::Authoring`) | Owns the live `AuthoringSession` (open, copy-and-validate transactions, tracked apply, atomic save, recovery, Prefabs). | Depends on Asset System + Connection only. Hosted only by `atlantis_runtime` executable. |
| **Remote** | `src/remote/` (`atlantis_remote_client`, `atlantis_remote_server`) | Loopback-TCP JSON-lines RPC (`atlantis.remote/1`) carrying Connection calls with zero invented semantics. Private OS socket layer under `src/remote/src/os/`. | Depends on Connection only. Server linked only by `atlantis_runtime` executable. |
| **CLI** | `src/cli/` (`Atlantis::Cli`, `atlantis`) | Command parser, script runner (`--exec`), and standalone `atlantis.exe` client (single-shot + REPL). | Library links Connection only; executable adds `atlantis_remote_client`. |
| **Editor (In-Process)** | `src/editor/` (`Atlantis::Editor`) | Dear ImGui (core-only) in-process debug UI (`atlantis_runtime --editor`). **Frozen at E2**; product editor work targets `Atlantis Editor App`. | Links Connection + Dear ImGui core only; UI headers confined to `src/editor/src/view/`. |
| **Gameplay SDK** | `src/gameplay_sdk/` (`Atlantis::GameplaySdk`) | C++ reflective + schema-generated typed client library (`atlantis::gameplay`). | Links Connection only; generated headers committed and staleness-checked. |
| **Runtime** | `src/runtime/` (`atlantis_runtime_host`, `atlantis_runtime`) | Composition root wiring Platform, Vulkan/RHI, Renderer, Shader System, Asset System, World, Connection, and executable-private hosts (Remote, Authoring, Assets, Benchmark, Gate). | No other module may depend on Runtime. |
| **Tools** | `src/tools/` | Host-only offline CLIs: `atlantis_shader_compiler`, `atlantis_asset_cooker`, `atlantis_gltf_importer`, `atlantis_sdk_codegen`. | Host-only (never built for Android); nothing depends on Tools. |

### Managed Applications & Libraries (.NET 10, outside native graph)

| Component | Directory | Responsibility | Package Policy |
|---|---|---|---|
| **Atlantis C# SDK** | `src/csharp/Atlantis.Gameplay/` | Managed client over `atlantis.remote/1` with reflective + generated typed layers (`World`, `Control`, `Authoring`, `Assets`). | **Zero NuGet packages**, no P/Invoke, no `unsafe`. |
| **Atlantis Editor App** | `src/editor_app/` | Product Windows scene editor (Avalonia UI + headless `Atlantis.Editor.Model`). Communicates solely via C# SDK over `atlantis.remote/1`. | Pinned allow-list (`allowed_packages.txt` + `packages.lock.json`, locked restore). |
| **Atlantis MCP** | `src/mcp/Atlantis.Mcp/` | Stdio MCP server exposing exact, composed, and event tools for AI agents over the C# SDK. | Single pinned allow-list package (official MCP C# SDK). |

---

## 3. Core Architectural Invariants

### Windowed and Headless Unification (`RenderTarget`)

Every rendering path converges at `atlantis::rhi::RenderTarget`:

```mermaid
flowchart LR
    Win["Windows Platform<br/>(HWND)"] --> WinWSI["VK_KHR_win32_surface<br/>Swapchain (Presentation)"]
    And["Android Platform<br/>(ANativeWindow)"] --> AndWSI["VK_KHR_android_surface<br/>Swapchain (Presentation)"]
    Headless["OffscreenTarget<br/>(Headless / Capture)"] --> RT["rhi::RenderTarget"]
    WinWSI --> RT
    AndWSI --> RT
    RT --> RG["RenderGraph + Renderer<br/>(100% shared code)"]
```

- **Platform** owns OS windows and emits opaque `NativeWindowHandle` values and plain input events.
- **Presentation** (in Vulkan Backend) wraps `VkSurfaceKHR` / `VkSwapchainKHR`, owns resize/recreation logic, and vends frame-scoped `RenderTarget`s.
- **Renderer** and **RenderGraph** receive only a `RenderTarget` — they cannot distinguish Windows, Android, or headless captures.

### Authoring Scene ≠ Runtime World

Established in [Spec 0051](https://github.com/slmao/Atlantis/blob/main/docs/specs/0051-authoring-scene-runtime-world-bake.md) / [ADR-0102](https://github.com/slmao/Atlantis/blob/main/docs/adr/0102-authoring-runtime-world-separation-and-scene-bake.md):

```
.scene source  ──►  Schema Validation & In-Memory Cook  ──►  ValidatedSceneData  ──►  bakeScene()  ──►  BakedScene (ECS Chunks)  ──►  Renderer Extraction
```

- **Authoring Document** (owned by `Atlantis Authoring`): preserves node hierarchy, local transforms, names, Prefab metadata, and exact lossless text formatting.
- **Runtime World** (owned by `Atlantis Runtime`): flat archetype/chunk ECS (`world::WorldMatrix`, `Renderable`, `Camera`, `Light`), queried directly during frame extraction.
- **Runtime World writes** (`connection.submitTransaction`) are disposable live tweaks; **persistent edits** go through `authoring.submitTransaction`, are applied explicitly at the frame swap point via `authoring.applyTracked`, and are saved explicitly to disk.

### Threading, Ownership, and Error Handling

- **Single-Threaded Frame Orchestration** ([ADR-0004](https://github.com/slmao/Atlantis/blob/main/docs/adr/0004-phase1-threading-baseline.md)): Event pumping, command application, scene-reload swap, `Presentation` acquire/present, RenderGraph compilation, and RHI command recording execute on one frame thread.
- **RAII & No Global Engine Singletons**: Ownership is held in `RuntimeApplication` and threaded down explicitly. Destruction order enforces that the Platform window outlives every GPU resource (`PlatformSession` is declared first, destroyed last). Only two deliberate diagnostic singletons exist in Core: the log sink and the frame-thread profiling recorder.
- **Exception-Free Render Path**: Recoverable runtime errors use `atlantis::Result<T, E>`; programmer errors assert/abort fast; every `VkResult` is checked; Vulkan Validation Layer warnings/errors abort the process.

---

## 4. Phase 1 Constraints & Explicit Non-Goals

Per [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md):
- **Vulkan Only**: No Direct3D 12, Metal, or WebGPU scaffolding exists in Phase 1 (D3D12 and Metal are reserved only as future backend positions by keeping RHI clean).
- **Mandatory RenderGraph**: No subsystem submits ad-hoc GPU work outside `RenderGraph`.
- **Future Phases (Not Implemented)**: GPU-driven rendering, bindless descriptor indexing (Vulkan Backend uses a deliberate 7-pool / 508-set cap), neural rendering/shading, 3D Gaussian Splatting, world-model workloads, multi-threaded job systems, and networking/multiplayer replication.
