# UI System & Studio Editor (`UI-M1` – `UI-M10R`)

Atlantis ships a **declarative, deterministic, zero-allocation UI stack** designed for 3D games, cross-platform delivery (Windows & Android), high-throughput human authoring, and safe AI co-editing (**Specs 0237–0275**, **ADRs 0278–0312**, merged across PRs `#647`, `#651`, `#653`, `#658`, `#661`, `#662`, `#666`–`#669`, `#671`, `#673`, `#676`, `#679`, `#680`, `#683`, `#685`, `#688`).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_m71_part_drag.webp" alt="Atlantis Studio UI Editor live mouse drag on race/timer component part" width="940"/>
</p>
<p align="center"><em><strong>Animated Live Capture (Spec 0250 + Spec 0252 M7.1):</strong> Dragging <code>race/timer</code> inside <code>RaceHUD@1.2.0</code> commits a single atomic instance override (<code>r1 → r2</code>, <code>overrides.timer.inset=[590,30]</code>) while leaving the shared <code>RaceHUD.ui_component.json</code> template untouched.</em></p>

| Dimension | Verified Result |
|---|---|
| **Widgets & Core Runtime** | **17 core widgets** (base primitives, `Grid`/`List`/`Toggle`/`Slider`/`Dropdown`/`InputField` w/ Chinese IME, `Window`/`Popup`/`Modal`/`Tooltip`), 16-preset responsive layout + `autoColumns`, 5-tier overlays, multi-keyframe timelines, drag-and-drop / multi-select / touch arbitration / gamepad navigation |
| **Zero-Alloc Hot Path** | **`0 B/frame`** steady state (600 frames) **and** **`0 B/frame`** across 1,000-frame alternating virtual scroll, drag (300 f) & animations (120 f) on 1,000-item `RpgInventory` (`ItemSlot@1.0.0`, `poolCap = 36`) |
| **Dependencies & Boundary** | **0 NuGet** in `Atlantis.Ui.Core`, `Atlantis.Ui.Authoring`, `Atlantis.Engine` (pure-managed PNG decoder); **`MissingGlyph = 0`** & **0 Authoring/CLI/MCP DLLs** across all **3 official packages** (`RuinsAdventure`, `TimedRacing`, `RpgInventory`) |
| **GPU & Validation** | RenderGraph `UiOverlayPass` (`ui_batch.slang`, 8 texture slots, per-batch hardware scissor) — **9 cross-frame Vulkan PNGs (`VVL = 0`)**, 200 cross-frame GPU texture reloads (**0** leaks) |
| **M10 / M10-R Efficiency & Safety** | **`-50%`** batch tx/undo (`Ctrl`/`Shift` multi-select + `1 Undo`/doc), **`-69.1%`** `ui.describe` payload (incl. `instance/part`), closed **9-tool `ui.*` MCP tier** (fail-closed + `stageForReview`), **`1,673`** Editor & **`143`** MCP tests (`0 / 6` violations) |

---

## 1. Architecture & Single-Writer Flow

Every authoring client — the **Studio UI Editor**, **`Atlantis.Ui.Cli`**, and **`Atlantis.Mcp`** (`ui.*`) — writes through one single-writer `UiAuthoringSession` with optimistic concurrency (`expectedRevision`), idempotent `requestId` hashing, fine-grained locks, per-document review handoff, and preview-only default authorization. Both the Avalonia Editor canvas and Vulkan runtime execute the exact same `Atlantis.Ui.Core` layout, text, animation, and batch builder.

```mermaid
flowchart LR
    subgraph Clients["Authoring Clients"]
        Studio["Atlantis.Editor --ui<br/>(Studio UI Editor · Batch · Timeline · Review)"]
        Mcp["Atlantis.Mcp<br/>(Closed 9-Tool ui.* · Task-Scoped Context)"]
        UiCli["Atlantis.Ui.Cli<br/>(Check / Package / Benchmark)"]
    end

    subgraph Managed["Pure Managed UI Kernel (0 NuGet)"]
        Auth["Atlantis.Ui.Authoring<br/>Single-Writer OCC · Locks · Scope · BatchOps<br/>ValidateProtectedNodes · AutoRepair · ReviewQueue<br/>Loopback atlantis.ui_authoring/1"]
        Core["Atlantis.Ui.Core<br/>17 Widgets · Responsive Layout · CJK .afont<br/>Components ($param) · Overlays · Timelines<br/>DnD / Touch / Gamepad · 0 B UiBatchFrame"]
    end

    subgraph Runtime["Game Runtime & Vulkan GPU"]
        Engine["Atlantis.Engine (IUiView)<br/>UiPngDecoder · FontPageKey (0 B)<br/>C ABI Span Blit"]
        Vulkan["Vulkan UiRenderHost<br/>ui_batch.slang (8 Slots + Scissor)<br/>RenderGraph UiOverlayPass (VVL=0)"]
    end

    Studio --> Auth
    Mcp --> Auth
    UiCli --> Auth
    Auth --> Core
    Core --> Engine
    Engine --> Vulkan
```

---

## 2. Studio Desktop UI Editor (`Atlantis.Editor --ui`)

Launch standalone without a 3D runtime (`Atlantis.Editor --ui [file.ui.json]`) or open directly from the main Windows Scene Editor (`Window → UI Editor`). Built on the same slate-obsidian visual language as the 3D Editor (`UiEditorTheme`), keeping `Atlantis.Editor.Model` 100% Avalonia-free.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_zh.webp" alt="Studio UI Editor live zh-CN locale switching" width="460"/><br/>
      <em><strong>Live <code>EN ↔ zh-CN</code> Switch:</strong> Instant OFL CJK rendering (<code>暂停</code> / <code>剩余 2</code>) matching Vulkan pixel-for-pixel</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_ruins.webp" alt="Studio UI Editor grouped Inspector with 3x3 anchor grid and token swatches" width="460"/><br/>
      <em><strong>Grouped Card Inspector:</strong> 4-lock toggles, 3×3 anchor grid, RGB <code>X/Y/W/H</code> fields, <code>$token:</code> &amp; <code>Vec4</code> swatches</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_rpg_inventory.webp" alt="Studio UI Editor editing RPG Inventory inventory_screen.ui.json" width="460"/><br/>
      <em><strong>RPG Inventory Authoring:</strong> <code>ItemSlot@1.0.0</code> params, <code>overlay</code> slot, instance overrides &amp; <code>Batches: 72 · 0 B/f</code></em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_rpg_batch_review.webp" alt="Studio UI Editor M10-R Batch C multi-select Batch Inspector and live Review drawer" width="460"/><br/>
      <em><strong>M10-R Batch C (<code>P1-07</code> + <code>P1-09</code>):</strong> <code>Ctrl</code>/<code>Shift</code> 3-slot Batch Inspector (1 Undo) + live <code>Review</code> queue</em>
    </td>
  </tr>
</table>

### Key Authoring Workflows (`M3` – `M10R`)

- **Multi-Tab Draft Isolation & Live Auth (`M7.2`)**: Per-tab dirty drafts, Undo/Redo stacks, and `lastGoodRevision` fallbacks never bleed across open documents; live in-editor AI authorization/revocation toggles update loopback policy immediately; transactional `.afont` import rolls back cleanly on partial failure.
- **Component Part Editing, Parameters & Safe Upgrades (`M7.1`, `M8.3`)**: Expanded part IDs (`race/timer`) resolve uniformly across canvas picking, drag-snap OCC, `[part]` hierarchy rows, and override reset without mutating shared templates; Inspector exposes `$param:` inputs, named slot insertion, subtree extraction (`+C`), state-controller gears, and diff-based atomic component upgrades.
- **Size-Source Provenance & Timeline Drawer (`M8.2`, `M8.5`)**: Allocation-free size-source badges (`Explicit`, `Stretch`, `AutoContent`, `MinClamped`, `MaxClamped`) on canvas and Inspector, plus a built-in **`Timeline`** drawer scrubbing multi-keyframe visual tracks with 1:1 runtime parity.
- **Window Multi-Select Batch Authoring & Diagnostic Jump (`M10.1`, `M10-R P1-07`)**: Hierarchy & canvas `Ctrl` (toggle) and `Shift` (contiguous range) multi-select with secondary canvas outlines drives **`Multi-Selection Batch` Inspector** (`Align`/`Distribute`, common properties with `— mixed —` indicators, batch bindings, and selected-instance component replace in **`1 Undo`** per document), plus **`F8` / clickable `JumpToDiagnostic`** across tabs.
- **Live Per-Document Review Queue (`M10.3`, `M10-R P1-09`)**: Bottom **`Review`** tab receives live staged proposals from `ui.preview_diff(stageForReview: true)` with semantic diffs, 4-viewport layout deltas, independent `Accept` / `Reject` / `Undo` / `Redo` / `Rebase` (even in Preview-Only mode while still enforcing locks/scope/stale-revision), and an explicit `Allow Shared Template Writes` gate.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_ofl_atlas.webp" alt="SIL OFL 1.1 NotoSansSC deterministic baked font atlas" width="840"/>
</p>
<p align="center"><em>Deterministic <strong>SIL OFL 1.1 NotoSansSC</strong> <code>.afont/1</code> atlas baked offline by <code>atlantis_font_baker</code> (512×512 RGBA8, <code>MissingGlyph = 0</code>), decoded with zero NuGet and looked up at <code>0 B</code> via value-type <code>FontPageKey</code>.</em></p>

---

## 3. Core Runtime Capabilities (`UI-M8.1` – `UI-M8.6`)

All runtime widgets, layout rules, overlays, animations, and multi-device inputs execute inside pure-managed, zero-NuGet **`Atlantis.Ui.Core`** with zero C++/shader/C ABI changes:

| Stage | Capability | Verified Highlights |
|---|---|---|
| **M8.1** | **Inventory & Settings Widgets** | Adds `Grid`, `List`, `Toggle`, `Slider`, `Dropdown`, and `InputField` (mouse/keyboard + Chinese IME), typed `UiCollectionItem` ports, and `O(visible)` virtualized 1,000-item selection. |
| **M8.2** | **Multi-Size Responsive Layout** | 16-preset anchors, per-axis `widthMode`/`heightMode`, strict `minSize`/`maxSize`, `canvas.fit: "responsive"`, `autoColumns` (static & virtual `Grid`), size-source provenance, and `LayoutConflict` cycle diagnostics. |
| **M8.3** | **Components, Gears & Upgrades** | Canonical `$param:` substitution, component-scoped `controller.<name>` gears (`empty`/`selected`/`disabled`/`equipped`), and diff-based atomic `UiComponentUpgrader` (breaking conflicts keep old version). |
| **M8.4** | **Overlays, Occlusion & Focus** | Adds `Window`, `Popup`, `Modal`, and `Tooltip` (**17 core widgets total**), 5-tier z-layer paint/hit stack (`0 B/frame`), modal scrim blocking, click-through `Tooltip`, and nested focus trapping & restoration. |
| **M8.5** | **Timelines & Interrupts** | Multi-keyframe visual tracks (8 easings), declarative `transitions`, `0 B/frame` Editor scrub/runtime parity, and 4 interrupt policies with single-shot non-duplicating callbacks. |
| **M8.6** | **DnD, Multi-Select, Touch & Gamepad** | Declarative drag-and-drop with business-key capture & anti-misdrop guards, `single`/`multiple`/`none` multi-select, sticky touch-scroll/tap/drag arbitration, 2D spatial + `nav*` gamepad navigation & pick-drop, and tracked `MouseKeyboard`/`Touch`/`Gamepad` switching. |

---

## 4. Official Samples: `RpgInventory` (`M9` / `M10-R`), `RuinsAdventure` & `TimedRacing`

Atlantis ships three standalone C# samples exercising the full declarative UI stack end-to-end on **`IGameContext.Ui`** (`0 B/frame`, `MissingGlyph = 0`, `VVL = 0`):

- **[`RpgInventory` Sample Guide →](RPG-Inventory-Sample)** (`examples/csharp/RpgInventory/` — `Spec 0267` / `0272` / `0275`): Complete 1,000-item RPG Inventory & Equipment screen (`CurrencyBar`, `CategoryTabs`, `InventoryGrid` expanding real `ItemSlot@1.0.0`, `EquipmentPanel`, `ItemDetailPanel`, `ItemTooltip`, `DragPreview`, `ConfirmDialog`, `RpgDark@1.0.0`), seeded `0 / 1 / 1,000` datasets, `ConfirmToken` anti-mis-equip rules, `800×600` non-overlapping narrow breakpoint, **`0 B/frame`** steady state & 1,000-frame alternating scroll, and 100% source vs. `cooked/ui_package` replay parity.
- **`RuinsAdventure` (`T02`) & `TimedRacing` (`T03`)**: Production 3D C# games with versioned `RaceHUD@1.2.0` / `Counter@1.0.0` / `MenuButton@1.0.0`, live EN ↔ zh-CN switching (`MissingGlyph = 0`), semantic themes, and Zero-SDK standalone Windows/Android publishing verified across all 3 official packages (`ui-three-packages` + 9 cross-frame Vulkan PNGs in `live-ui-batches`).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_rpg_inventory_vulkan.webp" alt="RpgInventory live Vulkan walkthrough EN, zh-CN, ConfirmDialog modal, 3-slot equipped" width="460"/><br/>
      <em><strong>RpgInventory (Animated Vulkan · <code>VVL=0</code>):</strong> 1,000-item <code>ItemSlot@1.0.0</code> grid, <code>zh-CN</code> <code>Missing=0</code>, modal &amp; 3-slot sync (<a href="RPG-Inventory-Sample">Sample Page</a>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_rpg_vulkan_narrow.webp" alt="RpgInventory live Vulkan 800x600 narrow responsive breakpoint" width="460"/><br/>
      <em><strong>RpgInventory 800×600 Narrow (<code>P0-05</code>):</strong> Auto 2-column grid + stacked non-overlapping Equipment &amp; Detail panels (<a href="RPG-Inventory-Sample">Sample Page</a>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ruins_vulkan.webp" alt="RuinsAdventure live Vulkan gameplay with EN/zh-CN UI" width="460"/><br/>
      <em><strong>RuinsAdventure (Animated Vulkan):</strong> Live EN ↔ zh-CN title swap, <code>saveState</code> focus transfer, crystal HUD (<code>VVL=0</code>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_racing_vulkan.webp" alt="TimedRacing live Vulkan gameplay with RaceHUD and Counter slot" width="460"/><br/>
      <em><strong>TimedRacing (Animated Vulkan):</strong> <code>RaceHUD@1.2.0</code> + <code>Counter@1.0.0</code> slot live countdown (<code>0 B/frame</code>, <code>VVL=0</code>)</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_zerosdk_ruins.webp" alt="RuinsAdventure Zero-SDK standalone Windows build" width="460"/><br/>
      <em><strong>Zero-SDK Publish (<code>RuinsAdventure.exe</code>):</strong> <code>ExitCode=0</code>, <code>VVL=0</code>, 0 Authoring/CLI/MCP DLLs</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_zerosdk_racing.webp" alt="TimedRacing Zero-SDK standalone Windows build" width="460"/><br/>
      <em><strong>Zero-SDK Publish (<code>TimedRacing.exe</code>):</strong> Exact OFL <code>.afont</code> visual parity with Studio Editor</em>
    </td>
  </tr>
</table>

---

## 5. AI MCP Co-Editing, Task-Scoped Context & Security Guards

`Atlantis.Mcp` keeps a **closed, mode-gated 9-tool `ui.*` tier** (`--ui-session` attached to the live Studio Editor or `--ui-dir` standalone) — zero tool-count bloat from M5 through M10.

<table>
  <tr>
    <td align="center" width="52%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ai_mcp_repair.webp" alt="Live AI MCP co-editing, selective undo, lock rejection and auto-repair" width="480"/><br/>
      <em><strong>Animated MCP Co-Editing:</strong> Human move → AI insert → selective undo → lock refusal → bounded auto-repair (<code>Overflows: 1 → 0</code>)</em>
    </td>
    <td align="center" width="48%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_ai_repair_compare.webp" alt="800x600 narrow-screen overflow before and after auto-repair" width="440"/><br/>
      <em><strong>800×600 Overflow Repair (Before vs After):</strong> <code>UiAutoRepairEngine</code> repairs text wrap, height &amp; narrow-screen clip within unlocked scope</em>
    </td>
  </tr>
</table>

> [!IMPORTANT]
> **Defense-in-Depth Defaults (`Specs 0252, 0254, 0268, 0269, 0275`):** `UiSessionPolicy` and standalone `Atlantis.Mcp --ui-dir` default to **preview-only** (`AllowAiDraftWrites = false, AllowAiDiskSave = false, AllowSharedTemplateWrites = false`) with fail-closed `aiWriteAuthorized` / `allowedByCeiling` enforcement. Draft writes, disk saves, and shared component template edits are independent opt-ins. Every write path runs `ValidateProtectedNodes` blocking **disjoint scopes**, **indirect `Stack` layout shifts**, and **exact 2D partition interactive occlusion** over locked controls. Failed repairs return structured `UiRepairFailureHandoff` with **0 writes** and **0 duplicate commits** on retried `requestId`.

<details>
<summary><strong>Click to expand: Closed 9-Tool <code>ui.*</code> MCP Surface &amp; Bindable Property Contract</strong></summary>

| Tool | Role |
|---|---|
| `ui.describe` | List open documents, widget/component/theme schemas, and data/action ports; optional filters (`document`, `focusNodes`, `taskGoal`, `includeLayout`, `viewports`) emit compact `taskContext` (**`-69.1%`** payload) and resolve expanded component parts (`instance/part`) with non-elevated part auth (`P1-08`, unknown explicit `focusNodes` → `NodeNotFound`). |
| `ui.read` | Read canonical document JSON, current revision, and active locks. |
| `ui.query_layout` | Evaluate multi-viewport layout rects, size-source provenance, text overflow, clipping, and focus counts without writing. |
| `ui.preview_diff` | Zero-side-effect dry run returning semantic diffs, diagnostics, and multi-viewport layout probes; opt-in `stageForReview: true` stages a review proposal directly into the live Editor `Review` drawer (`P1-09`). |
| `ui.commit` | Single-writer OCC atomic commit (`expectedRevision`, canonical `requestId` hash covering `Scope` + `SafeArea`, forced `actor=Ai`). |
| `ui.undo` / `ui.redo` | Forward-revision undo/redo supporting selective `targetRevision` rollback (AI cannot undo human revisions). |
| `ui.save` | Guarded atomic disk write (never implicit on commit; requires explicit `AllowAiDiskSave`). |
| `ui.validate_and_repair` | Bounded dry-run → overflow/narrow-screen/clip auto-repair → verify loop strictly within unlocked scope (`autoCommit=false` default; returns `UiRepairFailureHandoff` on lock/scope/budget stop). |

**Unified Bindable Properties (`UiBindableProperties`):** Single contract shared by `UiDocumentValidator` and `UiBindingEvaluator` covering `visible`/`visibleWhen`, `opacity`, `Text`, `Button` (`label`/`text`/`disabled`), `ProgressBar`, M8.1 collection/input ports (`items`/`selectedKeys`/`checked`/`value`/`selectedIndex`/`text`), and `controller.<name>`.

</details>

---

## 6. Motion, 1,000-Row Virtual Scroll & M10 Efficiency Benchmark

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_motion_vscroll.webp" alt="Vulkan live demo of EaseOutCubic vs ReducedMotion, SafeArea, and 1000-row virtual list" width="840"/>
</p>
<p align="center"><em><strong>Animated Vulkan Capture (<code>T08</code> + <code>T09</code>):</strong> Top-left compares <code>EaseOutCubic</code> vs. <code>ReducedMotion</code> + dynamic <code>SafeAreaInsets</code>; right panel scrolls 1,000 rows in <code>UiVirtualList</code> reusing pooled nodes at <code>0 B/frame</code> (<code>VVL=0</code>).</em></p>

### M10 / M10-R Paired Efficiency & Cost Benchmark (`atlantis.ui_m10_benchmark/1`)

`Atlantis.Ui.Cli benchmark` runs fixed versioned tasks across **4 categories** (`menu_authoring`, `hud_coediting`, `scoped_generation`, `rpg_inventory`), strictly verifies [`m9_inventory_baseline.json`](https://github.com/slmao/Atlantis/blob/main/examples/csharp/RpgInventory/baselines/m9_inventory_baseline.json) existence, schema, and `ItemSlot@1.0.0` digest (`comparable: false` + `null` percentages if mismatched, `P1-10`), measures real isolated sequential vs. atomic batch replays and wire bytes, separates Manual vs. AI medians (`costStatus: "uncomputable"` when unpriced), and writes [`examples/csharp/RpgInventory/baselines/m10_efficiency_report.json`](https://github.com/slmao/Atlantis/blob/main/examples/csharp/RpgInventory/baselines/m10_efficiency_report.json):

| Benchmark Metric | M9 Baseline | M10 Verified | Delta |
|---|---|---|---|
| **Batch Multi-Node Edit (`ItemSlot` / Menu)** | 2 sequential tx / 2 undos | **1 atomic batch tx / 1 undo** | **`-50%` undos & tx** |
| **AI Context Payload (`ui.describe`)** | `20,149 B` (unfiltered) | **`6,226 B` (`taskContext`)** | **`-69.1%` bytes/tokens** |
| **Multi-Doc Review Handoff** | Per-tx only | **Per-doc Accept/Reject/Undo + `AllowSharedTemplateWrites`** | Independent preconditions |
| **Asset-Protection Invariants (6 Checks)** | `0 / 6` | **`0 / 6` violations** (`unauthorizedWrites`, `silentDraftLoss`, `lockedRegionMutations`, `erroneousActions`, `postUndoInconsistencies`, `duplicateCommits`) | Strictly `0` |

---

## 7. Quick Commands & Milestone Matrix (`UI-M1` – `UI-M10R`)

<details>
<summary><strong>Click to expand: Quick-Start Editor, Font Baker, CLI, Benchmark &amp; MCP Commands</strong></summary>

```powershell
# 1. Launch Studio UI Editor standalone on RpgInventory or TimedRacing (auto-discovers ui_catalog.json & .afont)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --ui .\examples\csharp\RpgInventory\assets\ui\inventory_screen.ui.json

# 2. Bake a deterministic CJK/ASCII .afont atlas
.\build\src\tools\font_baker\Release\atlantis_font_baker.exe --ttf font.ttf --charset charset.txt --size 28 --out assets/ui/fonts/main.afont.json

# 3. Validate, package, and run the M10 4-category efficiency & cost benchmark (SDK-isolated CLI)
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll check-project --ui-dir .\examples\csharp\RpgInventory\assets\ui
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll build-package --ui-dir .\examples\csharp\RpgInventory\assets\ui --out .\ui_pkg
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll benchmark --repo . --out .\examples\csharp\RpgInventory\baselines\m10_efficiency_report.json

# 4. Run Atlantis MCP in preview-only UI mode (opt in with --ui-allow-writes / --ui-allow-save)
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --ui-dir .\examples\csharp\RpgInventory\assets\ui

# 5. Run full UI CTest verification suite
ctest --test-dir build -C Debug --output-on-failure -R "^(csharp: rules|csharp: ui-|csharp: engine (ui-|live-ui-batches|ruins-adventure|timed-racing)|editor_app:|mcp: ui)"
```

</details>

<details>
<summary><strong>Click to expand: Complete UI Milestones (<code>UI-M1</code>–<code>UI-M10R</code>) &amp; Acceptance Matrix</strong></summary>

| Stage | Specs / ADRs | PR | Highlights |
|---|---|---|---|
| **UI-M1 & M2** | 0237–0238 · ADR 0278–0279 | `#647` | Managed `Core`/`Authoring`/`Cli`, OCC session, CJK `.afont` baker, `0 B/frame` batcher, Vulkan `UiRenderHost` (C ABI v1.9) |
| **UI-M3 & M4** | 0241–0242 · ADR 0282–0283 | `#651` | Avalonia UI Editor, `CombinedUndoRouter`, Playtest isolation, versioned components/slots/themes/controllers/bindings, `RuinsAdventure` & `TimedRacing` |
| **UI-M5 & M6** | 0244–0245 · ADR 0285–0286 | `#653` | `UiPreviewDiffEngine`, `UiAutoRepairEngine`, closed 9-tool `ui.*` MCP tier, animations, 1,000-row `UiVirtualList`, `atlantis_project` UI caching & Zero-SDK publish |
| **UI-M7** | 0249 · ADR 0290 | `#658` | 12 production defects closed: SIL OFL 1.1 `.afont`, zero-NuGet `UiPngDecoder`, decoupled notifications, expanded validation, drag OCC, descendant locks, textured canvas |
| **Studio Editor** | 0250 · Plan 0250 | `#661` | Dark-studio visual redesign aligned to `EditorVisuals`, doc tabs, `EN/中文` switch, rulers/zoom/handles, 3×3 anchor grid, `$token:` swatches, collapsible drawer |
| **UI-M7.1** | 0252 · Plan 0252 | `#662` | 10 hardening items (`A1–A3`, `B1–B2`, `C1–C5`): preview-only defaults, indirect shift + occlusion guards, `race/timer` part drag, slot/extract `+C`, atomic catalog, Release `0 B` `FontPageKey` |
| **UI-M7.2** | 0254 · Plan 0254 | `#666` | Per-tab multi-doc draft/history isolation, live in-editor AI auth/revocation, ambiguous binding picker, transactional `.afont` import, exact 2D partition occlusion, 200-reload GPU `X-2` |
| **UI-M8.1** | 0255 · ADR 0293 | `#667` | 6 new widgets (`Grid`, `List`, `Toggle`, `Slider`, `Dropdown`, `InputField` w/ Chinese IME), typed `UiCollectionItem` ports, `O(visible)` virtualized selection |
| **UI-M8.2** | 0258 · ADR 0295 | `#668` | 16-preset anchors, per-axis `widthMode`/`heightMode`, `minSize`/`maxSize`, `canvas.fit: "responsive"`, `autoColumns`, size-source provenance, `LayoutConflict` |
| **UI-M8.3** | 0259 · ADR 0296 | `#669` | `$param:` component substitution, state-controller gears (`empty`/`selected`/`disabled`/`equipped`), diff-based atomic `UiComponentUpgrader` |
| **UI-M8.4** | 0260 · ADR 0297 | `#671` | 4 overlay widgets (`Window`, `Popup`, `Modal`, `Tooltip`, **17 total**), 5-tier z-layer stack (`0 B/frame`), modal scrim blocking, click-through `Tooltip`, focus trapping & restoration |
| **UI-M8.5** | 0262 · ADR 0299 | `#673` | Multi-keyframe timelines (8 easings), declarative `transitions`, `0 B/frame` Editor `Timeline` scrub parity, 4 interrupt policies with single-shot callbacks |
| **UI-M8.6** | 0264 · ADR 0301 | `#676` | Business-key drag-and-drop with anti-misdrop guards, `single`/`multiple`/`none` multi-select, sticky touch-scroll/tap/drag arbitration, 2D spatial + `nav*` gamepad nav & 3-device switching |
| **UI-M9** | 0267 · ADR 0304 | `#679` | Official standalone `examples/csharp/RpgInventory/` sample (`ItemSlot@1.0.0`, `RpgDark`, 0/1/1,000 seeded datasets, GameLogic authority, `M9-1`–`M9-5`, `0 B/frame`, `VVL=0`, `m9_inventory_baseline.json`) |
| **UI-M10** | 0268 · ADR 0305 | `#680` | Multi-select batch authoring (`-50%` undos, `1 Undo`/doc), `F8` diagnostic jump, task-scoped `ui.describe` (`-69.1%` payload), `UiRepairFailureHandoff`, per-doc `Review` queue + `AllowSharedTemplateWrites`, 4-category benchmark (`0/6` violations) |
| **M10-R Batch A** | 0269 · ADR 0306 | `#683` | `P0-01`–`P0-04`, `P1-01`–`P1-02`: fail-closed `aiWriteAuthorized`/`allowedByCeiling`, Preview-Only defense-in-depth, atomic `ui.save`/`ui.lock` gates, canonical `UiEditScope` & idempotency hardening |
| **M10-R Batch B** | 0272 · ADR 0309 | `#685` | `P0-05`–`P0-07`, `P1-03`–`P1-06`: `800×600` non-overlapping narrow layout, empty-category clear/disable, `ConfirmToken` guard, real `ItemSlot@1.0.0` `InventoryGrid`, `MissingGlyph=0` across all 3 samples, `0 B/frame` alternating 1,000-frame scroll, cold-start focus & `UiInputSource` tagging |
| **M10-R Batch C** | 0275 · ADR 0312 | `#688` | `P1-07`–`P1-11`: Studio `Ctrl`/`Shift` window multi-select & `Multi-Selection Batch` Inspector, `ui.describe` `instance/part` resolution, `ui.preview_diff(stageForReview)` → live `Review` drawer (9 tools preserved), benchmark baseline/replay integrity, 9 cross-frame Vulkan PNGs (`VVL=0`) + 3-package parity |

All blueprint acceptance suites (**`T01–T10`**, **Scenarios A/B/C**, **`X-1–X-4`**, **`M9-1–M9-5`**, **`M10.1–M10.4`**, and **M10-R 18/18 Batch A–C**) are automated and verified passing (`1,673` Editor tests, `143` MCP UI tests, `Atlantis.Ui.Tests` 9/9 suites, Release `0 B/frame` idle & dynamic scroll, 9 cross-frame live Vulkan PNGs `VVL = 0`, Avalonia `--ui-smoke`, and 3-package Zero-SDK verification).

</details>
