# RPG Inventory & Equipment Sample (`examples/csharp/RpgInventory`)

The official end-to-end verification project for the Atlantis UI System (**UI-M9** [`Spec 0267` / `ADR 0304`, PR `#679`] + **M10-R Hardening** [`Spec 0272` / `PR #685`, `Spec 0275` / `PR #688`]). It exercises every runtime, authoring, AI MCP, localization, performance, and standalone-packaging guarantee in one real game screen.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_rpg_inventory_vulkan.webp" alt="Live Vulkan RPG Inventory walkthrough: EN 1000-item grid, zh-CN MissingGlyph=0, ConfirmDialog modal, 3-slot equipped with tooltip" width="920"/>
</p>
<p align="center"><em><strong>Animated Live Vulkan Capture (1280×720 · <code>VVL = 0</code>):</strong> 1,000-item <code>ItemSlot@1.0.0</code> templated <code>InventoryGrid</code> → live <code>zh-CN</code> OFL NotoSansSC (<code>MissingGlyph = 0</code>) → <code>ConfirmDialog</code> replace modal with focus trap → all 3 equipment slots synced with hover <code>ItemTooltip</code>.</em></p>

| Metric | Verified Value |
|---|---|
| **Project & Screen** | [`examples/csharp/RpgInventory/`](https://github.com/slmao/Atlantis/tree/main/examples/csharp/RpgInventory) · `assets/ui/inventory_screen.ui.json` · `RpgDark@1.0.0` |
| **Shared Component** | `ItemSlot@1.0.0` (`sha256:113b08…c04c87`) — expanded for both the 3 equipment slots and virtualized `InventoryGrid` cells |
| **Virtualization & Pool** | `Full1000` (1,000 deterministic seeded items, `Seed = 20261221`) rendered with **`poolCap = 36`** (`O(visible)`) |
| **Managed Allocations** | **`0 B/frame`** steady state (600 Release frames), **`0 B/frame`** across 1,000-frame alternating scroll, **`0 B`** drag (300 f) & animations (120 f) |
| **Localization & Fonts** | Deterministic SIL OFL 1.1 `NotoSansSC` `.afont` (`en` + `zh-CN`), **`MissingGlyph = 0`** across source and `cooked/ui_package` |
| **GPU & Standalone Parity** | **`VVL = 0`**, **200** cross-frame GPU texture reloads (**0** leaks), 100% source vs. `cooked/ui_package` replay parity, **0** Authoring/CLI/MCP DLLs |

---

## 1. Live Vulkan & Responsive Breakpoint Captures

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_rpg_vulkan_en.webp" alt="RpgInventory live Vulkan 1280x720 EN 1000-item grid" width="460"/><br/>
      <em><strong>1280×720 Wide (EN):</strong> 4-column <code>ItemSlot@1.0.0</code> grid, golden <code>EQP</code> state, <code>LCK</code> disabled item, stack counts (<code>x5</code>/<code>x3</code>/<code>x7</code>)</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_rpg_vulkan_modal_zh.webp" alt="RpgInventory live Vulkan 1280x720 zh-CN ConfirmDialog modal" width="460"/><br/>
      <em><strong>1280×720 Modal (<code>zh-CN</code>):</strong> <code>ConfirmDialog</code> scrim, focus trap &amp; <code>modalPop</code> animation, zero missing CJK glyphs</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_rpg_vulkan_equipped_zh.webp" alt="RpgInventory live Vulkan 1280x720 zh-CN all 3 slots equipped and tooltip" width="460"/><br/>
      <em><strong>3-Slot Sync + <code>ItemTooltip</code>:</strong> Weapon, Armor, and Accessory synced between grid and <code>EquipmentPanel</code></em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_rpg_vulkan_narrow.webp" alt="RpgInventory live Vulkan 800x600 narrow responsive breakpoint" width="460"/><br/>
      <em><strong>800×600 Narrow Breakpoint (<code>P0-05</code>):</strong> Auto 2-column grid + stacked non-overlapping Equipment &amp; Detail panels</em>
    </td>
  </tr>
</table>

---

## 2. Studio UI Editor & M10-R Authoring Workflow

Opening `examples/csharp/RpgInventory/assets/ui/inventory_screen.ui.json` in `Atlantis.Editor --ui` renders the exact same OFL `.afont` atlas, `RpgDark@1.0.0` tokens, and `ItemSlot@1.0.0` component parameters as Vulkan (`Batches: 72 · 0 B/frame`).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_rpg_inventory.webp" alt="Studio UI Editor editing RpgInventory inventory_screen.ui.json" width="460"/><br/>
      <em><strong>Single-Select Authoring:</strong> <code>ItemSlot@1.0.0</code> 4 params, <code>overlay</code> slot, 3 instance overrides, inline Mock Data</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_studio_rpg_batch_review.webp" alt="Studio UI Editor M10-R Batch C multi-select batch inspector and Review drawer" width="460"/><br/>
      <em><strong>M10-R Batch C (<code>P1-07</code> + <code>P1-09</code>):</strong> <code>zh-CN</code> + 3-slot <code>Ctrl</code>/<code>Shift</code> Batch Inspector (1 Undo) + live <code>Review</code> queue</em>
    </td>
  </tr>
</table>

---

## 3. Architecture & Authoritative GameLogic Boundary

UI widgets **never** mutate inventory or equipment state directly. Every click, drop, or confirm emits a declarative action carrying a business `ItemKey` (`rpg_0000`–`rpg_0999`); `RpgInventoryState` validates eligibility and updates version-gated `UiDataContext` ports at `0 B/frame`.

```mermaid
flowchart LR
    Assets["assets/ui/ or cooked/ui_package<br/>inventory_screen.ui.json · RpgDark@1.0.0<br/>ItemSlot@1.0.0 · noto_sans_sc_ui.afont"]
    UI["UiInstance (Atlantis.Ui.Core)<br/>InventoryGrid (Pool=36) · EquipmentPanel<br/>ItemDetailPanel · ConfirmDialog · Tooltip"]
    Logic["RpgInventoryState (GameLogic)<br/>0/1/1,000 Seeded Datasets · ConfirmToken<br/>Equip / Replace / Consume Authority"]
    GPU["Vulkan UiOverlayPass (VVL=0)<br/>IGameContext.Ui · 0 B/frame Batches"]

    Assets --> UI
    UI -- "Actions (ItemKey / Confirm)" --> Logic
    Logic -- "Version-Gated Ports (0 B/f)" --> UI
    UI --> GPU
```

### Deterministic Datasets & Edge-Case Guards (`Seed = 20261221`)

Switch presets at runtime (`Empty` `0`, `Single` `1`, `Full1000` `1,000`) with zero UI JSON edits:

| Preset | Items | SHA-256 Prefix | Verified Behaviors |
|---|---:|---|---|
| **`Empty`** | `0` | `sha256:b228d7674c3a` | Empty bag feedback, cleared selection, disabled `Equip / Use` action button (`P0-06`). |
| **`Single`** | `1` | `sha256:e678403229a9` | Bilingual `Sunforged Greatsword / 炎阳大剑`; switching to empty categories clears selection & disables action (`P0-06`). |
| **`Full1000`** | `1,000` | `sha256:8e7e78e054f8` | `rpg_0000` starter weapon (`EQP`); `rpg_0001`/`0002` duplicate-name distinct IDs; `rpg_0003` quest-locked disabled (`LCK`); `rpg_0004` ultra-long bilingual `Ancient Dragonscale Greatblade / 永恒黎明远古龙鳞大剑 +9`; `rpg_0005` stackable potion (`x5`); `rpg_0006` Armor & `rpg_0007` Accessory. |

### Safety & Anti-Mis-Equip Guarantees (`M9-1`–`M9-5` + `M10-R`)

- **Three-Device Parity (`M9-4`, `P1-06`)**: `MouseKeyboard`, `Touch` (sticky scroll vs. drag arbitration), and `Gamepad` (cold-start default focus + 2D spatial/explicit `nav*` pick-and-drop) emit identical business actions with explicit `UiInputSource` provenance.
- **Anti-Mis-Equip & `ConfirmToken` (`P0-07`)**: Disabled items (`rpg_0003`), cancelled `ConfirmDialog` flows (restoring focus), mid-drag vanished/key-swapped items, and stale confirmation tokens after concurrent equipment mutations all produce **0** erroneous mutations.
- **Locked Regions & Scoped AI (`M9-2`, `M9-3`)**: `CurrencyBar` and `EquipmentPanel` are subtree-locked while AI edits are scoped to `ItemDetailPanel`; selective `ui.undo(targetRevision)` rolls back only the second AI pass while preserving prior AI + human tweaks (`0` protected mutations).

---

## 4. Quick Commands

```powershell
# 1. Open in Studio UI Editor (auto-discovers ui_catalog.json, RpgDark@1.0.0 & OFL .afont)
.\build\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --ui .\examples\csharp\RpgInventory\assets\ui\inventory_screen.ui.json

# 2. Validate assets, build standalone ui_package (MissingGlyph=0), and run M10 efficiency benchmark
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll check-project --ui-dir .\examples\csharp\RpgInventory\assets\ui
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll build-package --ui-dir .\examples\csharp\RpgInventory\assets\ui --out .\ui_pkg_rpg
dotnet .\build\csharp\Release\Atlantis.Ui.Cli\Atlantis.Ui.Cli.dll benchmark --repo . --out .\examples\csharp\RpgInventory\baselines\m10_efficiency_report.json

# 3. Run Release zero-alloc + 3-package parity + live Vulkan VVL=0 verification
dotnet .\build\csharp\Release\Atlantis.Engine.Tests\Atlantis.Engine.Tests.dll ui-m7-runtime
dotnet .\build\csharp\Release\Atlantis.Engine.Tests\Atlantis.Engine.Tests.dll ui-three-packages
```

**Related:** [UI System & Studio Editor](UI-System) · [MCP Server](MCP-Server) · [Testing, Profiling & Performance](Testing-Profiling-and-Performance) · [`m9_inventory_baseline.json`](https://github.com/slmao/Atlantis/blob/main/examples/csharp/RpgInventory/baselines/m9_inventory_baseline.json)
