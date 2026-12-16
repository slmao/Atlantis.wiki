# Development Workflow & Governance

Atlantis is engineered for multi-year architectural coherence. Every significant change — whether written by a human or an AI agent — follows the operating manual in [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md).

---

## 1. The Golden Rule & Stage-by-Stage Flow

> **No uncontrolled architectural decisions.** Abstractions, module boundaries, threading models, dependencies, public APIs, data formats, rendering features, and build/CI changes are always designed and human-reviewed before implementation.

```mermaid
flowchart LR
    Spec["1. Spec<br/>(docs/specs/)"] --> ADR["2. ADR(s)<br/>(docs/adr/)"]
    ADR --> Plan["3. Plan<br/>(docs/plans/)"]
    Plan --> Review["4. Human Review<br/>(Joint Sign-Off)"]
    Review --> Impl["5. Implementation<br/>(Strictly to Plan)"]
    Impl --> Verify["6. Verification<br/>(CTest · VVL ·<br/>Goldens · Gate)"]
    Verify --> PR["7. PR -> Merge<br/>(Human Merges)"]
```

- **Significant Work** (new public APIs, module boundaries, dependencies, build/CI changes, rendering features, data formats, governance docs) requires the full **Spec → ADR → Plan → Human Review → Implementation → Verification → PR** pipeline.
- **Non-Significant Work** (typos, comment fixes, agreed-upon bug fixes with no design impact, editing unapproved drafts) still lands via branch + PR and normal review, without requiring a new Spec.
- **Joint Sign-Off**: Spec, ADR(s), and Plan may be drafted together in one design PR. Once a human gives joint sign-off and merges the design PR, implementation proceeds continuously through verification to a review-ready implementation PR.

---

## 2. Single Authoritative Home for Documentation

Per [Spec 0004](https://github.com/slmao/Atlantis/blob/main/docs/specs/0004-context-efficiency-guidelines.md) and [Spec 0033](https://github.com/slmao/Atlantis/blob/main/docs/specs/0033-documentation-lifecycle-and-compaction.md), each class of information lives in exactly one canonical place:

| Information Class | Authoritative Location |
|---|---|
| Problem statement, requirements, scope, non-goals | Approved Spec ([`docs/specs/`](https://github.com/slmao/Atlantis/tree/main/docs/specs)) |
| Architectural decision, rationale, alternatives | Accepted ADR ([`docs/adr/`](https://github.com/slmao/Atlantis/tree/main/docs/adr)) — never silently rewritten; superseded by a new ADR |
| Ordered task breakdown, touched files, verification checklist | Approved Plan ([`docs/plans/`](https://github.com/slmao/Atlantis/tree/main/docs/plans)) |
| Design discussion and joint sign-off evidence | Reviewing Design PR |
| Deviations, commands run, hardware, test counts, captures | Implementation PR |
| As-built architecture and protocol contracts | [`docs/architecture/`](https://github.com/slmao/Atlantis/tree/main/docs/architecture) and current source |
| Repository-wide governance, C++ style, and constraints | [`AGENTS.md`](https://github.com/slmao/Atlantis/blob/main/AGENTS.md) & [`docs/process/`](https://github.com/slmao/Atlantis/tree/main/docs/process) |

---

## 3. Git & Pull Request Conventions

Full guide: [`docs/process/git-workflow.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/git-workflow.md) and [`docs/process/definition-of-done.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/definition-of-done.md).

- **Protected `main`**: No direct pushes or commits to `main`. Every change lands through a Pull Request merged by a human.
- **Branch Prefixes**: `spec/`, `plan/`, `feature/`, `fix/`, `docs/`, `chore/` (e.g., `feature/0184-editor-visual-redesign`).
- **Conventional Commits**: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `spec:`, `plan:`, `adr:`.
- **C++20 Coding Style**:
  - `snake_case.h` / `snake_case.cpp`, `#pragma once`, no `using namespace` in headers.
  - `PascalCase` types/constants/enums, `camelCase` functions, `member_` trailing underscore, `lower_snake_case` namespaces (`atlantis::rhi`, `atlantis::rg`, `atlantis::world`, etc.).
  - Explicit `Result<T, E>` error handling on render/runtime paths; RAII ownership; every `VkResult` checked; thread-safety documented on every public cross-thread type.

---

## 4. Evolution & Specification Milestones (Specs 0001–0202)

The full live registry of every specification, ADR, and merged PR is maintained in [`docs/specs/README.md`](https://github.com/slmao/Atlantis/blob/main/docs/specs/README.md). Key milestones across the repository's history:

| Spec Range | Milestone Theme | Highlights |
|---|---|---|
| **0001–0011** | **Engine Core & Headless Pipeline** | Core, Windows Platform, RHI, Vulkan Backend (dynamic rendering), RenderGraph, Minimal Renderer, Slang Shader System, Headless Rendering, Image Regression Harness. |
| **0012–0022** | **Assets, World, Runtime & Direct Lighting** | Deterministic Asset System (meshes, scenes, textures, materials), `World` slot map, `RuntimeHost`, direct lighting, descriptor pool growth, dynamic frame uniform updates. |
| **0023–0035** | **PBR, HDR, Shadows, Android & Advanced Materials** | Cook-Torrance PBR, HDR `Rgba16Float` + output transform, IBL, Visible Sky, Directional Shadows, Normal Mapping, Exposure, Android Vulkan Presentation (0034), Clearcoat/Sheen/Anisotropy (0035). |
| **0036–0046** | **Bistro Parity Roadmap** | glTF 2.0 Importer, BC7 textures & DDS mip-chain passthrough, `uint16`/`uint32` indices, 64 Point Lights, Emissive, `MASK`/`BLEND` Transparency, Height Fog, 6-level Bloom, Bistro Finale (0046). |
| **0047–0055** | **Stable Identity, ECS, Bake & Machine-Operable Runtime** | 128-bit `AssetGuid`/`EntityGuid` + Catalog, Schema & Reflection (`atlantis::schema`), 16 KiB Archetype/Chunk ECS, Authoring → Runtime Bake (`BakedScene`), `RuntimeWorldAccess` Query/Command/Event/Transaction, `RuntimeConnection`, `atlantis.remote/1`, and standalone `atlantis` CLI. |
| **0056–0063** | **SDKs, Profiling, Performance Contract & In-Process Editor** | In-process ImGui Editor (frozen at E2), C++ Gameplay SDK + codegen, zero-NuGet C# SDK, Tracy 0.14.1 + RenderDoc markers + `--benchmark`, Performance Regression Gate (`--gate` + GPU canary). |
| **0064–0083** | **Out-of-Process Windows Editor, Live Authoring, Assets & MCP** | Avalonia Windows Editor App (embedded child viewport, overlays, two-document editing, Undo/Redo), `Atlantis Authoring` (`AuthoringSession`, lossless scene serialization, correlated tracked apply), `Atlantis MCP` stdio server (0070–0071), shared read-only `AssetConnection` (0081). |
| **0084–0163** | **Full Windows Editor V1 Production Workflows** | Guarded Save/Reopen & Crash Recovery, Save As & New Scene, Managed Asset/Texture/Material authoring & rebuilds, Static glTF Groups & Reimport Review, Static Prefabs & Source Sync, Scene Statistics & Thumbnails, Lighting/Post-Processing/Look Comparison/Diagnostics Workbenches, Marquee/History/Named Selection Sets, Project Workspace Scene Switching, and First-Person Playtest (0162–0163). |
| **0164–0192** | **Advanced Rendering, Opt-In Windows Deferred, Editor Ergonomics & RenderDoc Capture** | Single Point-Light Shadows (0164), Single-Pane Planar Reflection (0165), Shadow Grading (0166), Directional Shadow Depth Offset (0167), SSAO (0168), TAA (0170), SSGI (0171), 3D Look LUT (0172), Far DoF (0173), Zero-Intensity Point-Light Culling (0174), Opt-in Windows Deferred + AO/TAA/DoF/SSGI/Planar Reflection (0175–0183), **Windows Editor Visual Redesign (0184)**, **Directional Shadow Coverage (0185)**, **Viewport Navigation, Scene-Editing Shortcuts & Ctrl-Pick Multi-Selection (0186)**, **Hierarchy Context Menu, Double-Click Focus, Multi-Selection Delete & Shift Range Selection (0187)**, **Inspector Transform Actions, Axis Drag-Scrubbing & Color Swatch Picker (0188)**, **Move Gizmo Planar Handles, Configurable Snap Presets & Drop to Surface (0189)**, **Scene Rendering & Post Processing Settings Panel (0190)**, **Camera LUT Catalog Dependencies (0191, ADR 0232)**, and **Windows Editor One-Click RenderDoc Frame Capture & Auto-Open (0192, ADR 0233)**. |
| **0193–0201** | **Architecture Hardening & Editor UI Polish v2** | Render-Path Strategy Decomposition (0195), Typed Vulkan Backend Sub-Components (0196), Schema-Driven Remote Wire Serialization (0197), Shader Feature Permutation & Pipeline Cache (0198), Editor Presentation Architecture & Pane Extraction (0199), Authoring & Asset Catalog Incremental Baking (0200), and **Windows Editor UI Polish v2 (0201, ADR 0242)** — slate-obsidian theme, optical vector icons, hover-only Hierarchy actions, unified Node Identity Card, single-line asset wells, and pill ToggleSwitches. |
| **0202+** | **Three-Phase Game Engine Blueprint & M1 Foundation** | **Long-Term Game Engine Blueprint & Agent Governance (0202, ADR 0243)** — three-phase roadmap (`Ruins Adventure` vertical slice across M1–M4 with M3 glTF skeletal skinning + external M4 game → AI auto-playtest → interactive world model), Option A managed C# host direction with three-assembly split (preserving future iOS Mono AOT + Interpreter hot-update viability), and stricter `AGENTS.md` single-line comment & scope-containment rules. |
