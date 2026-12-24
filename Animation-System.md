# Animation System & Editor (`Animation V1: A0–A6`)

Atlantis ships a **deterministic, zero-allocation skeletal and rigid animation stack** designed so animators and AI agents operate on the exact same versioned assets, authoring rules, and runtime pose evaluator (**Specs 0271, 0273, 0276, 0277, 0279, 0282, 0285, 0289, 0297**; **ADRs 0308, 0310, 0313, 0314, 0316, 0319, 0322**; merged across PRs `#684`, `#687`, `#689`, `#690`, `#692`, `#695`, `#698`, audit hardening PRs `#701`, `#702`, `#704`, `#706`, and Studio UI redesign PR `#709`).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_locomotion_layered.webp" alt="Atlantis Animation V1 live Vulkan PBR 3D hero locomotion, 1D blend, UpperBody bone mask Wave, HandSocket sword, and Hit interrupt" width="880"/>
</p>
<p align="center"><em><strong>Animated Live Vulkan PBR Capture (<code>A4</code> + <code>A5</code> + <code>A6</code> · <code>VVL = 0</code>):</strong> Full canonical V1 sequence driven by <code>AnimatorHost</code> over C ABI <code>v1.16</code> — <code>Idle</code> → <code>Move</code> 1D Blend (<code>Walk@1.5</code> → <code>50/50@3.0</code> → <code>Run@4.5 m/s</code> with shared gait phase) → <code>UpperBody</code> Bone Mask <code>Wave</code> slot + zero-lag pre-IBM <code>HandSocket</code> sword while legs keep sprinting → <code>AnyState → Hit</code> cancelling the overlay slot cleanly → recovery to <code>Idle</code>.</em></p>

| Dimension | Verified Result |
|---|---|
| **Deterministic Clocks & Blending (`A0`, `A4`)** | Multi-loop event scans (`5` events across `2.4 s` wrap), `ExitTime == 1` & near-`1` wrap exits, single-step tick ownership, inactive-entity freeze parity, independent `prevSpeed` + zero-pop `A → B → C` interrupt snapshots (native + `AnimatorHost`), short non-looping crossfade completion, non-looping **1D Blend** end-frame clamping, shared gait phase & deduplicated `SharedPhaseTrack` footsteps (`\|normTime delta\| <= 1e-4`), and late/replaced clip rebinding. |
| **Skeleton Signatures & Multi-Part Sharing (`A1`)** | Canonical bone-path `skeletonSignature` (C++/C# bit-identical), persistent reorder-safe `ClipId` libraries (`atlantis.anim_library/1`), meshless animation-only glTF append (`--append-to-library`), **single owning rig root**, bone-name remapping of masks & sockets across reordered runtime skeletons, and **two-stage multi-part sharing** (1 skeleton pose eval per character + zero-copy GPU palette reuse for identical skins). |
| **Layers, Masks & Bone Sockets (`A5`)** | Weighted subtree **UpperBody Bone Mask** (`0.0` bit-preserving lower-body delta), single prioritized one-shot overlay slot (`Completed` / `PreemptedByHigherPriority` / `CancelledByFullBodyState` / `CancelledByRequest`), and **pre-IBM forward-kinematics bone sockets** with multi-hop cycle rejection, frame-1 topological sync, and 0-frame lag across gameplay, preview, multi-part, and capture paths (C ABI `v1.16`). |
| **GPU Skinning, Crowds & Zero-Alloc (`A4`, `A6`, `0289`)** | Dual-tier Vulkan SSBO palette: continuous dynamic hero path coexisting with **60 Hz GPU crowd pose cache** (`> 16` eligible threshold excluding dynamic/socketed/rig roots; **`0` steady-state C++ `prepareGpuPalette()` heap allocations** & `0` unhit crowd bakes on `64 × 13-part` rigs; **1,000 crowd + 1 layered socketed hero**, `VVL = 0`); **`0 B/tick`** steady-state managed allocation across 64 mixed animators; standalone package integrated into **`RuinsAdventure`** (`PlayerVisualEntity`). |
| **Human + AI Co-Authoring & Diagnostics (`A2`, `A3`, `A6`, `0289`)** | Zero-NuGet `Atlantis.Animation.Authoring` single-writer OCC (`StaleRevision`, idempotent `requestId`, `TargetLocked`, policy-enforced & nested-subtree-safe selective undo, LIFO redo), Avalonia **`AnimationEditorWindow`** (`Clip` with project asset discovery & live `.aanim` + socket scrub · `Controller` · **`Debug`** tab with CLI report import & immutable `PlaytestObserve`), clean-room `batch-verify` runtime package replay + `.aanim` pose audit, and closed **11-tool `anim.*` MCP tier**. |

---

## 1. Architecture: C# Control, C++ Evaluation & Single-Writer Co-Authoring

Gameplay and AI character controllers submit typed parameters (`Speed`, `Grounded`, `Hit`) and one-shot slot requests (`Wave`). **`Atlantis.Engine` (`AnimatorHost`)** owns fixed-tick state arbitration, clocks, shared gait phase, event intervals, and blend weights — submitting compact batched pose commands over **`atlantis_runtime_capi` (`v1.14` / `v1.16`)** into C++ **`AnimationHost`**, which evaluates local TRS blends, masked overlays, pre-IBM bone sockets, and GPU SSBO skinning palettes once per frame.

```mermaid
flowchart LR
    subgraph Clients["Authoring & Automation Clients"]
        Editor["AnimationEditorWindow<br/>(Clip · Controller · Debug / PlaytestObserve)"]
        Mcp["Atlantis.Mcp<br/>(Closed 11-Tool anim.* Tier)"]
        Cli["Atlantis.Animation.Cli<br/>(Compile · Package · Compare · Batch-Verify)"]
    end

    subgraph Authoring["Pure-Managed Authoring Kernel (0 NuGet)"]
        Auth["Atlantis.Animation.Authoring<br/>Single-Writer OCC · Locks · Selective Undo<br/>Library/Reimport Diff · Compiler · Simulator<br/>Loopback atlantis.anim.authoring/1"]
    end

    subgraph Runtime["Game Runtime & Vulkan GPU (Zero Authoring Dependency)"]
        Engine["Atlantis.Engine (0 B/tick)<br/>AnimationGraphLoader · AnimatorHost<br/>IAnimationPoseView · IAnimationLayerView<br/>300-Tick Playtest Ring Diagnostics"]
        Native["C++ AnimationHost & AssetSystem<br/>C ABI v1.14/v1.16 · Two-Stage Multi-Part<br/>blendSkinPosesMulti · Masked Overlay · Pre-IBM Sockets"]
        GPU["Vulkan GPU Skinning & Crowds<br/>48 B SkinMatrix3x4 SSBO · 60 Hz Crowd Cache (>16)<br/>Forward · Deferred · 4-Cascade CSM · VVL = 0"]
    end

    Editor --> Auth
    Mcp --> Auth
    Cli --> Auth
    Auth -- "atlantis.anim_package/1<br/>(Runtime Data Only)" --> Engine
    Engine -- "Batched P/Invoke<br/>(0 B steady state)" --> Native
    Native --> GPU
```

> [!NOTE]
> **Hard Module Boundaries (ADR 0308 / `check_csharp_rules.cmake`):** `Atlantis.Engine` loads standalone compiled `atlantis.anim_compiled/1` and `atlantis.anim_package/1` assets via `AnimationGraphLoader` with **zero reference** to `Atlantis.Animation.Authoring`, `Atlantis.Animation.Cli`, Avalonia, or source `.glb` files. Published games ship zero authoring DLLs.

---

## 2. Live Vulkan Pose Pipeline: 1D Locomotion, Masks, Sockets & Crowds

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_vulkan_phases.webp" alt="Live Vulkan PBR captures of Idle, 1D Blend 50/50 Walk+Run, Sprint with UpperBody Wave mask and HandSocket sword, and Hit interrupt" width="920"/>
</p>
<p align="center"><em><strong>Four-Stage Live Vulkan PBR Capture (<code>VVL = 0</code>):</strong> (1) <code>Idle</code> resting stance with <code>HandSocket</code> sword; (2) <code>Move</code> 1D Blend at <code>3.0 m/s</code> (<code>50% Walk + 50% Run</code>, synchronized gait phase); (3) <code>Sprint + UpperBody [Wave]</code> — lower-body legs keep sprinting untouched (<code>0.0</code> delta outside mask) while the masked right arm lifts the pre-IBM socket sword skyward; (4) <code>AnyState → Hit</code> recoil cancelling the overlay slot cleanly.</em></p>

### Core Runtime Mechanics

| Capability | Design & Contract | Specs / ADRs |
|---|---|---|
| **Deterministic Clocks & Interrupts** | `(CompletedLoops, StateTimeSeconds)` scans every crossed cycle on multi-loop advances; `ExitTime` evaluates total progress (`CompletedLoops + Phase`); single-step fixed-tick guard catches duplicate manual/auto calls; inactive entities freeze cleanly; `A → B → C` cross-fades snapshot the active blended pose into one reusable buffer for zero-pop continuity. | Spec 0271 · ADR 0308 |
| **Skeleton Signatures & Multi-Part Rigs** | Bone-path hierarchy + quantized bind TRS produce a deterministic 64-bit `skeletonSignature`. `atlantis_gltf_importer` emits `<name>.animlib.json` (`atlantis.anim_library/1`) with persistent `ClipId`s immune to source clip reordering (`--existing-library`) and supports meshless animation-only appends (`--append-to-library`). Non-Renderable character roots drive all compatible skinned parts with **1 skeleton evaluation per character** and direct GPU palette reuse when joint order & inverse bind matrices match. | Spec 0273 · ADR 0310 |
| **1D Blend Motion & Shared Gait Phase** | `AddBlend1DState` blends sorted clip thresholds (`Walk@1.5`, `Run@4.5 m/s`) using one shared normalized gait phase to eliminate foot skating, emits footsteps once per cycle via `SharedPhaseTrack` (or `DominantChildOnly`), and submits batched absolute-time pose samples via optional `IAnimationPoseView` (C ABI `v1.14`) with explicit time-ownership isolation from direct `Play`/`PlayBatch`. | Spec 0279 · ADR 0316 |
| **UpperBody Mask, One-Shot Slot & Sockets** | Weighted subtree bone masks (`Spine` subtree = `1.0`, legs = `0.0`) preserve weight-`0` joints bit-for-bit. A single prioritized `UpperBody` overlay slot supports fade-in/out, `PlaySerial`, `CanPlayOverlaySlot`, and explicit termination reasons (`Completed`, `PreemptedByHigherPriority`, `CancelledByFullBodyState`, `CancelledByRequest` — cancelled slots never emit completion events). Bone sockets evaluate pre-IBM forward-kinematics global transforms and sync attached entities with **0-frame lag** across live and capture paths (C ABI `v1.16`). | Spec 0282 · ADR 0319 |

### Hero + Instanced Crowd Coexistence (`> 16` 60 Hz Cache Threshold)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_crowd_hero.webp" alt="Live Vulkan PBR animation of 1 dynamic layered socketed hero coexisting with 35 same-mesh instanced crowd units on the 60 Hz SSBO cache" width="840"/>
</p>
<p align="center"><em><strong>Animated Live Vulkan Capture (<code>VVL = 0</code>):</strong> Foreground dynamic hero (<code>ForceDynamicPath = true</code>, 1D Blend + <code>UpperBody</code> Wave + <code>HandSocket</code> sword) shares the <strong>exact same skinned mesh</strong> with 35 phase-offset background units served straight from the 60 Hz GPU SSBO crowd pose cache (verified up to 1,000 crowd + 1 dynamic hero in <code>atlantis_runtime_gpu_tests</code>).</em></p>

---

## 3. Studio Animation Editor (`AnimationEditorWindow` · `Spec 0297`)

Accessible from **`Window → Animation Editor`** inside [Windows Editor](Windows-Editor) or standalone without a 3D Vulkan runtime via **`Atlantis.Editor.exe --anim [<path>] [--anim-tab clip|controller|debug]`**, `AnimationEditorWindow` shares Atlantis's slate-obsidian `UiEditorTheme` across modular Avalonia panels (`AnimViewportControl`, `AnimTimelinePanel`, `AnimControllerGraphCanvas`, `AnimDebugPanel`) while keeping `Atlantis.Editor.Model` 100% Avalonia-free.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_editor_clip.webp" alt="Studio Animation Editor Clip workspace with 3D FK rig, RGB socket triad, locked timeline tracks, diamond events, and Card Inspector" width="460"/><br/>
      <em><strong>Clip Workspace (<code>--anim-tab clip</code>):</strong> 3D-projected FK skeleton + perspective grid + RGB socket triad &amp; prop, multi-track diamond timeline with locked diagonal lanes &amp; Slice bracket, searchable Clip Library &amp; Card Inspector</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_editor_controller.webp" alt="Studio Animation Editor Controller workspace with dot-grid Bezier state graph, Live Pose PiP, and 3-subtab workbench" width="460"/><br/>
      <em><strong>Controller Workspace (<code>--anim-tab controller</code>):</strong> Dot-grid curved Bezier state graph, <code>★</code>/<code>🔒</code>/<code>1D</code> state cards with live sim progress, bottom-left <strong>Live Pose PiP</strong> &amp; <code>Inspector / Masks &amp; Slot / Sockets</code> workbench</em>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_editor_debug.webp" alt="Studio Animation Editor Debug PlaytestObserve read-only cockpit with annotated state graph, colored tick strip, candidate edge cards, and pose audit" width="880"/>
</p>
<p align="center"><em><strong>Debug / <code>PlaytestObserve</code> Cockpit (<code>--anim-tab debug</code>):</strong> Purple read-only observation banner (<code>Observed rN</code> + <code>STALE</code> guard), clickable <strong>Failure Jump Targets</strong>, read-only annotated Bezier graph highlighting failed transitions, interactive colored tick strip &amp; card-based <strong>Evaluated Candidate Edges</strong> + <strong>Pose Audit</strong>.</em></p>

### Three Strictly Separated Editor Modes (`A2`, `A3`, `A6`, `0289`, `0297`)

| Mode | Clock & Evaluator Source | Write & Side-Effect Guarantees |
|---|---|---|
| **Clip Scrub (`Clip` Tab · `1`)** | Auto-discovers project `.animlib.json`, `.aanim`, and `.clipmeta.json` (plus `Library…` & searchable `Clip Library`); dispatches `AnimPreviewSampleEnvelope` with `(sessionId, documentRevision, requestSeq)` stale discarding and built-in 3D FK + socket/prop preview (`AnimViewportControl`), evaluating exact end-frame poses on looping clips. | Zero mutation of gameplay animator clocks, zero gameplay events emitted; draggable diamond markers (`1 Drag = 1 Undo`), lockable tracks, inline Event Inspector (`SetEventField`), and `LastGoodDocument` protection even on invalid drafts. |
| **Controller Simulate (`Controller` Tab · `2`)** | Auto-discovers project `.animcontroller.json` and runs pure-managed `AnimationControllerSimulator` sharing exact runtime state-arbitration, 1D blend, bone-mask, and slot rules, driving both live card progress bars and the bottom-left **Live Pose PiP** (`EvaluateLivePosePreview`). | Parameter sliders/triggers live only inside the preview session; node dragging is layout-only (`1 Drag = 1 Undo`, `ComputeSemanticHash()` invariant); dirty-draft Save-As & cancel guards protect unsaved templates; crash recovery (`RecoverPreviewSession`) rebuilds sessions cleanly. |
| **Playtest Observe (`Debug` Tab · `3`)** | Imports CLI `AnimVerificationReport` JSON (`Import Report…`), runs local verification (`Run Local Verify`), or inspects 300-tick `AnimatorTraceRecorder` captures (`atlantis.anim_playtest_diag/1`). | **Strictly read-only** — pins an immutable `ObservedDocument` / `ObservedRevision` (flagging `ObservedSnapshotStale` on concurrent edits), auto-jumps to failing character/state/transition/tick via `JumpToReportTarget`, explains every missed candidate transition (`ConditionFailed`, `ExitTimeNotReached`, `PreemptedByHigherPriority`), and restores pre-playtest selection & camera with untouched draft on exit. |

<details>
<summary><strong>Click to expand: Animated A2–A6 Co-Authoring &amp; Scrubbing Demos</strong></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_editor_clip.webp" alt="Animated Clip tab scrubbing skeleton overlay, root trajectory, slices, and locked footsteps event track" width="460"/><br/>
      <em>Clip Scrubbing &amp; Locked Track Demo (<code>A2</code>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_editor_controller.webp" alt="Animated Controller tab live state graph, 1D blend axis, UpperBody bone mask tree, Wave slot, Hit interrupt, and Playtest Observe scrubber" width="460"/><br/>
      <em>Controller Graph, Masks &amp; Playtest Scrub Demo (<code>A3–A6</code>)</em>
    </td>
  </tr>
</table>

</details>

---

## 4. Human + AI Co-Authoring, A/B Compare & Closed 11-Tool `anim.*` MCP Tier

Animators in `AnimationEditorWindow`, automation scripts via **`Atlantis.Animation.Cli`**, and AI agents via **`Atlantis.Mcp`** (`--anim-session` loopback or `--anim-dir` standalone) all transact through one single-writer **`AnimationAuthoringSession`** (`atlantis.anim.authoring/1`).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_ai_coauthoring.webp" alt="Animated walkthrough of Human + AI MCP animation co-editing with lock guard, preview diff, stale revision refusal, and selective undo" width="460"/><br/>
      <em><strong>Animated MCP Co-Authoring:</strong> Human lock → AI <code>TargetLocked</code> refusal → <code>preview_diff</code> &amp; <code>compare</code> → atomic commit → <code>StaleRevision</code> guard → selective undo preserving Human edit</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_ab_compare.webp" alt="Real 150-tick A/B speed-ramp weight comparison curves and 5-point co-authoring audit" width="460"/><br/>
      <em><strong>Real 150-Tick A/B Compare &amp; Audit:</strong> Baseline (<code>1.5/4.5</code>) vs. Candidate (<code>1.2/4.0</code>, <code>MaxWeightDelta = 0.155</code>, <code>0</code> duplicate footsteps), <code>Tick 12</code> missed-edge explain &amp; selective undo</em>
    </td>
  </tr>
</table>

> [!IMPORTANT]
> **Co-Authoring Safety Guarantees (Specs 0271, 0276, 0277, 0285, 0289):**
> - **Locks, Policy & Narrowing Scope:** Human-locked states, transitions, event tracks (e.g. `footsteps`), bone masks, and sockets reject AI writes **and AI Undo/Redo** with `TargetLocked`. `ReadOnly` / `ProposeOnly` policies block AI `Undo`/`Redo` both in-process and over loopback, and caller-supplied `AnimScope` intersection can only narrow host-granted permissions.
> - **Optimistic Concurrency & Idempotency:** Every write requires `expectedRevision` (`StaleRevision` + changed fields on drift) and `requestId` (same payload replays cached receipt; changed payload rejects with `RequestIdConflict`).
> - **Forward-Revision Selective Undo & LIFO Redo:** Undoing an earlier AI revision applies its exact inverse as a new forward revision while **preserving independent human edits** made afterward, blocks deletion with `UndoDependencyBlocked` if a subsequent edit touched nested events, blend children, or transitions under that state, unwinds redo stacks in strict LIFO order, and preserves equal-priority transition ordering.
> - **Explicit Atomic Save:** Commits mutate in-memory drafts only; disk writes require explicit `anim.save` (checked against external disk edits via `DiskModifiedExternally`).
> - **Clean-Room Verification & Pose Audit:** `batch-verify` validates manifest `overrideId` / path traversal / controller identity, executes real `Atlantis.Engine` package replay (`IAnimPackageReplayRunner`), and reports explicit `Measured` vs. `NotMeasured` out-of-mask pose audits evaluated against binary `.aanim` tracks (`AnimationAssetPoseEvaluator`).

<details>
<summary><strong>Click to expand: Closed 11-Tool <code>anim.*</code> MCP Surface (<code>Atlantis.Mcp --anim-session | --anim-dir</code>)</strong></summary>

| Tool | Purpose |
|---|---|
| `anim.describe` | List open controller documents, revisions, semantic hashes, compatible libraries, and active session policy. |
| `anim.read` | Read one controller's canonical JSON, revision, locks, and layout-invariant semantic hash. |
| `anim.validate` | Validate and dry-compile a controller, returning structured errors, warnings, and required `ClipId`s. |
| `anim.preview_diff` | Isolated dry-run of candidate operations returning semantic diffs and diagnostics with zero revision advance. |
| `anim.simulate` | Run deterministic fixed-step simulation over an `atlantis.anim_input_script/1` sequence. |
| `anim.compare` | Run deterministic A/B comparison against candidate operations/JSON over the same speed curve (weights, gait phase, duplicate events, overlay deltas). |
| `anim.inspect` | Inspect a state, transition, bone mask, socket, overlay slot, or per-tick missed-edge condition explanation + jump target. |
| `anim.commit` | Atomic scoped transaction commit (`expectedRevision`, idempotent `requestId`, forced `actor = Ai`). |
| `anim.undo` / `anim.redo` | Forward-revision selective undo/redo preserving unrelated edits and checking dependencies. |
| `anim.save` | Guarded atomic disk write (never implicit on commit; detects external disk changes). |

</details>

---

## 5. Quick Commands & Milestone Matrix (`A0`–`A6`)

<details>
<summary><strong>Click to expand: glTF Import/Append, Animation CLI, MCP &amp; CTest Verification Commands</strong></summary>

```powershell
# 1. Import a skinned character emitting persistent ClipId library (<name>.animlib.json)
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=knight.glb --output-dir=out/knight --name=knight --content-root=content --catalog-source=assets/asset_catalog.txt

# 2. Reimport preserving ClipIds across clip reorders, or append animation-only glTF onto an existing skeleton
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=knight_reordered.glb --output-dir=out/knight --name=knight --existing-library=out/knight/knight.animlib.json
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=wave_only.glb --output-dir=out/knight_wave --name=wave --append-to-library=out/knight/knight.animlib.json

# 3. Headless Animation CLI: validate, compile, package, A/B compare, and clean-room batch-verify
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll validate hero.animcontroller.json --library knight.animlib.json
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll package --dir .\anim_src --out .\anim_pkg
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll compare baseline.animcontroller.json candidate.animcontroller.json --script ramp.json
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll batch-verify --dir .\anim_src --script ramp.json --out-pkg .\anim_pkg --out-report .\report.json

# 4. Launch Standalone Studio Animation Editor (no Vulkan runtime required) or smoke test
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim --anim-tab controller
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim-smoke

# 5. Launch Atlantis MCP in Animation co-editing mode (attach to Editor loopback or standalone dir)
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --anim-session .\anim-session.json
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --anim-dir .\anim_src

# 6. Run full Animation V1 verification suite (C++ CPU/GPU + C ABI + C# + Editor + MCP, Fatal VVL = 0)
.\build\tests\asset_system\Release\atlantis_asset_system_tests.exe "[animation]"
.\build\tests\runtime\Release\atlantis_runtime_tests.exe "[animation]"
.\build\tests\runtime\Release\atlantis_runtime_gpu_tests.exe "[animation]"
ctest --test-dir build -C Release --output-on-failure -R "^(runtime_capi|csharp: rules|csharp: anim|csharp: engine (animation-headless|anim-|live-anim)|editor_app:|mcp:)"
```

</details>

<details>
<summary><strong>Click to expand: Complete Animation V1 Milestone Matrix (<code>A0</code>–<code>A6</code>)</strong></summary>

| Stage | Spec / Plan / ADR | PR (Merged) | Highlights |
|---|---|---|---|
| **A0** | `0271` · ADR `0308` | `#684` (`ae131dfe`) | Clip binding diagnostics & late async re-bind, multi-loop events & `ExitTime == 1` boundary, single-step ownership, 60-tick deactivation freeze parity, independent `prevSpeed` + zero-pop `A → B → C` interrupt snapshot, opt-in trace, and zero-NuGet `Atlantis.Animation.Authoring` OCC/lock/selective-undo core. |
| **A1** | `0273` · ADR `0310` | `#687` (`68907f01`) | Canonical bone-path `skeletonSignature` (C++/C# bit-identical), joint remap tables, `atlantis.anim_library/1` persistent `ClipId`, reorder-safe `--existing-library` reimport diff, meshless `--append-to-library`, helper-node normalization, and two-stage multi-part sharing (1 pose eval/character + direct GPU palette reuse). |
| **A2** | `0276` · ADR `0313` | `#689` (`a4f7bd94`) | Isolated absolute-time `sampleClipPreview` with stale `(sessionId, rev, seq)` filtering, root trajectory & loop-seam metrics, `atlantis.anim_clip_meta/1` slices/multi-track events/locks, `AnimationEditorWorkspaceModel` (`1 Drag = 1 Undo`, `LastGoodDocument`), and Avalonia `AnimationEditorWindow` Clip tab. |
| **A3** | `0277` · ADR `0314` | `#690` (`18d0fe81`) | Override maps (`atlantis.anim_override/1`), character bindings (`atlantis.anim_binding/1`), managed compiler & standalone `atlantis.anim_package/1`, zero-Authoring `AnimationGraphLoader`, loopback `atlantis.anim.authoring/1`, `Atlantis.Animation.Cli`, closed `anim.*` MCP tier, and `AnimationEditorWindow` Controller Graph tab. |
| **A4** | `0279` · ADR `0316` | `#692` (`44df4bf2`) | Multi-clip `blendSkinPosesMulti`, batched pose submission & time-ownership isolation (C ABI `v1.14`, `IAnimationPoseView`), 1D Blend Motion with shared normalized gait phase & deduplicated `SharedPhaseTrack` events, `AnimationControllerSimulator.Compare`, `anim.compare`, and Editor 1D threshold axis preview. |
| **A5** | `0282` · ADR `0319` | `#695` (`ebabc8f6`) | Subtree bone masks (`0.0` bit-preserving lower-body delta), layered pose submission & pre-IBM zero-lag bone sockets (C ABI `v1.16`, `IAnimationLayerView`), single prioritized `UpperBody` one-shot overlay slot with exact termination reasons, out-of-mask/socket auditing, and Editor bone-mask tree + socket/slot testing. |
| **A6** | `0285` · ADR `0322` | `#698` (`7fa01b95`) | 300-tick `AnimatorTraceRecorder` ring diagnostics (`atlantis.anim_playtest_diag/1`) + `IPlaytestTrace` correlation, missed-edge condition explanations, windowless `batch-verify` (`atlantis.anim_verification_report/1`) + report-to-Editor jumps, strict read-only `PlaytestObserve` mode & crash recovery, `0 B/tick` steady state across 64 mixed animators, Forward/Deferred masked-overlay + zero-lag socket captures, and `16 → 17 → 1 → 17` & 1,000-crowd + 1 hero coexistence (`VVL = 0`). |
| **V1 Audit B1** | `B01–B03` | `#701` (`f68e0cee`) | Clean-room `batch-verify` runtime package replay (`EnginePackageReplayRunner`), manifest `overrideId`/path-traversal/identity hardening, and real binary `.aanim` FK pose evaluator (`Measured` vs. `NotMeasured` audit provenance). |
| **V1 Audit B2** | `C01–C03`, `E01–E02` | `#702` (`08106607`) | Fail-closed policy & lock checks on AI `Undo`/`Redo`, narrowing `AnimScope.Intersect`, nested subtree `UndoDependencyBlocked` protection, strict LIFO redo & transition-order preservation, Editor Save-As & dirty-draft cancel guards, and immutable `ObservedDocument`/`ObservedSnapshotStale` in `PlaytestObserve`. |
| **V1 Audit B3** | `R01–R02`, `N01–N04` | `#704` (`830a4394`) | Non-looping `Blend1D` clamp, short-target crossfade completion, `AnimatorHost` `A → B → C` interrupt snapshots, dynamic-path release & phase handover, late/replaced clip rebinding, bone-name remapping across reordered runtime skeletons, synchronized preview/multi-part socket poses, single owning rig root, multi-hop socket cycle rejection + frame-1 topological sync, and multi-sample rigid pose blending. |
| **V1 Audit B4** | `0289` (`E03`, `T01`) | `#706` (`78f2ed86`) | Editor project clip/controller discovery, live `.aanim` + FK socket/prop scrubbing (exact end-frame scrub), enabled **`Debug` tab** with report import & auto-jump, **`0`-alloc steady-state** C++ `prepareGpuPalette()` (`partBindingGeneration_` + in-place `scratchMeshCounts_`) & `isCrowdCacheEligible` filtering (`0` unhit crowd bakes on `64 × 13-part`), active `1 / 64×13 / 1K+hero` CPU benchmarks, and real standalone Animation V1 package integration on `RuinsAdventure` (`PlayerVisualEntity` + `Idle`/`Move`/`Jump`/`Land`/`Celebrate` overlay). |
| **Studio UI** | `0297` | `#709` (`f44c4ea5`) | Dark-graphite Studio visual redesign of `AnimationEditorWindow` reusing `UiEditorTheme`: modular `AnimViewportControl` (3D FK rig, grid, root trajectory, RGB socket triad/prop, orbit/zoom), `AnimTimelinePanel` (lockable striped lanes, draggable diamond events `1 Drag = 1 Undo`), `AnimControllerGraphCanvas` (dot-grid Bezier graph, `★`/`🔒`/`1D` state cards, bottom-left Live Pose PiP), `AnimDebugPanel` (purple read-only `PlaytestObserve` cockpit, colored tick strip, candidate edge cards), 3-subtab Controller workbench, shortcuts, and standalone `--anim` / `--anim-tab` / `--anim-smoke` CLI entry. |

</details>
