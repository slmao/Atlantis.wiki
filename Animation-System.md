# Animation System & Editor (`Animation V1` + `V1.1`)

Atlantis ships a **deterministic, zero-allocation skeletal and rigid animation stack** designed so animators and AI agents operate on the exact same project index, versioned assets, authoring rules, and runtime pose evaluator:
- **Animation V1 (`A0–A6` + Audit Hardening + Studio UI Redesign):** Specs `0271, 0273, 0276, 0277, 0279, 0282, 0285, 0289, 0297`; ADRs `0308, 0310, 0313, 0314, 0316, 0319, 0322`; PRs `#684, #687, #689, #690, #692, #695, #698, #701, #702, #704, #706, #709`.
- **Animation V1.1 (`Batches 1–6` — Production Project Pipeline, Identity, Verification, Co-Authoring Parity, Unified Pose Cache & `RuinsAdventure` Acceptance):** Specs `0300, 0303, 0305, 0308, 0311, 0315`; ADRs `0335, 0338, 0339, 0342, 0345, 0349`; PRs `#713, #715, #717, #721, #725, #730`.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_locomotion_layered.webp" alt="Atlantis Animation V1 live Vulkan PBR 3D hero locomotion, 1D blend, UpperBody bone mask Wave, HandSocket sword, and Hit interrupt" width="880"/>
</p>
<p align="center"><em><strong>Animated Live Vulkan PBR Capture (<code>A4</code> + <code>A5</code> + <code>A6</code> · <code>VVL = 0</code>):</strong> Full canonical V1 sequence driven by <code>AnimatorHost</code> over C ABI <code>v1.16</code> — <code>Idle</code> → <code>Move</code> 1D Blend (<code>Walk@1.5</code> → <code>50/50@3.0</code> → <code>Run@4.5 m/s</code> with shared gait phase) → <code>UpperBody</code> Bone Mask <code>Wave</code> slot + zero-lag pre-IBM <code>HandSocket</code> sword while legs keep sprinting → <code>AnyState → Hit</code> cancelling the overlay slot cleanly → recovery to <code>Idle</code>.</em></p>

| Dimension | Verified Result |
|---|---|
| **Deterministic Clocks & Blending (`A0`, `A4`)** | Multi-loop event scans (`5` events across `2.4 s` wrap), `ExitTime == 1` & near-`1` wrap exits, single-step tick ownership, inactive-entity freeze parity, independent `prevSpeed` + zero-pop `A → B → C` interrupt snapshots (native + `AnimatorHost`), short non-looping crossfade completion, non-looping **1D Blend** end-frame clamping, shared gait phase & deduplicated `SharedPhaseTrack` footsteps (`\|normTime delta\| <= 1e-4`), and late/replaced clip rebinding. |
| **Project Index & Persistent Identity (`A1`, `V1.1 B1–B2`, `B6`)** | Shared `AnimationProjectIndex` across Studio/CLI/Verifier/MCP (manifest-aware `cookedDir` discovery + `--cooked-dir` staging override, `.clipmeta.json` canonical + `.animclip.json` read-compatible & conflict-blocking, distinct `Apply` vs atomic `Save`/`Save As`); canonical bone-path `skeletonSignature` (C++/C# bit-identical); persistent reorder-safe **`(SourceGuid, ClipId)`** identity across `.animlib.json`, compiled `clipBindings`, `Atlantis.Engine` load-time compact-index binding (`0 B/tick`), native external-clip loading, and C ABI `v1.21` (`atlantis_rt_animation_get_clip_identity`); sibling `*.anim.gltf` auto-append + `--source-guid` in `atlantis_project`/`atlantis_gltf_importer`. |
| **Unified Pose Cache, Masks, Sockets & Telemetry (`A5`, `V1.1 B5`)** | Weighted subtree **UpperBody Bone Mask** (`0.0` bit-preserving lower-body delta), prioritized one-shot overlay slot, and **pre-IBM forward-kinematics bone sockets** with multi-hop cycle rejection and 0-frame lag (C ABI `v1.16`). **Driver-keyed unified pre-IBM pose cache** shared across `syncSocketAttachments()`, `sampleClipPreview()`, and `prepareGpuPalette()`, topology-maintained `0 B` `socketSyncOrder_`, single-owner **driven-part playback refusal**, and compact `AnimationHostStats` telemetry over C ABI **`v1.23`** (`atlantis_rt_animation_get_stats`). |
| **GPU Skinning, Crowds & Zero-Alloc (`A4`, `A6`, `0289`, `V1.1 B5–B6`)** | Dual-tier Vulkan SSBO palette: continuous dynamic hero path + **60 Hz GPU crowd pose cache** (`> 16` threshold); **`64 × 13-part + 64` socketed props = `64` pose evals, `64` cache hits, `0 B` steady-state C++ allocs** (`0.001 s`); **1,000 crowd + 1 layered socketed hero** (`VVL = 0`); **`0 B/tick`** managed steady state across 64 mixed animators; real CC0 skinned **`RuinsHero` + `RuinsGuardian`** (`Walk` `0.8 s` vs `1.6 s` isolation, appended `Celebrate`, `RightHandSocket` `relic_torch`, gameplay-layer footstep `eventId = 1001` → `fx.ruins.footstep_dust` VFX) verified from a cold-start outside-repo standalone `RuinsAdventure.exe` (`0.099 ms/tick`, `gcGen0/1/2 = 0`, `VVL = 0`). |
| **Human + AI Co-Authoring & Four-Tier Verification (`A2–A3`, `A6`, `V1.1 B3–B4`)** | Zero-NuGet `Atlantis.Animation.Authoring` single-writer OCC across **Controllers, Clip Metadata, Bindings & Overrides** (`documentKind` routing on the unchanged closed **11-tool `anim.*` MCP tier**); enriched `anim.describe` & `anim.compare` (`stateFirstEntryDiffs`, `stageForReview`); Avalonia **`AnimationEditorWindow`** with explicit `AnimPreviewSourceKind` (`--anim-demo` vs real-project zero-fallback), complete Controller controls + side-by-side **AI Proposal Review** (`Accept`/`Reject`/`Undo AI Tx`), and **`Debug`** telemetry + version-matched report imports; **4-tier verification** (`LogicSimulation` / `PackageReplay` / `AssetPose` / `IsolatedPublish`), `release-check --isolated-package`, and `atlantis_project` `check`/`build`/`run`/`test`/`publish` authoring-boundary enforcement. |

---

## 1. Architecture: C# Control, C++ Evaluation & Single-Writer Co-Authoring

Gameplay and AI character controllers submit typed parameters (`Speed`, `Grounded`, `Hit`) and one-shot slot requests (`Wave`, `Celebrate`). **`Atlantis.Engine` (`AnimatorHost`)** owns fixed-tick state arbitration, clocks, shared gait phase, event intervals, and load-time `(SourceGuid, ClipId)` compact-index binding — submitting compact batched pose commands over **`atlantis_runtime_capi` (`v1.14`–`v1.23`)** into C++ **`AnimationHost`**, which evaluates local TRS blends, masked overlays, pre-IBM bone sockets, and GPU SSBO skinning palettes once per driver root via a unified pre-IBM pose cache.

```mermaid
flowchart LR
    subgraph Clients["Authoring & Automation Clients"]
        Editor["AnimationEditorWindow<br/>(Clip · Controller + AI Review · Debug + Telemetry)"]
        Mcp["Atlantis.Mcp<br/>(Closed 11-Tool anim.* · documentKind)"]
        Cli["Atlantis.Animation.Cli & atlantis_project<br/>(Compile · Package · Compare · 4-Tier Verify · Release-Check)"]
    end

    subgraph Authoring["Pure-Managed Authoring Kernel (0 NuGet)"]
        Auth["Atlantis.Animation.Authoring<br/>AnimationProjectIndex (.clipmeta.json)<br/>Single-Writer OCC (Controller/Clip/Binding/Override)<br/>Locks · Selective Undo · Compiler · Simulator<br/>Loopback atlantis.anim.authoring/1"]
    end

    subgraph Runtime["Game Runtime & Vulkan GPU (Zero Authoring Dependency)"]
        Engine["Atlantis.Engine (0 B/tick)<br/>AnimationGraphLoader · AnimatorHost<br/>(SourceGuid, ClipId) Binding · IAnimationView<br/>300-Tick Playtest Ring · AnimationRuntimeStats"]
        Native["C++ AnimationHost & AssetSystem<br/>C ABI v1.14–v1.23 · External Clip Loader<br/>Unified Driver Pose Cache · 0 B Topology Sockets<br/>Driven-Part Ownership · AnimationHostStats"]
        GPU["Vulkan GPU Skinning & Crowds<br/>48 B SkinMatrix3x4 SSBO · 60 Hz Crowd Cache (>16)<br/>Forward · Deferred · 4-Cascade CSM · VVL = 0"]
    end

    Editor --> Auth
    Mcp --> Auth
    Cli --> Auth
    Auth -- "atlantis.anim_package/1 +<br/>atlantis.anim_dependencies/1<br/>(Runtime Data Only)" --> Engine
    Engine -- "Batched P/Invoke<br/>(0 B steady state)" --> Native
    Native --> GPU
```

> [!NOTE]
> **Hard Module Boundaries (ADRs 0308, 0339, 0349 / `check_csharp_rules.cmake`):** `Atlantis.Engine` loads standalone compiled `atlantis.anim_compiled/1` and `atlantis.anim_package/1` assets via `AnimationGraphLoader` with **zero reference** to `Atlantis.Animation.Authoring`, `Atlantis.Animation.Cli`, Avalonia, VFX modules, or source `.glb`/`.gltf` files. `atlantis_project publish` enforces authoring-binary isolation and passes `release-check --isolated-package`; animation events (such as `RuinsAdventure` footstep `eventId = 1001`) are dispatched to VFX strictly in gameplay code.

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
| **Skeleton Signatures, `(SourceGuid, ClipId)` & Multi-Part Rigs** | Bone-path hierarchy + quantized bind TRS produce a deterministic 64-bit `skeletonSignature`. `atlantis_gltf_importer` emits `<name>.animlib.json` (`atlantis.anim_library/1`) with persistent `ClipId`s + `artifactPath`/`contentHash`, supports `--existing-library` reimport and meshless `--append-to-library` (with optional `--source-guid`, auto-invoked by `atlantis_project` for sibling `*.anim.gltf`). Both managed (`Atlantis.Engine` load-time compact-index binding, `0 B/tick`) and native `AnimationHost` resolve disambiguated **`(SourceGuid, ClipId)`** pairs (`two-walks` isolation) and external clips deterministically, exposed via C ABI `v1.21` (`atlantis_rt_animation_get_clip_identity`). | Specs 0273, 0303, 0315 · ADRs 0310, 0338, 0349 |
| **1D Blend Motion & Shared Gait Phase** | `AddBlend1DState` blends sorted clip thresholds (`Walk@1.5`, `Run@4.5 m/s`) using one shared normalized gait phase to eliminate foot skating, emits footsteps once per cycle via `SharedPhaseTrack` (or `DominantChildOnly`), and submits batched absolute-time pose samples via optional `IAnimationPoseView` (C ABI `v1.14`) with explicit time-ownership isolation from direct `Play`/`PlayBatch`. | Spec 0279 · ADR 0316 |
| **UpperBody Mask, One-Shot Slot, Sockets & Unified Pose Cache** | Weighted subtree bone masks (`Spine` subtree = `1.0`, legs = `0.0`) preserve weight-`0` joints bit-for-bit. A single prioritized `UpperBody` overlay slot supports fade-in/out, `PlaySerial`, `CanPlayOverlaySlot`, and explicit termination reasons (`Completed`, `PreemptedByHigherPriority`, `CancelledByFullBodyState`, `CancelledByRequest`). Pre-IBM bone sockets sync attached entities via a topology-maintained flat `socketSyncOrder_` (`0 B` steady state, multi-hop cycle rejection, 0-frame lag, C ABI `v1.16`). A **unified driver-keyed pre-IBM pose cache** (`driverPoseCache_`) is shared across `syncSocketAttachments()`, `sampleClipPreview()`, and `prepareGpuPalette()` (`64 × 13-part + 64` props = **`64` evals, `64` cache hits, `0 B` allocs**), driven rig parts reject direct playback, and **`AnimationHostStats`** exposes live counters over C ABI **`v1.23`** (`atlantis_rt_animation_get_stats`). | Specs 0282, 0311 · ADRs 0319, 0345 |

### Real Skinned `RuinsAdventure` Acceptance (`Spec 0315 · ADR 0349`)

`examples/csharp/RuinsAdventure` ships the full end-to-end Animation V1.1 production pipeline with CC0-1.0 skinned characters, external clip append, socket props, and decoupled gameplay VFX:
- **`RuinsHero` (`ruins_hero.gltf`, 8 bones) + External `Celebrate` (`ruins_hero_celebrate.anim.gltf`, reordered joints):** Non-renderable rig root `PlayerEntity` drives skinned part `PlayerVisualEntity` (`Idle`, 1D `Walk`/`Run`, `Jump`, `Land`, and appended `UpperBody` `Celebrate` overlay) and attaches `relic_torch.mesh.txt` (`PlayerPropEntity`) to `RightHandSocket` with zero frame lag.
- **Dual-Character `(SourceGuid, ClipId)` Isolation:** `RuinsGuardian` (`ruins_guardian.gltf`, 7 bones) also defines `Idle` and `Walk` (`1.6 s` vs. Hero's `0.8 s`) in the same scene, verifying zero cross-character clip-name collision.
- **Zero-Coupling Gameplay Footstep VFX:** Canonical `ruins_hero.clipmeta.json` fires `eventId = 1001` on `Walk`/`Run`; `RuinsAdventureModule` listens in gameplay code and spawns `fx.ruins.footstep_dust` via `VfxPackageLoader` (zero animation → VFX dependency).
- **Cold-Start Isolated Publish Baseline (Windows Release, Vulkan, `VVL = 0`):** `atlantis_project publish` emits an isolated outside-repo standalone `RuinsAdventure.exe` (`0` leaked authoring DLLs/sources, `release-check --isolated-package` green) running 457-tick `full_clear` at `0.099 ms/tick` (`gpuFrameP50 = 0.100 ms`, `gpuFrameP95 = 0.150 ms`, `gcGen0/1/2 = 0`, `ActiveRoots = 2`, `SharedPaletteParts = 1`, `ActiveSocketAttachments = 1`).

### Hero + Instanced Crowd Coexistence (`> 16` 60 Hz Cache Threshold)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_crowd_hero.webp" alt="Live Vulkan PBR animation of 1 dynamic layered socketed hero coexisting with 35 same-mesh instanced crowd units on the 60 Hz SSBO cache" width="840"/>
</p>
<p align="center"><em><strong>Animated Live Vulkan Capture (<code>VVL = 0</code>):</strong> Foreground dynamic hero (<code>ForceDynamicPath = true</code>, 1D Blend + <code>UpperBody</code> Wave + <code>HandSocket</code> sword) shares the <strong>exact same skinned mesh</strong> with 35 phase-offset background units served straight from the 60 Hz GPU SSBO crowd pose cache (verified up to 1,000 crowd + 1 dynamic hero in <code>atlantis_runtime_gpu_tests</code>).</em></p>

---

## 3. Studio Animation Editor (`AnimationEditorWindow` · `Specs 0297, 0300, 0305, 0308, 0311`)

Accessible from **`Window → Animation Editor`** inside [Windows Editor](Windows-Editor) or standalone without a 3D Vulkan runtime via **`Atlantis.Editor.exe --anim [<path>] [--anim-tab clip|controller|debug] [--anim-demo]`**, `AnimationEditorWindow` shares Atlantis's slate-obsidian `UiEditorTheme` across modular Avalonia panels (`AnimViewportControl`, `AnimTimelinePanel`, `AnimControllerGraphCanvas`, `AnimDebugPanel`) while keeping `Atlantis.Editor.Model` 100% Avalonia-free. Opening a real project path never silently falls back to procedural showcase rigs — `AnimPreviewSourceKind` (`RealTrack`, `BindPose`, `RuntimePreview`, `None`, or explicit `--anim-demo` `DemoShowcase`) and missing-asset prompts are surfaced explicitly.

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

### Three Strictly Separated Editor Modes (`A2`, `A3`, `A6`, `0289`, `0297`, `V1.1 B1/B3/B4/B5`)

| Mode | Clock & Evaluator Source | Write & Side-Effect Guarantees |
|---|---|---|
| **Clip Scrub (`Clip` Tab · `1`)** | Uses shared **`AnimationProjectIndex`** to discover `.animlib.json`, cooked `.aanim` (manifest-aware `cookedDir`), and canonical `.clipmeta.json` (`.animclip.json` read-compatible & conflict-blocking); dispatches `AnimPreviewSampleEnvelope` with `(sessionId, documentRevision, requestSeq)` stale discarding and explicit `AnimPreviewSourceKind` (`RealTrack` / `BindPose` / `DemoShowcase`), evaluating exact end-frame poses on looping clips. | Zero mutation of gameplay animator clocks, zero gameplay events emitted; draggable diamond markers (`1 Drag = 1 Undo`), lockable tracks, inline Event Inspector (`SetEventField`), `OpenFromLibraryClip` disk reopen, distinct **`Apply`** vs. atomic **`Save` / `Save As`**, unified cross-document dirty guards, and `LastGoodDocument` protection. |
| **Controller Simulate (`Controller` Tab · `2`)** | Discovers project `.animcontroller.json`, `.animbinding.json`, and `.animoverride.json` via `AnimationProjectIndex` and runs pure-managed `AnimationControllerSimulator` sharing exact runtime state-arbitration, 1D blend, bone-mask, and slot rules, driving live card progress bars and the bottom-left **Live Pose PiP** (`EvaluateLivePosePreview`). | Full Studio editing parity (parameter add/edit/remove, transition condition/priority/blend/exit-time, bone-mask creation & continuous weight sliders, socket creation & local TRS, real library clip pickers, binding switcher) plus side-by-side **AI Proposal Review** (`Accept` / `Reject` / `Undo AI Tx` with concurrent-edit stale conflict detection); layout drags remain `ComputeSemanticHash()`-invariant (`1 Drag = 1 Undo`). |
| **Playtest Observe (`Debug` Tab · `3`)** | Imports CLI `AnimVerificationReport` JSON (`Import Report…` with **version-matched provenance**, `verificationTier`, `maskAuditStatus`), runs local verification (`Run Local Verify`), inspects 300-tick `AnimatorTraceRecorder` captures (`atlantis.anim_playtest_diag/1`), and displays the compact **`ANIMATION TELEMETRY`** card (`ActiveRoots`, `PoseEvals`, `Sockets`, `CacheHits`, `Rebuilds/Allocs` from C ABI `v1.23`). | **Strictly read-only** — pins an immutable `ObservedDocument` / `ObservedRevision` (flagging `ObservedSnapshotStale` on concurrent edits), auto-jumps to failing character/state/transition/tick via `JumpToReportTarget`, explains every missed candidate transition (`ConditionFailed`, `ExitTimeNotReached`, `PreemptedByHigherPriority`), and restores pre-playtest selection & camera with untouched draft on exit. |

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
> **Co-Authoring Safety & Four-Tier Verification Guarantees (Specs 0271–0289, 0300, 0305, 0308):**
> - **Unified Multi-Document OCC (`documentKind`):** Controllers, Clip Metadata, Bindings, and Override Maps (`AnimationAssetDocumentSession`) all transact over the **unchanged 11-tool `anim.*` MCP tier** via optional `documentKind` (`controller` | `clip` | `binding` | `override`), sharing the exact same `expectedRevision`/`StaleRevision`, idempotent `requestId`, `AnimPolicyMode`, narrowing `AnimScope`, `TargetLocked` checks on writes and AI `Undo`/`Redo`, and explicit atomic `anim.save`.
> - **Side-by-Side AI Proposal Review:** `anim.compare` evaluates clip-metadata events, reports exact `stateFirstEntryDiffs` (e.g., `Run` entering ticks earlier with `0` duplicate footsteps), and supports `stageForReview: true` to hand proposals into Studio's Review panel (`Accept` / `Reject` / `Undo AI Tx` with concurrent human-edit conflict detection).
> - **Forward-Revision Selective Undo & LIFO Redo:** Undoing an earlier AI revision applies its exact inverse as a new forward revision while **preserving independent human edits** (e.g., concurrent `RightHandSocket` edits or locked `footsteps` tracks), blocks deletion with `UndoDependencyBlocked` on nested child dependencies, and unwinds redo stacks in strict LIFO order.
> - **Four-Tier Verification & Isolated Release Check (`Spec 0305`):** `batch-verify` and `release-check` classify evidence across four tiers — **`LogicSimulation`**, **`PackageReplay`**, **`AssetPose`** (binary `.aanim` FK out-of-mask pose audit; orthogonal `--allow-unmeasured-pose` vs measured mask-leak gate), and **`IsolatedPublish`** (`atlantis.anim_dependencies/1` + `--isolated-package` verifying zero authoring binaries/sources and zero missing cooked assets).

<details>
<summary><strong>Click to expand: Closed 11-Tool <code>anim.*</code> MCP Surface (<code>Atlantis.Mcp --anim-session | --anim-dir</code>)</strong></summary>

| Tool | Purpose |
|---|---|
| `anim.describe` | List open controllers, clip-metadata/binding/override summaries, per-library clip records (`clipId`, `sourceGuid`, `durationSeconds`, `skeletonSignature`, `artifactPath`), skeleton bone names, `operationKinds`, active locks, and effective policy/scope. |
| `anim.read` | Read canonical JSON, revision, locks, and semantic hash for any `documentKind` (`controller` \| `clip` \| `binding` \| `override`). |
| `anim.validate` | Validate and dry-compile a controller (or validate clip/binding/override docs), returning structured errors, warnings, and required `(SourceGuid, ClipId)` bindings. |
| `anim.preview_diff` | Isolated dry-run of candidate operations across any `documentKind`, returning semantic diffs and diagnostics with zero revision advance. |
| `anim.simulate` | Run deterministic fixed-step simulation over an `atlantis.anim_input_script/1` sequence. |
| `anim.compare` | Run clip-metadata-aware deterministic A/B comparison over the same speed curve (weights, gait phase, `stateFirstEntryDiffs`, duplicate events, overlay deltas) with optional `stageForReview: true` Studio review handoff. |
| `anim.inspect` | Inspect a state, transition, bone mask, socket, overlay slot, or per-tick missed-edge condition explanation + jump target. |
| `anim.commit` | Atomic scoped transaction commit across any `documentKind` (`expectedRevision`, idempotent `requestId`, forced `actor = Ai`). |
| `anim.undo` / `anim.redo` | Forward-revision selective undo/redo preserving unrelated human edits and checking nested dependencies. |
| `anim.save` | Guarded atomic disk write (never implicit on commit; detects external disk changes and honors `AllowAiDiskSave`). |

</details>

---

## 5. Quick Commands & Milestone Matrix (`V1` + `V1.1`)

<details>
<summary><strong>Click to expand: glTF Import/Append, Animation CLI, <code>atlantis_project</code>, MCP &amp; CTest Commands</strong></summary>

```powershell
# 1. Import a skinned character emitting persistent (SourceGuid, ClipId) library (<name>.animlib.json)
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=ruins_hero.gltf --output-dir=out/ruins_hero --name=ruins_hero --content-root=content --catalog-source=assets/asset_catalog.txt

# 2. Reimport preserving ClipIds across clip reorders, or append meshless animation-only glTF (with optional --source-guid)
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=ruins_hero_reordered.gltf --output-dir=out/ruins_hero --name=ruins_hero --existing-library=out/ruins_hero/ruins_hero.animlib.json
.\build\src\tools\gltf_importer\Release\atlantis_gltf_importer.exe `
  --input=ruins_hero_celebrate.anim.gltf --output-dir=out/ruins_hero_celebrate --name=ruins_hero_celebrate `
  --append-to-library=out/ruins_hero/ruins_hero.animlib.json --source-guid=<guid>

# 3. Headless Animation CLI: validate, package, A/B compare, 4-tier batch-verify, and isolated release-check
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll validate hero.animcontroller.json --dir .\assets\animations --cooked-dir .\cooked
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll package --dir .\assets\animations --cooked-dir .\cooked --out .\cooked\anim_package
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll compare baseline.animcontroller.json candidate.animcontroller.json --script ramp.json
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll batch-verify --dir .\assets\animations --cooked-dir .\cooked --tier asset-pose --script ramp.json --out-report .\report.json
dotnet .\build\csharp\Release\Atlantis.Animation.Cli\Atlantis.Animation.Cli.dll release-check --isolated-package .\publish\win-x64\cooked\anim_package --cooked-dir .\publish\win-x64\cooked

# 4. Standalone C# project pipeline (auto-appends sibling *.anim.gltf, builds & validates anim_package, enforces authoring isolation)
.\build\src\tools\project_cli\Release\atlantis_project.exe check .\examples\csharp\RuinsAdventure
.\build\src\tools\project_cli\Release\atlantis_project.exe publish .\examples\csharp\RuinsAdventure --target windows --out .\publish\ruins

# 5. Launch Standalone Studio Animation Editor (real project = zero demo fallback; --anim-demo = built-in showcase)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim .\examples\csharp\RuinsAdventure --anim-tab controller
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim --anim-demo --anim-tab clip
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim-smoke

# 6. Launch Atlantis MCP in Animation co-editing mode (attach to Editor loopback or standalone dir)
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --anim-session .\anim-session.json
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --anim-dir .\examples\csharp\RuinsAdventure\assets\animations

# 7. Run full Animation V1 + V1.1 verification suite (C++ CPU/GPU + C ABI v1.23 + C# + Editor + MCP, Fatal VVL = 0)
.\build\tests\asset_system\Release\atlantis_asset_system_tests.exe "[animation]"
.\build\tests\runtime\Release\atlantis_runtime_tests.exe "[animation]"
.\build\tests\runtime\Release\atlantis_runtime_gpu_tests.exe "[animation]"
ctest --test-dir build -C Release --output-on-failure -R "^(runtime_capi|csharp: rules|csharp: anim|csharp: engine (animation-headless|anim-|live-anim|ruins-adventure)|editor_app:|mcp:)"
```

</details>

<details>
<summary><strong>Click to expand: Complete Animation Milestone Matrix (<code>V1 A0–A6</code> + <code>V1.1 B1–B6</code>)</strong></summary>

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
| **V1.1 B1** | `0300` · ADR `0335` | `#713` (`7091e6bf`) | Unified `AnimationProjectIndex` across Studio/CLI/Verifier/MCP (manifest-aware `cookedDir` discovery, `.clipmeta.json` canonical + `.animclip.json` read-compatible & conflict-blocking), Clip `OpenFromLibraryClip` disk reopen, distinct `Apply` vs. atomic `Save`/`Save As`, and unified cross-document dirty guards. |
| **V1.1 B2** | `0303` · ADR `0338` | `#715` (`c1ee4765`) | End-to-end `(SourceGuid, ClipId)` identity & runtime resolution (`two-walks` disambiguation), additive `artifactPath`/`contentHash` on `.animlib.json` & compiled `clipBindings`, `Atlantis.Engine` load-time compact-index binding (`0 B/tick`), native `AnimationHost` deterministic library/external-clip loading, and additive C ABI `v1.21` (`atlantis_rt_animation_get_clip_identity`). |
| **V1.1 B3** | `0305` · ADR `0339` | `#717` (`8436c0b0`) | Four verification tiers (`LogicSimulation` / `PackageReplay` / `AssetPose` / `IsolatedPublish`), orthogonal `AllowUnmeasuredPose` vs. measured mask-leak gate, unsupported script action errors, `atlantis.anim_dependencies/1` & CLI `release-check`, `sdk.tools.animTool` + `atlantis_project` `check`/`build`/`run`/`test`/`publish` authoring-binary boundary enforcement, and version-matched Editor Debug report imports. |
| **V1.1 B4** | `0308` · ADR `0342` | `#721` (`261cae15`) | `AnimationAssetDocumentSession` (single-writer OCC for Bindings/Overrides/Clip Metadata via optional `documentKind` on the unchanged 11-tool `anim.*` MCP tier), enriched `anim.describe` & clip-metadata-aware `anim.compare` (`stateFirstEntryDiffs`, `stageForReview`), Studio AI Proposal Review card (`Accept`/`Reject`/`Undo AI Tx`) + complete Controller editing controls, and explicit `AnimPreviewSourceKind` + `--anim-demo` eliminating silent showcase fallback on real projects. |
| **V1.1 B5** | `0311` · ADR `0345` | `#725` (`48c42271`) | Unified driver-keyed pre-IBM pose cache shared across `syncSocketAttachments()`, `sampleClipPreview()`, and `prepareGpuPalette()` (`64 × 13-part + 64` props = `64` evals, `64` cache hits, `0 B` steady allocs), topology-maintained `0 B` `socketSyncOrder_`, driven-part single-owner playback refusal, and `AnimationHostStats` over C ABI `v1.23` (`atlantis_rt_animation_get_stats`) + `Atlantis.Engine`/Studio Debug telemetry card. |
| **V1.1 B6** | `0315` · ADR `0349` | `#730` (`530ea3a1`) | `--cooked-dir` staging override in `AnimationProjectIndex`/`Atlantis.Animation.Cli`, sibling `*.anim.gltf` auto-append + `--source-guid` in `atlantis_project`/`atlantis_gltf_importer`, real CC0 skinned `RuinsHero` (+ external `Celebrate` + `RightHandSocket` `relic_torch`) & `RuinsGuardian` (`Walk` `0.8 s` vs `1.6 s` isolation), gameplay-layer footstep `eventId = 1001` → `fx.ruins.footstep_dust` via `VfxPackageLoader`, and cold-start `atlantis_project publish` + outside-repo isolated Windows Vulkan (`VVL = 0`, `gcGen0/1/2 = 0`) release acceptance. |

</details>
