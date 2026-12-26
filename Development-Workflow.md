# Development Workflow & Governance

Atlantis is engineered for multi-year architectural coherence. Every significant change — human or AI-authored — follows the operating manual in [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md).

---

## 1. The Golden Rule & Stage-by-Stage Flow

> [!IMPORTANT]
> **No uncontrolled architectural decisions.** Public APIs, module boundaries, threading models, dependencies, data formats, rendering features, and build/CI/governance changes are always designed and human-reviewed before implementation.

```mermaid
flowchart LR
    Spec["1. Spec<br/>(docs/specs/)"] --> ADR["2. ADR(s)<br/>(docs/adr/)"]
    ADR --> Plan["3. Plan<br/>(docs/plans/)"]
    Plan --> Review["4. Human Review<br/>(Joint Sign-Off)"]
    Review --> Impl["5. Implementation<br/>(Strictly to Plan)"]
    Impl --> Verify["6. Verification<br/>(CTest · VVL · Goldens · Gate)"]
    Verify --> PR["7. PR -> Merge<br/>(Human Merges)"]
```

- **Significant Work** requires the full **Spec → ADR → Plan → Joint Human Sign-Off → Implementation → Verification → PR** path.
- **Non-Significant Work** (typos, comments, agreed bug fixes with no design impact, draft edits) lands via branch + PR review without a new Spec.
- **Strict Scope Containment**: Generated code stays tightly bounded to the approved Spec requirements and Plan file list; routine file-list adjustments are disclosed explicitly in the PR.

---

## 2. Documentation Authority & Git Conventions

| Information Class | Canonical Location |
|---|---|
| Requirements, scope, non-goals | Approved Spec ([`docs/specs/`](https://github.com/slmao/Atlantis/tree/main/docs/specs)) |
| Architectural decisions & rationale | Accepted ADR ([`docs/adr/`](https://github.com/slmao/Atlantis/tree/main/docs/adr)) — never silently rewritten |
| Task breakdown, touched files, checklist | Approved Plan ([`docs/plans/`](https://github.com/slmao/Atlantis/tree/main/docs/plans)) |
| Verification evidence & deviations | Reviewing Design / Implementation PR |
| As-built architecture & governance | [`docs/architecture/`](https://github.com/slmao/Atlantis/tree/main/docs/architecture), [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md), [`docs/process/`](https://github.com/slmao/Atlantis/tree/main/docs/process) |

- **Git Policy**: Protected `main` (human merge only); branch prefixes `spec/`, `plan/`, `feat/`, `feature/`, `fix/`, `docs/`, `chore/`; conventional commits (`feat:`, `fix:`, `docs:`, `test:`, `spec:`, `plan:`, `adr:`).
- **C++20 & C# Style**: `snake_case.h/.cpp` with `#pragma once`, `PascalCase` types, `camelCase` functions, `member_` fields, explicit `Result<T, E>`, RAII, fatal `VkResult`; C# `.NET 10` enforces `eol=lf`, zero NuGet in `src/csharp/`, and concise single-line comments.

---

## 3. Specification Milestones (`Specs 0001–0315`)

Live registry of every Spec, ADR, and PR: [`docs/specs/README.md`](https://github.com/slmao/Atlantis/blob/main/docs/specs/README.md).

| Spec Range | Milestone Theme | Key Deliverables |
|---|---|---|
| **0001–0022** | **Core, Vulkan RHI, RenderGraph & Assets** | Core, Windows Platform, backend-agnostic RHI, Vulkan dynamic rendering, RenderGraph, Slang Shader System, Headless + Image Regression, deterministic Asset System, `World`, `RuntimeHost`, direct lighting. |
| **0023–0046** | **PBR, HDR, Android & Bistro Parity** | Cook-Torrance PBR, HDR + output transform, IBL, Visible Sky, Directional Shadows, Normal Maps, Android Vulkan (0034), Clearcoat/Sheen/Anisotropy (0035), glTF 2.0 Importer, BC7 DDS mip chains, 64 Point Lights, Fog, 6-level Bloom, Bistro Finale. |
| **0047–0063** | **ECS, Schema, Remote, CLI, SDKs & Perf Gate** | 128-bit GUIDs, `atlantis::schema`, 16 KiB Archetype/Chunk ECS, Authoring→Runtime Bake, `RuntimeWorldAccess`, `atlantis.remote/1`, `atlantis` CLI, C++/C# SDKs + codegen, Tracy 0.14.1, `--benchmark`, `--gate`. |
| **0064–0163** | **Windows Editor V1, Live Authoring & MCP** | Avalonia Windows Editor App, `Atlantis Authoring` (tracked apply, guarded save, crash recovery, Prefabs), **Atlantis MCP** (0070–0071), `AssetConnection` (0081), glTF import/reimport, diagnostics, Playtest (0162–0163). |
| **0164–0201** | **Windows Deferred, Editor Ergonomics & RenderDoc** | Point shadow, Planar Reflection, SSAO/SSGI/TAA/DoF/LUT, opt-in Windows Deferred (0175–0183), Editor Visual Redesign & UI Polish v2 (0184, 0201), Shortcuts/Gizmo Planar Handles/Drop to Surface/Post-Processing Panel (0186–0190), One-Click RenderDoc Capture (0192, ADR 0233). |
| **0202–0235** | **Three-Phase Blueprint & Managed C# Game SDK (`M1–M5`)** | Roadmap & managed C# direction (0202, ADR 0243); `atlantis.project.json`, `atlantis_doctor`, `atlantis_project` CLI, `atlantis_runtime_capi` v1.0–v1.8, `[AtlantisComponent]` generator, sparse-set ECS/`SystemScheduler`/`EventBus`/`PhysicsWorld`, `AnimationGraph`, `AsyncAssetLoader`, `IPlaytestTrace`, `RuinsAdventure` & `TimedRacing` samples, **Android C# Host & APK** (0235). |
| **0212–0251** | **Rendering v2, GPU Instancing & GPU Skinning** | Unified Burley/Smith-Joint GGX PBR & `.aenv` v3 (0212, 0236), Physical Transparent Blend (0217), Lens Vignette/CA (0220), 4-Cascade CSM `5×5` Tent PCF + RPB (0230, 0239), Perceptual Variance TAA + Halton Jitter (0234), Standalone `.glb` & Texture Cooking (0240), C ABI v1.10 Frame Capture & PresentMode (0243), Multi-Bounce Temporal SSGI (0246), Static Mesh GPU Instancing (0247), Full-Res Temporal GTAO (0248), **GPU Skeletal Skinning & Instanced Crowd Animation** (0251, ADR 0291). |
| **0253–0265** | **Compute/ROMA Hybrid GI, FX Instancing & Stereo Audio** | Analytic diffuse IBL FGD (0253), Vulkan Compute SSBO & RenderGraph buffer sync (0256), Cornell-Box GI oracle & GPU ROMA/World-Probe + Screen-Probe Hybrid Diffuse GI & Bistro GI (0257, 0260, 0263, 0265), Transparent/Additive FX Hardware Instancing (0261), and **Audio Stereo Panning & C ABI v1.12** (0265, ADR 0302). |
| **0237–0275** | **Declarative UI System (`UI-M1`–`UI-M10R`) & Studio Editor** | Core/Authoring/Cli & Vulkan `UiRenderHost` (0237–0238), Studio UI Editor & Components/Themes/Bindings (0241–0242, 0250), closed 9-tool `ui.*` MCP & Virtual Scroll (0244–0245), M7/M7.1/M7.2 hardening + OFL `.afont` + multi-tab isolation (0249, 0252, 0254), **M8.1–M8.6** 17 core widgets, responsive layout, `$param:` components/gears, 5-tier overlays, timelines, DnD/touch/gamepad (0255, 0258–0260, 0262, 0264), **M9 Official `RpgInventory` Sample** (0267, ADR 0304), and **M10 / M10-R** Batch Authoring, Task-Scoped MCP, Live Review Queue, 800×600 Narrow Layout & Benchmark (0268, 0269, 0272, 0275). |
| **0271–0289** | **Animation System V1 (`A0`–`A6`) & Audit Hardening** | Clock/event/blend hardening & `Atlantis.Animation.Authoring` OCC/selective-undo core (`A0`: 0271, ADR 0308), bone-path skeleton signatures, persistent `ClipId` libraries, animation-only append & two-stage multi-part sharing (`A1`: 0273, ADR 0310), isolated clip preview & multi-track locked event authoring (`A2`: 0276, ADR 0313), controller packages, `AnimationEditorWindow` Graph tab, `Atlantis.Animation.Cli` & closed 11-tool `anim.*` MCP (`A3`: 0277, ADR 0314), 1D Blend Motion, shared gait phase & C ABI v1.14 batched pose submission (`A4`: 0279, ADR 0316), UpperBody bone masks, one-shot slot & pre-IBM zero-lag bone sockets (`A5`: 0282, ADR 0319, C ABI v1.16), 300-tick Playtest diagnostics, windowless `batch-verify`, `0 B/tick` 64-animator & 1K-crowd GPU acceptance (`A6`: 0285, ADR 0322, PRs `#684–#698`), and 4-batch audit hardening (clean-room runtime replay & `.aanim` pose audit, policy/lock/subtree-safe undo & LIFO redo, runtime/native socket & rig-ownership fixes, Editor project clip/socket scrub & `Debug` report import, `0`-alloc steady-state C++ `prepareGpuPalette()` & `RuinsAdventure` standalone package: Spec `0289`, PRs `#701`, `#702`, `#704`, `#706`). |
| **0297–0315** | **Animation Studio Redesign & Animation V1.1 (`Batches 1–6`)** | Dark-graphite Studio `AnimationEditorWindow` redesign & `--anim` CLI (`0297`, PR `#709`); **V1.1 Batch 1** unified `AnimationProjectIndex`, `.clipmeta.json` canonical policy & distinct `Apply`/`Save` (`0300`, ADR `0335`, PR `#713`); **Batch 2** end-to-end `(SourceGuid, ClipId)` identity, external clip loading & C ABI `v1.21` (`0303`, ADR `0338`, PR `#715`); **Batch 3** four-tier verification, `release-check`, `atlantis_project` build/publish integration & version-matched Debug reports (`0305`, ADR `0339`, PR `#717`); **Batch 4** Studio + Agent co-authoring parity (`documentKind` multi-doc OCC), staged AI Review (`Accept`/`Reject`/`Undo AI Tx`) & explicit `AnimPreviewSourceKind`/`--anim-demo` (`0308`, ADR `0342`, PR `#721`); **Batch 5** unified driver pre-IBM pose cache (`64×13+64` props = `64` evals, `0 B` allocs), topology-ordered socket sync, driven-part ownership refusal & C ABI `v1.23` `AnimationHostStats` telemetry (`0311`, ADR `0345`, PR `#725`); **Batch 6** `--cooked-dir` staging, sibling `*.anim.gltf` auto-append, real CC0 skinned `RuinsHero` + `RuinsGuardian` dual-character isolation, `RightHandSocket` `relic_torch`, gameplay-layer footstep `eventId = 1001` → `fx.ruins.footstep_dust` VFX & cold-start isolated standalone Windows Vulkan (`VVL = 0`, `gcGen0/1/2 = 0`) acceptance (`0315`, ADR `0349`, PR `#730`). |
