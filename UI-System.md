# UI System & Studio Editor (`UI-M1` – `UI-M7.1`)

Atlantis ships a **declarative, deterministic, zero-allocation UI stack** designed for 3D games, cross-platform delivery (Windows & Android), human visual authoring, and safe AI co-editing (**Specs 0237–0252**, **ADRs 0278–0290**, merged across PRs `#647`, `#651`, `#653`, `#658`, `#661`, `#662`).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_m71_part_drag.webp" alt="Atlantis Studio UI Editor live mouse drag on race/timer component part" width="940"/>
</p>
<p align="center"><em><strong>Animated Live Capture (Spec 0250 + Spec 0252 M7.1):</strong> Dragging <code>race/timer</code> inside <code>RaceHUD@1.2.0</code> commits a single atomic instance override (<code>r1 → r2</code>, <code>overrides.timer.inset=[590,30]</code>) while leaving the shared <code>RaceHUD.ui_component.json</code> template untouched.</em></p>

| Metric | Verified Result |
|---|---|
| **Zero-Alloc Hot Path** | **`0 B/frame`** layout/binding/animation/virtual-scroll steady state; **`0 B`** across 1,000 forced batch rebuilds with real OFL `.afont` atlases in Release (`FontPageKey`) |
| **Dependencies & Boundary** | **0 NuGet** in `Atlantis.Ui.Core`, `Atlantis.Ui.Authoring`, `Atlantis.Engine` (pure-managed PNG decoder); **0 Authoring/CLI/MCP DLLs** in published games |
| **GPU & Validation** | RenderGraph `UiOverlayPass` (`ui_batch.slang`, 8 texture slots, per-batch hardware scissor) — **`VVL = 0`**, 200-reload 0 GPU texture leaks |
| **Production Hardening** | **22 / 22** audit defects closed (`UI-M7` 12 + `UI-M7.1` 10), `28/28` CTest, `1510/1510` Editor tests, `44/44` MCP UI tests |

---

## 1. Architecture & Single-Writer Flow

Every authoring client — the **Studio UI Editor**, **`Atlantis.Ui.Cli`**, and **`Atlantis.Mcp`** (`ui.*`) — writes through one single-writer `UiAuthoringSession` with optimistic concurrency (`baseRevision`), idempotent `requestId` hashing, fine-grained locks, and preview-only default authorization. Both the Avalonia Editor canvas and Vulkan runtime execute the exact same `Atlantis.Ui.Core` layout, text, and batch builder.

```mermaid
flowchart LR
    subgraph Clients["Authoring Clients"]
        Studio["Atlantis.Editor --ui<br/>(Studio UI Editor)"]
        Mcp["Atlantis.Mcp<br/>(9-Tool ui.* · Preview-Only Default)"]
        UiCli["Atlantis.Ui.Cli<br/>(SDK-Isolated Check / Package)"]
    end

    subgraph Managed["Pure Managed UI Kernel (0 NuGet)"]
        Auth["Atlantis.Ui.Authoring<br/>Single-Writer OCC · Locks · Scope<br/>ValidateProtectedNodes · AutoRepair<br/>Loopback atlantis.ui_authoring/1"]
        Core["Atlantis.Ui.Core<br/>Document / Component / Theme / Catalog<br/>UiBindableProperties · Layout / CJK<br/>UiAnimationPlayer · UiVirtualList<br/>UiBatchFrame (0 B/frame)"]
    end

    subgraph Runtime["Game Runtime & Vulkan GPU"]
        Engine["Atlantis.Engine (IUiView)<br/>UiPngDecoder · FontPageKey (0 B)<br/>C ABI v1.9 Span Blit"]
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
</table>

### Key Authoring Workflows (Specs 0241, 0249, 0250, 0252)

- **Component Part Editing (`B1`)**: Expanded part IDs (`race/timer`) resolve uniformly across canvas picking, drag-snap OCC, `[part]` hierarchy rows, Inspector (`Override: race.timer (template preserved)`), and override reset — leaving shared `.ui_component.json` templates untouched while refusing `Stack`-controlled parts cleanly.
- **Slot Insertion, Component Extraction & Project Controls (`B2`)**: Auto-discovers named slots (`Target Slot: stats`) when inserting `PROJECT COMPONENTS`, extracts any selected subtree into a reusable `.ui_component.json` (`+C`, auto-registered in `ui_catalog.json`), and exposes document Theme switching, `Asset` import, and state-controller preview switching.
- **Atomic Catalog Switching (`C3`) & Safe Co-Editing**: Cold-start `UiProjectDiscovery` auto-loads `ui_catalog.json`; malformed target catalogs fail atomically without polluting the active workspace or undo history; live loopback edits marshal safely through `Dispatcher.UIThread` with `lastGoodRevision` fallback and isolated Playtest draft preservation.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_ofl_atlas.webp" alt="SIL OFL 1.1 NotoSansSC deterministic baked font atlas" width="840"/>
</p>
<p align="center"><em>Deterministic <strong>SIL OFL 1.1 NotoSansSC</strong> <code>.afont/1</code> atlas baked offline by <code>atlantis_font_baker</code> (512×512 RGBA8, <code>MissingGlyph = 0</code>), decoded with zero NuGet and looked up at <code>0 B</code> via value-type <code>FontPageKey</code>.</em></p>

---

## 3. Live Vulkan 3D Samples & Zero-SDK Standalone Publish

Both standalone C# samples — **`RuinsAdventure` (`T02`)** and **`TimedRacing` (`T03`)** — run entirely on declarative `.ui.json`, versioned components (`RaceHUD@1.2.0`, `Counter@1.0.0`, `MenuButton@1.0.0`), semantic themes, state controllers (`saveState`), and zero-load `ui_catalog.json` data bindings (`IGameContext.Ui`).

<table>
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

## 4. AI MCP Co-Editing, Auto-Repair & Security Guards

`Atlantis.Mcp` exposes a closed, mode-gated **9-tool `ui.*` tier** (`--ui-session` attached to the live Studio Editor or `--ui-dir` standalone).

<table>
  <tr>
    <td align="center" width="52%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ai_mcp_repair.webp" alt="Live AI MCP co-editing, selective undo, lock rejection and auto-repair" width="480"/><br/>
      <em><strong>Animated MCP Co-Editing:</strong> Human move → AI insert → selective undo → lock refusal → bounded auto-repair (<code>Overflows: 1 → 0</code>)</em>
    </td>
    <td align="center" width="48%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_ai_repair_compare.webp" alt="800x600 narrow-screen overflow before and after auto-repair" width="440"/><br/>
      <em><strong>800×600 Overflow Repair (Before vs After):</strong> <code>UiAutoRepairEngine</code> applies <code>wrap=word</code> + height bump while preserving human edits</em>
    </td>
  </tr>
</table>

> [!IMPORTANT]
> **M7.1 Security Defaults (`Spec 0252`):** `UiSessionPolicy` and standalone `Atlantis.Mcp --ui-dir` default to **preview-only** (`AllowAiDraftWrites = false, AllowAiDiskSave = false`). Draft writes (`--ui-allow-writes`) and disk saves (`--ui-allow-save`) are separate explicit opt-ins. All write paths (`Commit`, `Undo`, `Redo`, `Preview`, `AutoRepair`) run shared `ValidateProtectedNodes` to block **disjoint scopes (`A1`)**, **indirect `Stack` layout shifts (`A2`)**, and **interactive hit-intercepting occluders over locked controls (`A3`)**, while permitting non-interactive decorations.

<details>
<summary><strong>Click to expand: 9-Tool <code>ui.*</code> MCP Surface &amp; Bindable Property Contract</strong></summary>

| Tool | Role |
|---|---|
| `ui.describe` / `ui.read` | Inspect document revision, widget/component/slot tree, catalog ports, locks, and validation diagnostics. |
| `ui.preview_transaction` | Zero-side-effect multi-viewport dry run returning semantic diffs, text overflow, and clipping probes. |
| `ui.commit` | Single-writer OCC atomic commit (`baseRevision`, `requestId` hash covers `Scope` + `SafeArea`, forced `actor=Ai`). |
| `ui.validate_and_repair` | Bounded deterministic layout auto-repair honoring locks, scopes, and preview-only defaults. |
| `ui.undo` / `ui.redo` | Forward-revision undo/redo supporting selective `targetRevision` rollback (AI cannot undo human revisions). |
| `ui.set_lock` | Manage `Position`, `Content`, `Style`, and `Subtree` locks (including expanded component parts like `race/pause`). |
| `ui.save` | Guarded atomic disk write (requires explicit `AllowAiDiskSave` authorization). |

**Unified Bindable Properties (`UiBindableProperties`):** Single contract shared by `UiDocumentValidator` and `UiBindingEvaluator` covering `visible`/`visibleWhen` (Bool), `opacity` (Numeric), `Text` (`text`/`value`/`seconds`), `Button` (`label`/`text`, `disabled` wired to `UiInstance.SetDisabled`), `ProgressBar` (`value`/`passed`/`total`), and `controller.<name>`. Unsupported bindings fail uniformly across commit, `check-project`, `build-package`, and `atlantis_project publish`.

</details>

---

## 5. Visual Animations & 1,000-Row Virtual Scroll

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_motion_vscroll.webp" alt="Vulkan live demo of EaseOutCubic vs ReducedMotion, SafeArea, and 1000-row virtual list" width="840"/>
</p>
<p align="center"><em><strong>Animated Vulkan Capture (<code>T08</code> + <code>T09</code>):</strong> Top-left compares <code>EaseOutCubic</code> vs. <code>ReducedMotion</code> + dynamic <code>SafeAreaInsets</code>; right panel scrolls 1,000 rows in <code>UiVirtualList</code> reusing 12 pooled nodes at <code>0 B/frame</code> (<code>VVL=0</code>).</em></p>

- **Visual-Channel Animations (`UiAnimationPlayer`)**: Animates `Opacity`, `Offset`, `Scale`, and `Color` at `OnUpdate` rate without triggering layout reflow or mutating authored JSON; `ReducedMotion = true` snaps cleanly to end state.
- **Virtualized Scroll Lists (`UiVirtualList`, M7.1 `C1`)**: `O(visible)` pool recycling with unified wheel/touch/keyboard scrolling, container `ScrollOffsetY` shrink sync, stale press/touch capture cancellation before row reuse, and logical index/business-key focus tracking (`Enter` never misfires on recycled rows).

---

## 6. Quick Commands, Milestones & Acceptance (`T01–T10`)

<details>
<summary><strong>Click to expand: Quick-Start CLI, Editor, Font Baker &amp; MCP Commands</strong></summary>

```powershell
# 1. Launch Studio UI Editor standalone (auto-discovers ui_catalog.json & .afont)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --ui .\examples\csharp\TimedRacing\assets\ui\race_hud.ui.json

# 2. Bake a deterministic CJK/ASCII .afont atlas
.\build\src\tools\font_baker\Release\atlantis_font_baker.exe --ttf font.ttf --charset charset.txt --size 28 --out assets/ui/fonts/main.afont.json

# 3. Validate & package UI assets offline (SDK-isolated tool)
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll check-project --ui-dir .\examples\csharp\TimedRacing\assets\ui
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll build-package --ui-dir .\examples\csharp\TimedRacing\assets\ui --out .\ui_pkg

# 4. Run Atlantis MCP in preview-only UI mode (opt in with --ui-allow-writes / --ui-allow-save)
dotnet .\build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll --ui-dir .\examples\csharp\TimedRacing\assets\ui

# 5. Run full UI CTest verification suite
ctest --test-dir build -C Debug --output-on-failure -R "^(csharp: rules|csharp: ui-|csharp: engine (ui-|live-ui-batches|ruins-adventure|timed-racing)|editor_app:|mcp: ui)"
```

</details>

<details>
<summary><strong>Click to expand: UI Milestones (<code>UI-M1</code>–<code>UI-M7.1</code>) &amp; <code>T01–T10</code> Matrix</strong></summary>

| Stage | Specs / ADRs | PR | Highlights |
|---|---|---|---|
| **UI-M1 & M2** | 0237–0238 · ADR 0278–0279 | `#647` | Managed `Core`/`Authoring`/`Cli`, OCC session, CJK `.afont` baker, `0 B/frame` batcher, Vulkan `UiRenderHost` (C ABI v1.9) |
| **UI-M3 & M4** | 0241–0242 · ADR 0282–0283 | `#651` | Avalonia UI Editor, `CombinedUndoRouter`, Playtest isolation, versioned components/slots/themes/controllers/bindings, `RuinsAdventure` & `TimedRacing` migration |
| **UI-M5 & M6** | 0244–0245 · ADR 0285–0286 | `#653` | `UiPreviewDiffEngine`, `UiAutoRepairEngine`, MCP 9-tool `ui.*`, visual animations, 1,000-row `UiVirtualList`, `atlantis_project` UI caching & Zero-SDK publish |
| **UI-M7** | 0249 · ADR 0290 | `#658` | 12 production defects closed: SIL OFL 1.1 `.afont`, zero-NuGet `UiPngDecoder`, decoupled notifications, expanded validation, drag OCC, descendant locks, textured canvas |
| **Studio Editor** | 0250 · Plan 0250 | `#661` | Dark-studio redesign aligned to `EditorVisuals`, doc tabs, `EN/中文` switch, rulers/zoom/handles, 3×3 anchor grid, `$token:` swatches, collapsible drawer |
| **UI-M7.1** | 0252 · Plan 0252 | `#662` | 10 hardening items (`A1–A3`, `B1–B2`, `C1–C5`): empty/dual scope, preview-only defaults, indirect shift + occlusion guards, `race/timer` part drag, slot/extract component, atomic catalog, `Button.disabled`+`opacity`, Release `0 B` `FontPageKey` |

All 10 blueprint acceptance criteria (**`T01–T10`**) plus **Scenarios A / B / C** are automated and verified passing in CTest + Release `0 B` + live Vulkan (`VVL = 0`) + Zero-SDK standalone launches.

</details>
