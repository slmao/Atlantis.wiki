# Windows Editor

**Atlantis Editor App** (`src/editor_app/`, executable `Atlantis.Editor.exe`) is Atlantis's out-of-process **.NET 10 Avalonia** desktop editor on Windows. It embeds the Vulkan viewport as a Win32 child window (`--parent-window <HWND>`) and communicates exclusively through the **Atlantis C# SDK** over `atlantis.remote/1` — zero native engine linkage and zero editor-only backdoors. It also hosts the built-in **[Studio UI Editor](UI-System)** (`--ui` standalone or `Window → UI Editor`) and **[Studio Animation Editor](Animation-System)** (`--anim` standalone or `Window → Animation Editor`).

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/editor_workspace.png" alt="Atlantis Windows Editor main workspace with custom title bar and Bistro scene" width="940"/>
</p>
<p align="center"><em>Windows Scene Editor (Specs 0184 &amp; 0201) running Amazon Bistro on Vulkan Deferred.</em></p>

---

## 1. Workspace Layout & Visual Design

Built on a slate-obsidian theme (`#0F1014` → `#17181D` → `#1D1F26`, Atlantis blue accent, optical vector icons, Segoe UI Variable + Cascadia Mono):

- **Title Bar & Toolbar**: Integrated `File / Edit / Scene / View / Window` menu, centered dirty-scene pill, Save / Undo / Redo, `Play / Pause / Step`, Scene Statistics, Layout Reset, and explicit `Apply` with live sync/failure badges.
- **Left Dock (`Hierarchy`)**: Node tree with count pill, hover-only `Eye` (visibility) & `Focus` icons, search/filter chips, duplicate-name jump, selection history, named selection sets, `Shift` range selection, double-click focus, and right-click context menu.
- **Center Viewport**: Live Vulkan child window with `Move / Rotate / Scale`, `World / Local`, `Snap` (`▾` presets), `Box Select / Focus / Isolate`, **Capture RenderDoc Frame**, `XY / XZ / YZ` Move planar handles, and edit-mode camera navigation.
- **Right Dock (`Inspector`, `Assets`, `Saved Scenes`)**: Unified Node Identity Card, collapsible component cards, RGB axis drag-scrubbing, inline RGB color picker, **Rendering & Post Processing** panel, **Gameplay Schema Inspector** (`--project`), Asset Explorer with thumbnails, and `Saved Scenes` build/switch workbench.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0184-editor-visual-redesign/standard-96-open.png" alt="Standard layout with open menu" width="460"/><br/>
      <em>Standard desktop layout with custom title bar &amp; menu</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0184-editor-visual-redesign/compact-96-closed.png" alt="Compact layout" width="460"/><br/>
      <em>Compact responsive layout with overflow menu</em>
    </td>
  </tr>
</table>

---

## 2. Building & Launching

```powershell
cmake -S . -B build-editor -DATLANTIS_BUILD_EDITOR_APP=ON
cmake --build build-editor --config Release

# Scene Editor on Bistro (Vulkan Deferred + full authoring flags)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --runtime .\build-editor\src\runtime\Release\atlantis_runtime.exe `
  --scene bistro --render-path deferred --project-assets --allow-scene-save-as --allow-prefab-registration

# Standalone C# Game Project Mode (zero-CMake, Gameplay Component Inspector + Issues + Playtest)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --project .\examples\csharp\RuinsAdventure

# Standalone Studio UI Editor (no 3D runtime required)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --ui .\examples\csharp\TimedRacing\assets\ui\race_hud.ui.json

# Standalone Studio Animation Editor (real project = zero demo fallback; --anim-demo = built-in showcase)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim .\examples\csharp\RuinsAdventure --anim-tab controller
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe --anim --anim-demo --anim-tab controller
```

<details>
<summary><strong>Click to expand: Complete Launch Options &amp; First Edit Walkthrough</strong></summary>

| Flag | Purpose |
|---|---|
| `--runtime <path>` | Path to `atlantis_runtime.exe` (falls back to `ATLANTIS_RUNTIME`). |
| `--scene <name>` | Startup scene (`integrated_showcase_demo`, `bistro`, etc.). |
| `--project <dir>` | Opens a standalone `atlantis.project.json` game project with zero-load PE Gameplay Schema Inspector, broken-reference Issues navigation, glTF reimport, and isolated standalone Playtest (Specs 0210, 0222, 0223). |
| `--ui [<file.ui.json>]` | Launches the integrated **Studio UI Editor** standalone with automatic `ui_catalog.json` discovery, multi-tab isolation, batch editing, `Timeline`/`Review` drawers, and loopback session hosting (Specs 0241, 0250–0268). |
| `--anim [<path>] [--anim-tab clip\|controller\|debug] [--anim-demo]` | Launches the **Studio Animation Editor** standalone without Vulkan; opening a real project/file uses `AnimationProjectIndex` with explicit `AnimPreviewSourceKind` (`RealTrack`/`BindPose`/`None` — zero silent showcase fallback), while `--anim-demo` (or bare `--anim`) loads the built-in showcase rig (Specs 0297, 0300, 0308). |
| `--render-path forward\|deferred` | Selects Forward (default) or Windows Deferred lighting on the Editor-owned Runtime. |
| `--renderdoc` | Attaches RenderDoc from frame 1 (`ENABLE_VULKAN_RENDERDOC_CAPTURE=1`; default `false`, zero overhead). |
| `--project-assets` / `--allow-scene-save-as` / `--allow-prefab-registration` | Enables Project Assets explorer, writable Save As / New Scene, and static Prefab authoring. |
| `--saved-scene-checkout <dir>` & `--saved-scene-cmake <exe>` | Enables in-editor `Saved Scenes` build and same-window switching (Spec 0160). |
| `--catalog <path>` & `--scene-guid <guid>` | Opens an external cooked catalog directly without recompiling (Spec 0194; pair with `--catalog-source` & `--assets-root` to edit/save). |
| `--asset-build-profile <file>` `[--asset-generation <guid>]` | Points Runtime at a managed asset build profile / generation. |
| `--smoke` / `--ui-smoke` / `--anim-smoke` / `--measure-*` | Headless CTest, standalone UI/Animation editor smoke, and latency measurement harnesses. |

**First Scene Edit Walkthrough:** `File → New scene` → open `File → Saved Scenes` → click `Build` & `Open Here` → add a Point Light from Hierarchy `+` → tweak intensity in Inspector → test `Ctrl+Z` / `Ctrl+Y` → press `Ctrl+S` (for imported scenes like Bistro, use `File → Save As…`).

</details>

---

## 3. Authoring Workflows & Controls

### Navigation, Transforms & Selection (Specs 0186–0189)

- **Multi-Selection & Context Menu**: Viewport `Ctrl+Click` toggle & one-shot `Box Select` marquee (up to 64 nodes), Hierarchy `Shift+Click` / `Shift+↑/↓` range selection, double-click focus, and right-click menu (`Focus`, `Rename / Batch Rename`, `Drop to Surface`, `Duplicate`, `Delete`, `Create Empty Child`, `Move`, `Hide / Lock / Isolate`).
- **Gizmos, Planar Handles & Snap Presets**: Single and multi-selection **Group Gizmo** with `XY / XZ / YZ` planar Move squares, configurable **Snap (`V`)** presets (`0.1–2 m` / `5°–90°` / `0.05–0.5` scale), temporary `Ctrl` mid-drag Snap inversion, **`End` Drop to Surface** (atomic multi-root drop onto nearest mesh AABB surface), and **`Esc` / right-click** cancel.
- **Inspector Transform & Color Tools**: `⋯` header menu (**Reset / Copy / Paste Transform**), **`X / Y / Z` axis tag drag-scrubbing** (`Shift` = 0.1× precision, `Ctrl` = Snap), inline sRGB color swatch + RGB/Hex popover (`Light.color`, `Camera.fog.color`), and face-to-face **Surface Alignment** + native OLE mesh drag-and-drop.

<details>
<summary><strong>Click to expand: Complete Camera &amp; Scene-Editing Shortcut Cheatsheet</strong></summary>

| Input / Shortcut | Action |
|---|---|
| **Left-drag** (empty) / **`Alt` + Left-drag** | Orbit around pivot |
| **Middle-drag** / **Wheel** (`Alt`+Right-drag) | Pan / Dolly |
| **Right-drag** + `W/A/S/D/Q/E` (+ `Shift` / Wheel) | First-person Look & Fly (wheel scales speed) |
| `W` / `E` / `R` · `X` · `V` (`Ctrl` mid-drag) | Move / Rotate / Scale · World/Local · Snap (invert) |
| `F` / Double-click Hierarchy row | Focus / frame selection |
| `End` | **Drop to Surface** (single or multi-selection, 1 atomic Undo) |
| `Ctrl+S` · `Ctrl+D` · `Delete` · `F2` | Save · Duplicate · Delete · Rename / Batch Rename |
| `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`) · `Ctrl+Shift+R` · `Esc` | Undo / Redo · Reopen · Cancel active gesture |

</details>

### Rendering, Post-Processing & Diagnostics (Specs 0145–0153, 0190, 0192)

- **Scene Rendering & Post Processing (`Scene → Rendering & Post Processing`)**: Pinned Render Path badge (`Forward`/`Deferred`), `Scene Environment…` shortcut, single-pane **Planar Reflection** locator (`Select & Focus` / `Turn Off` / `Enable on Selected`), plus all **21 camera controls** across 7 cards (`SSAO / SSGI / TAA`, `DoF`, `Exposure`, `Shadow Grading`, `Height Fog` + RGB picker, `HDR Bloom`, `.cube` `3D Look LUT`).
- **Look Comparison & Shader Diagnostics**: Side-by-side `control.captureRenderLook` plus isolated Base Color, Directional Shadow, World Normal & Roughness, Glass Opacity, and Metallic/Environment Specular viewport diagnostics.
- **One-Click RenderDoc GPU Capture**: Viewport button or `View → Capture RenderDoc Frame` attaches `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` on demand (restarting cleanly with camera preserved, or instant when launched with `--renderdoc`), suppresses overlays, captures `.rdc` to `%TEMP%\atlantis_editor\renderdoc\`, and auto-opens `qrenderdoc.exe`.

### Assets, glTF Import, Prefabs & Gameplay Components

- **Assets & glTF**: Thumbnail Assets Explorer with triangle/byte metrics, textured static glTF import + structural reimport review, in-place PBR recipe editing, and **Static Prefabs** (`Create / Update / Sync / Replay`).
- **Standalone `--project` Gameplay Inspector (Specs 0210, 0222, 0223)**: Zero-load PE inspection of `[AtlantisComponent]` + built-in `BoxCollider`/`TriggerBox` sidecars (`atlantis.scene_components/1`), chronological `CombinedUndoRouter`, clickable `file:line` compiler/runtime diagnostics, and broken-reference Issues navigation.

### Built-In Studio UI Editor (`--ui`)

<table>
  <tr>
    <td width="55%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/ui_m71_part_drag.webp" alt="Studio UI Editor live part editing and Inspector" width="500"/>
    </td>
    <td width="45%">
      The same <code>Atlantis.Editor</code> executable includes the full <strong>Studio UI Editor</strong> sharing <code>CombinedUndoRouter</code> (<code>UndoLane.Ui</code>) and <code>EditorVisuals</code> styling: 17 core widgets, real OFL <code>.afont</code> canvas, multi-tab draft isolation, component part drag &amp; multi-select batch authoring (<code>1 Undo</code>/doc), <code>F8</code> diagnostic jump, <code>Timeline</code> scrubber, per-doc <code>Review</code> queue, live <code>EN/中文</code> switching, and loopback AI co-editing.<br/><br/>
      👉 See the dedicated <strong><a href="UI-System">UI System &amp; Studio Editor Guide</a></strong>.
    </td>
  </tr>
</table>

### Built-In Studio Animation Editor (`--anim` / `Window → Animation Editor`)

<table>
  <tr>
    <td width="55%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/anim_editor_controller.webp" alt="Studio Animation Editor Controller Graph with Bezier arrows, Live Pose PiP, and 3-subtab workbench" width="500"/>
    </td>
    <td width="45%">
      <code>AnimationEditorWindow</code> (Specs 0297, 0300, 0305, 0308, 0311) shares the dark-graphite <code>UiEditorTheme</code> and provides three strictly separated Studio workspaces over Avalonia-free <code>Atlantis.Editor.Model</code>: <strong>Clip</strong> (<code>AnimationProjectIndex</code> discovery, explicit <code>AnimPreviewSourceKind</code> + <code>--anim-demo</code>, 3D-projected FK skeleton + RGB socket triad/prop viewport, lockable diamond timeline with <code>1 Drag = 1 Undo</code>, distinct <code>Apply</code> vs. atomic <code>Save</code>/<code>Save As</code>), <strong>Controller</strong> (dot-grid Bezier state graph, bottom-left <strong>Live Pose PiP</strong>, full parameter/transition/mask/socket/binding editing, side-by-side <strong>AI Proposal Review</strong> <code>Accept</code>/<code>Reject</code>/<code>Undo AI Tx</code>, and <code>atlantis.anim.authoring/1</code> loopback), and <strong>Debug / Playtest Observe</strong> (purple read-only banner, version-matched report imports, annotated graph, candidate edge cards, Pose Audit &amp; <code>ANIMATION TELEMETRY</code> card).<br/><br/>
      👉 See the dedicated <strong><a href="Animation-System">Animation System &amp; Editor Guide</a></strong>.
    </td>
  </tr>
</table>

### First-Person Playtest

Click **Play** to walk the applied scene in first person (`control.playtestView`), or run an isolated standalone game Playtest under `--project`. Stopping Playtest leaves authoring documents, unsaved UI drafts, and Undo/Redo history completely untouched.

---

## 4. Commit, Apply, Save, Recovery & Frozen ImGui Overlay

Atlantis keeps four persistence states explicit: **Commit** (in-memory authoring + Undo stack) → **Apply** (`authoring.applyTracked` atomic frame-boundary reload; failure keeps previous scene & full history) → **Save** (`authoring.saveIfCurrent` atomic write; imported scenes use `Save As`) → **Build / Switch Scene** & **Crash Recovery**.

<details>
<summary><strong>Click to expand: Troubleshooting &amp; Frozen Debug Overlay Notes</strong></summary>

- **Apply failed:** Inspect the red status-bar `Details` pill or `Window → Tasks & Issues`, fix/Undo, and click `Retry Apply`.
- **Scene switch needs rebuild:** Open `Saved Scenes` to inspect invalidation reason and click `Build`; prior document stays editable on failure.
- **Recovery prompt after crash:** Preview scene name & revision before restoring, then Apply and Save.
- **Asset imported but not visible yet:** Publication and activation are distinct; restart into the published generation shown in `Tasks & Issues`.
- **In-Process ImGui Debug Overlay (`atlantis_runtime --editor`):** Retained as a lightweight native debug tool frozen at E2 ([ADR-0125](https://github.com/slmao/Atlantis/blob/main/docs/adr/0125-out-of-process-editor-platform-and-uniform-client-interface.md)); all product features live in `Atlantis.Editor`.

</details>
