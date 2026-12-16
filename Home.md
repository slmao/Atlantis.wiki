# Atlantis

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/assets/branding/Atlantis_Logo.png" alt="Atlantis logo" width="220"/>
</p>

**Atlantis** is an open-source C++20 real-time 3D game and rendering engine targeting **Windows** (primary) and **Android** (secondary mobile). Built around strict module boundaries, a backend-agnostic RHI (Vulkan), a RenderGraph-driven HDR pipeline, and a uniform client protocol (`atlantis.remote/1`), Atlantis lets independent developers author and ship 3D games in a native-feeling Windows Editor and lets AI agents operate the same engine surfaces through the CLI, C++ and C# SDKs, or MCP. See the [Project Blueprint](https://github.com/slmao/Atlantis/blob/main/docs/project-blueprint.md) for the three-phase roadmap (`Phase 01` Complete Open-Source 3D Game Engine → `Phase 02` AI Authoring & Playtest → `Phase 03` Interactive Generative World).

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/editor_workspace.png" alt="Atlantis Windows Editor displaying the Amazon Bistro scene rendered with Vulkan Deferred" width="960"/>
</p>

<p align="center"><em>Atlantis Windows Editor (Specs 0184 &amp; 0201 polished UI) running the Amazon Lumberyard Bistro reference scene on Vulkan Deferred.</em></p>

---

## Key Capabilities

- **Modern Vulkan Rendering Pipeline**: Shared RenderGraph architecture for both windowed and headless rendering. Supports Forward rendering (default, Windows & Android) and opt-in **Windows Deferred** rendering (`--render-path deferred`), metallic–roughness PBR (plus Clearcoat, Sheen, and Anisotropy), IBL, visible sky, directional and single-point-light shadows, single-pane planar reflections, SSAO, SSGI, TAA, Far DoF, height fog, HDR bloom, shadow grading, and 3D Look LUT tone mapping.
- **Deterministic Assets & Authoring–Runtime Separation**: Offline Slang-to-SPIR-V shader compilation (`slangc` + mandatory `spirv-val`), deterministic binary assets (`.amesh`, `.ascene`, `.atex`, `.amat`, `.aenv`) keyed by 128-bit `AssetGuid` / `EntityGuid`, glTF 2.0 import with BC7 mip-chain passthrough, and a formal **Authoring Scene → Bake → Runtime ECS** boundary.
- **Windows Scene Editor**: Out-of-process .NET 10 Avalonia desktop editor (`Atlantis.Editor`) hosting an embedded Vulkan viewport over `atlantis.remote/1`, with hierarchy/selection workflows, gizmo transforms & surface alignment, glTF import, Prefabs, material/lighting/post-processing workbenches, look comparison, diagnostics, one-click RenderDoc GPU frame capture & auto-open, first-person playtest, and guarded Save/Recovery.
- **Uniform Machine-Operable Ecosystem**: Every external client — the standalone `atlantis` CLI, the C++ Gameplay SDK, the zero-NuGet C# SDK, the Windows Editor, and the **Atlantis MCP** server (`atlantis-mcp`) — talks through the same `RuntimeConnection`, `RuntimeControl`, `AuthoringConnection`, and `AssetConnection` surfaces without editor-only or agent-only backdoors.
- **Rigorous Verification & Governance**: Mandatory Vulkan Validation Layers (fatal on warning/error), GPU-independent unit tests, headless PNG image regression testing, Tracy 0.14.1 profiling, RenderDoc GPU markers, and a repeatable hardware-profiled Performance Regression Gate (`atlantis_runtime --gate`).

---

## Platform Support

| Platform | Status | Graphics & Packaging |
|---|---|---|
| **Windows (x64)** | **Primary — Shipped** | Vulkan (`VK_KHR_win32_surface`), full native build, Forward + opt-in Deferred, Windows Editor, CLI, C++/C# SDKs, MCP server, benchmarks & performance gate. |
| **Android** | **Primary — Shipped** | Vulkan (`VK_KHR_android_surface`), native NDK build (`android/gradlew assembleDebug`), Forward path; packages host-cooked shaders and assets from a prior Windows build. |
| **iOS** | **Future — Not Started** | Architecture reserves `Platform` and `RHI` boundaries; graphics path (MoltenVK vs. native Metal) is intentionally undecided; three-assembly managed C# split preserves `.NET for iOS` Mono AOT + Interpreter hot-update viability ([ADR 0243](https://github.com/slmao/Atlantis/blob/main/docs/adr/0243-three-phase-game-engine-blueprint-and-managed-csharp-host-direction.md)). |
| **Linux / macOS** | **Excluded in Phase 01** | Linux is excluded from Phase 01 source, build, and CI scope; any future Linux headless-CI support is deferred to an explicit Phase 02 governance review. |

---

## Documentation Map

| Guide | What You Will Find |
|---|---|
| **[Getting Started](Getting-Started)** | Toolchain prerequisites, CMake options, building and launching `atlantis_runtime`, fetching Bistro, building the Windows Editor & MCP host, and Android APK packaging. |
| **[Engine Architecture](Engine-Architecture)** | Module dependency graph, hard boundaries (`Core` through `Runtime` + managed apps), `Platform`/`Presentation`/`RenderTarget` unification, threading, and Phase 1 constraints. |
| **[Rendering Features](Rendering-Features)** | RenderGraph HDR flow, Forward vs. Windows Deferred (`--render-path`), PBR materials, shadows, reflections, SSAO/SSGI/TAA/DoF/Fog/Bloom/LUT, overlays, and diagnostics. |
| **[Assets, World & Authoring](Assets-World-and-Authoring)** | Asset formats & GUID catalog, offline tools (glTF importer, cooker, shader compiler, SDK codegen), schema reflection, Runtime ECS bake, and `AuthoringSession` semantics. |
| **[Windows Editor](Windows-Editor)** | Redesigned UI & launch flags (`--renderdoc`), viewport navigation & shortcuts, Hierarchy context menu & multi-selection, Inspector Transform reset/scrub/color picker, planar Move gizmos & Snap presets & Drop to Surface, Scene Rendering & Post Processing panel (SSAO/SSGI/TAA/DoF/Fog/Bloom/LUT & Planar Reflection), one-click RenderDoc frame capture & auto-open, glTF import & Prefabs, diagnostics, Playtest, and Commit/Apply/Save/Build. |
| **[Runtime & CLI Reference](Runtime-and-CLI-Reference)** | Complete `atlantis_runtime` flags, built-in scenes, `atlantis` CLI syntax, JSON envelopes, exit codes, REPL, transactions, and copy-paste automation recipes. |
| **[Remote Protocol & SDKs](Remote-Protocol-and-SDKs)** | `atlantis.remote/1` JSON-lines wire protocol, session discovery, C++ Gameplay SDK, and zero-NuGet C# SDK with runnable examples. |
| **[MCP Server](MCP-Server)** | Building and running `atlantis-mcp` over stdio, MCP client configuration, exact/composed/event tool catalog, and mandatory failure-settlement & apply-tracking workflow. |
| **[Testing, Profiling & Performance](Testing-Profiling-and-Performance)** | CTest labels, Vulkan validation, image regression goldens, Tracy & RenderDoc GPU markers / frame capture (Spec 0192), `--benchmark`, and `--gate` performance contract. |
| **[Development Workflow](Development-Workflow)** | `AGENTS.md` Spec → Plan → ADR → Human Review → Implementation → PR governance, doc authority map, Git conventions, and Spec registry overview (0001–0202). |

> **Note on Document Authority**: This Wiki is a curated, navigable synthesis of Atlantis's as-built capabilities. Authoritative specifications, ADRs, and governance rules live in the main repository under [`docs/specs/`](https://github.com/slmao/Atlantis/tree/main/docs/specs), [`docs/adr/`](https://github.com/slmao/Atlantis/tree/main/docs/adr), [`docs/architecture/`](https://github.com/slmao/Atlantis/tree/main/docs/architecture), and [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md). Where the Wiki and the repository source or accepted records ever diverge, the repository code and authoritative records win.
