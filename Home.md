# Atlantis

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/assets/branding/Atlantis_Logo.png" alt="Atlantis logo" width="210"/>
</p>

**Atlantis** is an open-source **C++20 + .NET 10** real-time 3D game and rendering engine targeting **Windows** (primary) and **Android** (primary mobile). Built around enforced module boundaries, a Vulkan-only RenderGraph HDR pipeline, a local managed C# gameplay host (`atlantis_runtime_capi`), a declarative zero-allocation **UI System**, a deterministic **Animation System (`V1` + `V1.1`)**, and machine-operable protocols (`atlantis.remote/1`, `atlantis.ui_authoring/1` & `atlantis.anim.authoring/1`), Atlantis lets developers and AI agents build, inspect, and ship 3D games end to end. See the [Project Blueprint](https://github.com/slmao/Atlantis/blob/main/docs/project-blueprint.md) for the three-phase roadmap (`Phase 01` Complete 3D Game Engine → `Phase 02` AI Authoring & Playtest → `Phase 03` Interactive Generative World).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_exterior_corner.webp" alt="Amazon Bistro exterior corner overlook rendered live in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>Vulkan Deferred — Exterior Bistro</strong> — 4-Cascade CSM, IBL v3, Temporal GTAO &amp; TAA (<a href="Rendering-Features">Guide</a>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_interior_bar.webp" alt="Amazon Bistro interior bar rendered live in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>Vulkan Deferred — Interior Bistro</strong> — Multi-Light PBR, Physical Glass &amp; HDR Bloom (<a href="Rendering-Features">Guide</a>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/editor_workspace.png" alt="Atlantis Windows Scene Editor running Bistro on Vulkan Deferred" width="460"/><br/>
      <em><strong>Windows Scene Editor</strong> — Vulkan Deferred Bistro workspace (<a href="Windows-Editor">Guide</a>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_m71_part_drag.webp" alt="Studio UI Editor live pointer drag on race/timer component part" width="460"/><br/>
      <em><strong>Studio UI Editor (Animated)</strong> — M7.1 component part drag &amp; live overrides (<a href="UI-System">Guide</a>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_rpg_inventory_vulkan.webp" alt="RPG Inventory live Vulkan 1000-item grid, zh-CN, ConfirmDialog modal and 3-slot equipment" width="460"/><br/>
      <em><strong>RPG Inventory Sample (Animated Vulkan)</strong> — 1,000-item <code>ItemSlot@1.0.0</code>, <code>0 B/f</code> &amp; <code>VVL=0</code> (<a href="RPG-Inventory-Sample">Sample</a>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_rpg_batch_review.webp" alt="Studio UI Editor M10-R multi-select Batch Inspector and live Review queue" width="460"/><br/>
      <em><strong>Studio Multi-Select &amp; Live Review (M10-R)</strong> — <code>Ctrl</code>/<code>Shift</code> Batch Inspector + AI Review queue (<a href="UI-System">Guide</a>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_locomotion_layered.webp" alt="Animation V1 live Vulkan 1D locomotion blend, UpperBody bone mask Wave, HandSocket sword, and Hit interrupt" width="460"/><br/>
      <em><strong>Animation V1 (Animated Vulkan)</strong> — 1D Blend, UpperBody Mask, Bone Socket &amp; <code>VVL=0</code> (<a href="Animation-System">Guide</a>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_editor_controller.webp" alt="Studio Animation Editor dot-grid Bezier State Graph, Live Pose PiP, Bone Masks, Sockets and Debug Cockpit" width="460"/><br/>
      <em><strong>Studio Animation Editor (Spec 0297)</strong> — Bezier State Graph, Live Pose PiP, Masks &amp; Debug (<a href="Animation-System">Guide</a>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ruins_vulkan.webp" alt="RuinsAdventure live Vulkan 3D game with EN/zh-CN UI" width="460"/><br/>
      <em><strong>3D C# Game + UI Runtime (Animated)</strong> — Live Vulkan <code>RuinsAdventure</code> (<code>VVL=0</code>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ai_mcp_repair.webp" alt="AI MCP co-editing, selective undo and 800x600 auto-repair" width="460"/><br/>
      <em><strong>AI MCP Co-Editing (Animated)</strong> — Scoped auto-repair &amp; lock guards (<a href="MCP-Server">Guide</a>)</em>
    </td>
  </tr>
</table>

---

## Key Capabilities

- **Modern Vulkan RenderGraph Pipeline**: Shared windowed/headless HDR pipeline supporting Forward (Windows & Android) and opt-in **Windows Deferred**, Burley/Smith-Joint GGX PBR (Clearcoat, Sheen, Anisotropy), 4-cascade CSM `5×5` Tent PCF, Full-Res Temporal GTAO, Deferred Multi-Bounce Temporal SSGI, Perceptual Variance TAA, Far DoF, Planar Reflection, Static Mesh GPU Instancing, GPU Skeletal Skinning, and a batched 2D `UiOverlayPass`.
- **Managed C# Game Runtime & Standalone CLI**: Local C11 ABI (`atlantis_runtime_capi` v1.23) hosting zero-NuGet `Atlantis.Engine` (source-generated `[AtlantisComponent]`, sparse-set `SystemScheduler`, `EventBus`, `PhysicsWorld`, `AnimationGraph`/`AnimatorHost`, `AsyncAssetLoader`, stereo-panned `IAudioView`, `IPlaytestTrace`) with `atlantis_project` (`create / build / run / test / check / publish`) for zero-SDK Windows & Android packages.
- **Animation System (`V1` + `V1.1`: Specs `0271–0315`)**: Unified `AnimationProjectIndex` (`.clipmeta.json` canonical), deterministic multi-loop & zero-pop interrupt clocks, end-to-end `(SourceGuid, ClipId)` identity & external clip loading (C ABI `v1.21`), **1D Blend Motion**, **UpperBody Bone Masks**, **unified driver pre-IBM pose cache & zero-alloc topology sockets** (`64 × 13-part + 64` props = `64` evals, `0 B` allocs, C ABI `v1.23` telemetry), `0 B/tick` managed steady state + dynamic hero & 60 Hz GPU SSBO crowd coexistence (`1,000` crowd + 1 hero, `VVL=0`), four-tier verification & `release-check --isolated-package` wired into `atlantis_project`, real CC0 skinned **`RuinsAdventure`** dual-character/socket/footstep-VFX acceptance, Studio **`AnimationEditorWindow`** (AI Proposal Review, explicit preview sources, telemetry), `Atlantis.Animation.Cli`, and closed **11-tool `anim.*` MCP tier** ([Guide](Animation-System)).
- **Declarative Zero-Alloc UI System (`UI-M1`–`UI-M10R`)**: Pure-managed `Atlantis.Ui.Core` (**17 core widgets**, responsive layout, `$param:` components/gears, 5-tier overlays, timelines, DnD/touch/gamepad, `O(visible)` virtualized scroll, Release `0 B/frame` steady state & alternating scroll) + fail-closed single-writer OCC `Atlantis.Ui.Authoring`, official [RPG Inventory Sample](RPG-Inventory-Sample), and **Studio UI Editor** (`Atlantis.Editor --ui`, `Ctrl`/`Shift` batch editing, `Timeline`, live `Review`).
- **Windows Scene, UI & Animation Editors**: Out-of-process .NET 10 Avalonia desktop workspace (`Atlantis.Editor`) with embedded Vulkan viewport, gizmos & planar handles, Rendering & Post Processing workbench, one-click RenderDoc capture, `--project` Gameplay Schema Inspector, Playtest, **Studio UI Editor** (`--ui`), and **Studio Animation Editor** (`--anim`, Spec 0297).
- **Uniform Machine-Operable Ecosystem**: Standalone `atlantis` CLI, `Atlantis.Ui.Cli`, `Atlantis.Animation.Cli`, C++/C# SDKs, Editor App, and **`atlantis-mcp`** (3D + mode-gated 9-tool `ui.*` + 11-tool `anim.*` tiers) share the same audited boundaries with fatal Vulkan Validation Layers and a hardware-profiled Performance Gate.

---

## Platform Support

| Platform | Status | Graphics & Packaging |
|---|---|---|
| **Windows (x64)** | **Primary — Shipped** | Vulkan (`VK_KHR_win32_surface`), Forward + Deferred, Scene & UI Editor, CLI, C++/C# SDKs, MCP server, zero-SDK standalone publish, benchmarks & `--gate`. |
| **Android (arm64-v8a)** | **Primary — Shipped** | Vulkan (`VK_KHR_android_surface`), Forward path, NDK AAudio, managed `Atlantis.Android` (`net10.0-android`) host, touch/SafeArea, and `atlantis_project publish --target android` APK packaging. |
| **iOS** | **Future — Not Started** | `Platform`/`RHI` boundaries preserved; MoltenVK vs. Metal undecided; three-assembly C# split keeps `.NET for iOS` Mono AOT + Interpreter viability ([ADR 0243](https://github.com/slmao/Atlantis/blob/main/docs/adr/0243-three-phase-game-engine-blueprint-and-managed-csharp-host-direction.md)). |
| **Linux / macOS** | **Excluded in Phase 01** | Excluded from Phase 01 source, build, and CI; any future Linux headless-CI support requires an explicit Phase 02 governance review. |

---

## Documentation Map

| Guide | Focus |
|---|---|
| **[Getting Started](Getting-Started)** | Prerequisites, CMake flags, building Runtime/Editor/MCP, launching `--ui`, `atlantis_project` games, Bistro, and Android APK packaging. |
| **[Engine Architecture](Engine-Architecture)** | Module dependency graph (native C++20 + managed .NET 10), hard boundary rules, `RenderTarget` unification, Authoring→Runtime bake, and Phase 1 constraints. |
| **[Rendering Features](Rendering-Features)** | RenderGraph HDR pipeline, Forward vs. Deferred, PBR/IBL v3, CSM, GTAO, SSGI, TAA, DoF, GPU Instancing, GPU Skinning, and visual comparisons. |
| **[Assets, World & Authoring](Assets-World-and-Authoring)** | Deterministic binary assets (`.amesh`/`.ascene`/`.atex`/`.amat`/`.aenv`/`.askin`/`.aanim`/`.afont`), offline tools, schema reflection, ECS bake, and `AuthoringSession`. |
| **[Windows Editor](Windows-Editor)** | Scene Editor UI, `--project` gameplay workflows, shortcuts, gizmos, Rendering & Post Processing panel, RenderDoc capture, Playtest, and recovery. |
| **[UI System & Studio Editor](UI-System)** | Declarative UI architecture (`M1–M10R`), 17 core widgets, responsive/overlay/timeline/DnD runtime, Studio Editor (`--ui`) multi-select batch & live review workflows, and M10/M10-R benchmark. |
| **[Animation System & Editor](Animation-System)** | Animation `V1` + `V1.1` (`Specs 0271–0315`): `AnimationProjectIndex`, `(SourceGuid, ClipId)` identity, unified driver pose cache & 0 B sockets (C ABI `v1.23`), 1D blend, bone masks, 60 Hz GPU crowds, 4-tier verification & `atlantis_project` publish, `RuinsAdventure` skinned dual-character acceptance, Studio Editor AI Review, and 11-tool `anim.*` MCP. |
| **[RPG Inventory Sample](RPG-Inventory-Sample)** | Official 1,000-item RPG Inventory & Equipment showcase (`examples/csharp/RpgInventory/`): live Vulkan wide/narrow/modal captures, Studio authoring, `0 B/frame` scroll, and `ConfirmToken` anti-mis-equip. |
| **[Runtime & CLI Reference](Runtime-and-CLI-Reference)** | `atlantis_runtime`, `atlantis` CLI, `Atlantis.Ui.Cli`, `Atlantis.Animation.Cli`, and `atlantis_project` flags, JSON envelopes, exit codes, command groups, and automation recipes. |
| **[Remote Protocol & SDKs](Remote-Protocol-and-SDKs)** | `atlantis.remote/1` wire protocol, local `atlantis_runtime_capi` v1.23 C# runtime host, `atlantis.ui_authoring/1` & `atlantis.anim.authoring/1` loopbacks, and C++/C# SDK examples. |
| **[MCP Server](MCP-Server)** | `atlantis-mcp` stdio setup, 3D scene tools, mode-gated 9-tool `ui.*` & 11-tool `anim.*` (`documentKind` + staged review) tiers, live co-editing demo, and mandatory agent settlement rules. |
| **[Testing, Profiling & Performance](Testing-Profiling-and-Performance)** | CTest labels, fatal VVL policy, image regression goldens, Release `0 B` UI/Animation/gameplay benchmarks, M10 UI efficiency benchmark, Tracy 0.14.1, RenderDoc markers, and `--gate`. |
| **[Development Workflow](Development-Workflow)** | `AGENTS.md` Spec → ADR → Plan → Human Review → PR governance, doc authority map, coding conventions, and Specs `0001–0315` milestone history. |

> [!NOTE]
> This Wiki is a curated guide to Atlantis's as-built capabilities. Authoritative specs, ADRs, and rules live in [`docs/specs/`](https://github.com/slmao/Atlantis/tree/main/docs/specs), [`docs/adr/`](https://github.com/slmao/Atlantis/tree/main/docs/adr), and [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md); if they ever differ, the repository wins.
