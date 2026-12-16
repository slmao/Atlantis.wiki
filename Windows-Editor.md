# Windows Editor

**Atlantis Editor App** (`src/editor_app/`, executable `Atlantis.Editor.exe`) is Atlantis's product scene editor on Windows. Built as an out-of-process **.NET 10 Avalonia** desktop application, it embeds the Vulkan viewport as a Platform child window (`--parent-window <HWND>`) and talks to `atlantis_runtime` exclusively through the **Atlantis C# SDK** over `atlantis.remote/1` — zero native engine linkage and zero editor-only backdoors.

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/editor_workspace.png" alt="Atlantis Windows Editor main workspace with custom title bar and Bistro scene" width="960"/>
</p>
<p align="center"><em>Polished Windows Editor workspace (Specs 0184 &amp; 0201) featuring custom title bar, unified toolbar, hover-only Hierarchy actions, embedded Vulkan Deferred viewport, and unified Inspector identity card.</em></p>

---

## 1. Visual Design & Layout (Specs 0184 & 0201)

The Editor uses a cohesive slate-obsidian dark visual system (surface hierarchy `#0F1014` → `#17181D` → `#1D1F26` → `#1A1C22`, calibrated Atlantis blue accent, semantic amber/emerald/rose status tokens, optical vector icons, and Segoe UI Variable + Cascadia Mono typography meeting WCAG AA contrast):

- **Custom Title Bar**: Integrated top menu bar (`File`, `Edit`, `Scene`, `View`, `Window`) with 18×18 blue Atlantis emblem badge, centered scene pill with unsaved-changes indicator, and native-style caption controls (`Minimize`, `Maximize/Restore`, `Close`).
- **Unified Toolbar**: Save and Undo/Redo on the left, `Play` / `Pause` / `Step` and live runtime pill in the center, and Scene Statistics, Layout Reset, and explicit `Apply` button (with live sync/dirty/failure badges) on the right.
- **Three-Pane Docked Workspace**:
  - **Left Dock**: `Hierarchy` tree with node-count pill, clean display names without GUID noise, hover/selection-only inline `Eye` (visibility) and `Focus` quick actions, search/filter chips, duplicate-name navigation, selection history, right-click context menu, `Shift` range selection, double-click focus, and centered in-window `New Scene` / `Save As` modal dialogs.
  - **Center Viewport**: Live embedded Vulkan child window with symmetric icon-only `Move`/`Rotate`/`Scale` and segmented `World`/`Local` controls, icon `Snap` toggle with its `▾` increment preset popover, `Box Select`/`Focus`/`Isolate` toggles, **Capture RenderDoc Frame** icon button beside `Scene camera`/`View`/`Surface` (with responsive compact `More` overflow), contextual status strip, Move planar handles (`XY`/`XZ`/`YZ`), and full edit-mode camera navigation.
  - **Right Dock**: Schema-driven `Inspector` (unified Node Identity Card with inline editable name, soft-tinted type badge, quick action icons, and borderless `Node details`; collapsible 32px-header component cards; RGB-tagged monospace Transform inputs; single-line `Mesh`/`Material` reference wells; modern pill `ToggleSwitch` controls; and the **Rendering & Post Processing** toggle — also reachable from `Scene → Rendering & Post Processing`), `Assets` browser with color-coded type badges, and `Saved Scenes` build/switch workbench.
- **Bottom Status Bar (26px)**: Connection state, concise document/apply feedback, and `Tasks & Issues` / `Diagnostics` toggles.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0184-editor-visual-redesign/standard-96-open.png" alt="Standard layout with open menu" width="460"/><br/>
      <em>Standard desktop layout with custom title bar and File menu</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0184-editor-visual-redesign/compact-96-closed.png" alt="Compact layout" width="460"/><br/>
      <em>Compact window layout with responsive overflow</em>
    </td>
  </tr>
</table>

---

## 2. Building & Launching

Build with `ATLANTIS_BUILD_EDITOR_APP=ON` (requires .NET `10.0.1xx` SDK):

```powershell
cmake -S . -B build-editor -DATLANTIS_BUILD_EDITOR_APP=ON
cmake --build build-editor --config Release
```

Launch against the matching `atlantis_runtime.exe`:

```powershell
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --runtime .\build-editor\src\runtime\Release\atlantis_runtime.exe `
  --scene bistro `
  --render-path deferred
```

### Launch Options

| Flag | Purpose |
|---|---|
| `--runtime <path>` | Path to `atlantis_runtime.exe` (falls back to `ATLANTIS_RUNTIME` env var). |
| `--scene <name>` | Startup scene from Runtime's whitelist (default `integrated_showcase_demo`, or `bistro`, etc.). |
| `--render-path forward\|deferred` | Selects Forward (default) or Windows Deferred lighting on the Editor-owned Runtime. |
| `--renderdoc` | Starts the Editor-owned Runtime with `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` so RenderDoc is attached from frame 1 for instant one-click capture (default `false`, zero overhead). |
| `--project-assets` | Enables Project Assets explorer & managed asset import/rebuild workflows. |
| `--allow-scene-save-as` | Enables creating independent hand-authored scene copies (`Save As`) and new blank scenes. |
| `--allow-prefab-registration` | Enables creating and updating static Prefabs from scene subtrees. |
| `--saved-scene-checkout <dir>` & `--saved-scene-cmake <exe>` | Enables in-editor saved-scene building and same-window scene switching (Spec 0160; requires `Atlantis.Editor.exe` apphost). |
| `--catalog <path>` & `--scene-guid <guid>` | Opens an external cooked asset catalog directly without recompiling the engine (Spec 0194; read-only by default, add paired `--catalog-source <path>` & `--assets-root <dir>` to enable live editing and Save). |
| `--asset-build-profile <file>` `[--asset-generation <guid>]` | Points Runtime at a managed asset build profile / generation for live asset rebuild iteration. |
| `--smoke` / `--measure-edit` / `--measure-frames` / `--measure-drag` / `--measure-overlay` | Headless/measurement harnesses used by CTest and latency verification (Specs 0064–0068). |

### First Edit & Save Walkthrough

1. **Create a scene:** Choose **`File → New scene`** and enter an unused name (e.g., `first_lighting`). The new camera-only scene is written to disk while the window stays on the prior scene.
2. **Build & open:** Open **`File → Saved Scenes`**, select the scene, click **`Build`** (runs an asset-only `atlantis_asset_catalog` build), and click **`Open Here`** (or **`Open`** for a separate window).
3. **Edit & verify Undo/Redo:** Add a **Point Light** from Hierarchy's `+` button, change its intensity in Inspector, press `Enter`, then test `Ctrl+Z` / `Ctrl+Y`.
4. **Save & reload:** Press `Ctrl+S` (**`File → Save`**), rebuild in Saved Scenes, reopen, and verify the saved value persists. (Built-in imported scenes such as stock Bistro stay read-only; use **`File → Save As…`** to create a writable hand-authored copy.)

---

## 3. Viewport Navigation, Shortcuts, Hierarchy, Inspector, Gizmo Placement, Rendering Panel & RenderDoc Capture (Specs 0186–0192)

### Edit-Mode Viewport Camera Navigation (Spec 0186)

All edit-mode camera motions use the conformance-tested `EditorCamera` model and operate independently of the scene's authored camera properties:

| Input | Action |
|---|---|
| **Left-drag** (empty space) or **`Alt` + Left-drag** | Orbit around the current pivot |
| **Middle-drag** | Pan parallel to the view plane |
| **Mouse wheel** or **`Alt` + Right-drag** | Dolly toward / away from the pivot |
| **Right-drag** (hold right mouse button) | First-person Look around the camera eye |
| **Right-hold + `W`/`A`/`S`/`D` & `Q`/`E`** | Fly forward/left/back/right and world down/up (hold **`Shift`** to fly faster) |
| **Right-hold + Mouse wheel** | Scale fly speed with live `Fly speed · ... u/s` feedback |
| **`F`** or **Double-click Hierarchy row** | Focus / frame the current selection in the viewport |
| **`Esc`** | Cancel an active navigation, gizmo (single or group), marquee, surface-alignment, or Inspector axis-scrub gesture |

### Unified Scene-Editing Shortcuts (Specs 0186–0189)

Shortcuts work identically whether keyboard focus sits in Avalonia workspace panes or inside the embedded Win32 Vulkan viewport. They automatically yield while typing in text fields (except `Ctrl+S`), while flying with right-click held, during Playtest, or while menus/modals are open:

| Shortcut | Action |
|---|---|
| `W` / `E` / `R` | Switch gizmo to **Move** / **Rotate** / **Scale** |
| `X` | Toggle **World / Local** coordinate space |
| `V` | Toggle **Snap** (hold **`Ctrl`** mid-drag to temporarily invert Snap) |
| `F` | **Focus selection** in viewport |
| `End` | **Drop to Surface** — drop single or multi-selected roots onto nearest pickable surface below (also under **Edit → Drop to Surface** & Hierarchy right-click menu) |
| `Ctrl+S` | **Save** hand-authored scene (settles active Inspector draft first) |
| `Ctrl+D` | **Duplicate** selected subtree(s) (also under **Edit → Duplicate**) |
| `Delete` | **Delete** selected single or multi-selected subtrees in one undoable transaction (also under **Edit → Delete**) |
| `F2` | **Rename** (focuses Inspector name field on single selection, or opens **Batch Rename** on multi-selection) |
| `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` | **Undo** / **Redo** |
| `Ctrl+Shift+R` | **Reopen** scene |
| `Esc` | Cancel active gizmo, viewport, or axis-scrub gesture |

### Multi-Selection & Hierarchy Context Menu (Specs 0186–0187)

- **Viewport `Ctrl + Left-Click` Multi-Selection** (Spec 0186): Toggle meshes and light/camera markers into or out of multi-selection directly in the 3D viewport (up to 64 nodes; `Ctrl+Click` on empty sky preserves the current selection while plain Left-Click clears it).
- **`Shift` Range Selection in Hierarchy** (Spec 0187): Use **`Shift+Click`** to select a contiguous range of currently displayed Hierarchy rows from the active anchor, **`Ctrl+Shift+Click`** to union a range into an existing multi-selection, and **`Shift+↑`/`↓`** to extend or contract from the keyboard. Respects active Hierarchy filters and enforces the 64-node cap cleanly without partial truncation.
- **Double-Click to Focus** (Spec 0187): Plain left double-click on any Hierarchy row selects and frames it in the viewport without triggering a reparent drag.
- **Right-Click Context Menu** (Specs 0187, 0189): Right-clicking an unselected Hierarchy row selects it and opens the native context menu; right-clicking an already-selected multi-selection preserves all selected nodes. Exposes **Focus selection**, **Rename / Batch Rename**, **Drop to Surface**, **Duplicate**, **Delete** (single or multi-subtree in one Undo step), **Create Empty Child**, **Move to Root / Up / Down**, **Pick Up / Move Here**, and **Hide / Lock / Isolate / Restore** visibility controls. Right-clicking empty Hierarchy space opens the root creation menu.

### Inspector Transform Actions, Axis Drag-Scrubbing & Color Picker (Spec 0188)

- **Transform `⋯` Action Menu**: Open the `⋯` menu on the Inspector's **Transform** card header for **Reset Transform** (resets Position, Rotation, and Scale to identity in one atomic Undo/Redo step), individual **Reset Position / Rotation / Scale**, and window-scoped **Copy Transform / Paste Transform** (writes only changed fields in one atomic Undo/Redo step).
- **`X` / `Y` / `Z` Axis Tag Drag-Scrubbing**: Drag horizontally on any colored `X`, `Y`, or `Z` axis tag in **Position**, **Rotation (rad)**, or **Scale** for live viewport preview (updating the node and up to 256 descendants in the Runtime World without polluting Undo history). Hold **`Shift`** for 0.1× precision, hold **`Ctrl`** for active Snap increments (shared with the viewport Snap settings popover, default `0.5` m / `15°` / `0.1` scale, never collapsing scale through `0`), press **`Esc`** or right-click to cancel back to the committed pose, or release to commit a single Undoable edit. Plain clicking (< 3 px movement) keeps opening the existing whole-vector text input.
- **Inline RGB Color Swatch & Quick Picker**: **`Light.color`** and **`Camera.fog.color`** display a clickable sRGB preview swatch (IEC 61966-2-1 linear ↔ sRGB conversion, clamping HDR > `1.0` for visual preview) right beside the numeric `TextBox`. Clicking the swatch opens a native popover with linear `[0..1]` **R / G / B** sliders, synchronized **`#RRGGBB`** hex input, and explicit **Apply / Cancel** committing one Undoable edit.

### Move Gizmo Planar Handles, Configurable Snap Presets & Drop to Surface (Spec 0189)

- **Move Gizmo Planar Handles (`XY`, `XZ`, `YZ`)**: In **Move** mode, translucent corner plane squares (normal-axis colored, highlighting yellow alongside both constituent axis shafts while active) support smooth 2-axis 3D ray-plane translation for both single-node (**World** & **Local** space) and multi-selection **Group Gizmo** (**World** space). Axis arrows retain `8 px` pick priority and grazing planes (`|dot| < 0.15`) are automatically skipped. Press **`Esc`** or right-click mid-drag (single or group) to cancel and revert the Runtime preview with zero commit.
- **Configurable Snap Presets & Temporary `Ctrl` Snap Inversion**: Click the **`▾`** button beside **Snap (`V`)** in the viewport command bar (relocated under **More** at compact width) to choose session increments — **Move** (`0.1 / 0.25 / 0.5* / 1 / 2 m`), **Rotate** (`5° / 15°* / 30° / 45° / 90°`), and **Scale** (`0.05 / 0.1* / 0.25 / 0.5`). Presets apply across viewport Gizmos, Group Gizmo, and Inspector `Ctrl` axis drag-scrubbing. Holding **`Ctrl`** during any Gizmo drag dynamically inverts Snap (`snapToggle ^ control`) without changing the toolbar toggle.
- **Drop to Surface (`End`)**: Press **`End`** (or choose **Edit → Drop to Surface** or Hierarchy row right-click **Drop to Surface**) to drop 1–64 selected topmost roots vertically (`-Y`) onto the nearest non-self pickable surface below each subtree's mesh AABB bottom (or world origin for non-renderable lights/cameras/empties). Commits all valid drops in **one atomic transaction and one Undo/Redo step**, skipping void/flush nodes cleanly with status feedback.

### Scene Rendering & Post Processing Settings Panel (Spec 0190)

Open via **`Scene → Rendering & Post Processing`** (automatically switches the right dock to the `Inspector` tab and opens the panel) or via the right-pane **Post Processing** icon toggle:

- **Pinned Scene Rendering Overview Card**:
  - **Render Path Badge (Read-Only)**: Displays the active launch render path (**`Forward`** or **`Deferred`**) with a tooltip noting `--render-path forward|deferred` and that reflections use IBL + single-pane Planar Reflection (SSR is not implemented).
  - **Scene Environment Shortcut**: Direct **`Scene Environment…`** button launching the IBL environment selector dialog.
  - **Planar Reflection Locator & Toggle**: Single-batch scans `Renderable.planarReflection` across the scene. When an active reflective surface exists, displays its name with **`Select & Focus`** (selects in Hierarchy and frames in viewport) and **`Turn Off`**; when off and a single `Renderable` mesh is selected in a writable scene, offers **`Enable on Selected`** — each committing as one guarded, undoable transaction.
- **All 21 Camera Rendering & Post-Processing Controls in 7 Ordered Cards**:
  - **Rendering Effects** (`N/3 On` status pill): One-click guarded `Off`/`On` switches for **Ambient Occlusion (SSAO)**, **Indirect Light (SSGI)**, and **Temporal AA (TAA)**.
  - **Depth of Field** (`On`/`Off` pill): One-click switch + Focus Distance, Far Transition, and Far Blur Radius.
  - **Exposure**: Manual Exposure Compensation (EV).
  - **Shadow Grading** (`On`/`Off` pill): One-click switch + Strength, Lower Y, and Upper Y.
  - **Fog**: Inline 22×22 sRGB color swatch + native RGB/Hex picker popover beside `Camera.fog.color`, plus Density, Height, Height Falloff, and Max Opacity.
  - **Bloom**: Strength and Threshold.
  - **Color Grading (3D LUT)**: Resolved asset name / `None`, `.cube`-filtered catalog **`Choose…`** popover, **`Clear`** button (`PropertyValue.Absent`), and LUT Strength.
- **Revision-Guarded Safety (Specs 0144, 0190)**: Every toggle, color pick, LUT selection/clear, and planar reflection edit commits through host document-revision guards in a single Undo/Redo step + Apply. Uncommitted numeric text drafts block conflicting switches cleanly, active-camera switches retire drafts to copy/discard without silent overwrites, and imported/legacy scenes degrade cleanly to read-only.

### One-Click RenderDoc GPU Frame Capture & Auto-Open (Spec 0192)

Trigger a clean single-frame Vulkan RenderDoc `.rdc` capture from the **Capture RenderDoc Frame** icon button in the viewport top-right command bar (right beside `Scene camera` and `View`, collapsing into `More` at compact width `< 660 px`) or via **`View → Capture RenderDoc Frame`**:

- **Zero Overhead by Default (On-Demand Attachment)**: Normal Editor sessions launch without RenderDoc's Vulkan layer. Pass **`--renderdoc`** to attach from frame 1, or click the button in an ordinary session to open an **Enable RenderDoc & Capture** confirmation dialog.
- **Seamless Runtime Restart & Camera Preservation**: Confirming guards any unsaved hand-authored edits through the existing Save/Discard/Cancel leave flow, restarts the child `atlantis_runtime.exe` inside the same Editor window with `ENABLE_VULKAN_RENDERDOC_CAPTURE=1`, preserves your exact current viewport camera pose, automatically captures one frame, and keeps RenderDoc attached so every subsequent click captures instantaneously with zero restart.
- **Clean Scene Capture & Auto-Open**: RenderDoc's in-viewport HUD overlay is suppressed (`MaskOverlayBits(0, 0)`), Editor gizmo/selection overlays are temporarily suppressed for the captured frame (`withOverlay = false`), captures work whether Runtime frames are running or paused (Forward & Deferred), and the resulting `.rdc` (saved under `%TEMP%\atlantis_editor\renderdoc\`) opens automatically in a detached **`qrenderdoc.exe`** window.
- **Deterministic Windows Discovery**: Resolves RenderDoc via `ATLANTIS_RENDERDOC_UI` / `RENDERDOC_UI` env overrides → `HKLM\SOFTWARE\Khronos\Vulkan\ImplicitLayers` (`renderdoc.json` sibling `qrenderdoc.exe`) → `C:\Program Files\RenderDoc\qrenderdoc.exe` → `PATH`. External `--attach` sessions and hosts without RenderDoc installed surface clear actionable notices without restarting.

---

## 4. Core Authoring Features

### Selection, Hierarchy & Navigation
- **Viewport Picking & Marquee Selection** (Specs 0158, 0186): Click or `Ctrl+Click` to select/toggle nearest mesh or light/camera marker (outlined via `ViewportOverlay`), or arm one-shot **Box Select** to marquee-select multiple projected mesh centers (including occluded meshes).
- **Duplicate-Name Navigation** (Spec 0156): Jump cleanly across nodes sharing the same display name in large scenes like Bistro.
- **Selection History** (Spec 0157): Navigate Back / Forward through recent explicit single-node selections.
- **Named Selection Sets** (Spec 0159): Save, recall, and manage named object groups.
- **Visibility, Locking & Isolation** (Spec 0136): Hide, lock, or isolate subsets of the scene in the hosted viewport without modifying the authoring document.
- **View Bookmarks** (Spec 0147): Save and jump between named camera viewpoints (e.g., Bistro reference views).

### Transforms, Placement & Alignment
- **Gizmo Editing & Multi-Selection Structural Edits** (Specs 0068, 0107–0108, 0187, 0189): Live Runtime World preview during single or group gizmo drag (including Move `XY`/`XZ`/`YZ` planar handles, configurable Snap presets, live `Ctrl` snap inversion, and `Esc`/right-click cancel); releasing commits one coalesced Authoring transaction + explicit Apply. Multi-selection **Duplicate**, **Delete**, and **Drop to Surface** (`End`) each commit atomically and undo/redo in a single step, tracked in the Editor's history (surviving applies and clearing on `DocumentReopened`).
- **Surface Alignment** (Spec 0135): Pick rectangular faces on source and target meshes (`control.pickAlignmentFaces`) to snap/align objects flush against surfaces.
- **Batch Operations** (Spec 0141): Guarded batch rename across multi-selections with document-revision checks.
- **Drag-and-Drop Mesh Placement** (Specs 0128–0129): Drag cooked meshes or static glTF groups directly into the viewport via native OLE drop.

### Assets, glTF Import & Prefabs
- **Assets Explorer with Thumbnails** (Specs 0134, 0142): Browse cooked meshes, textures, materials, environments, and Prefabs with on-demand rendered thumbnails and triangle/texture byte metrics (Spec 0140).
- **Textured Static glTF Import & Structural Reimport** (Specs 0130, 0139, 0161): Import textured static glTF bundles from the project inbox, manage base-color/normal/metallic-roughness/occlusion PNG textures, edit and preview material recipes in-place, and review structural diffs before committing a glTF reimport.
- **Static Prefabs** (Specs 0132–0133): Register committed subtrees as Prefabs, instantiate them into scenes, push donor edits back to Prefab sources, and synchronize instances.

### Materials, Lighting, Post-Processing & Diagnostics
- **Lighting & Environment Workbench** (Specs 0143, 0150): Adjust directional light, point lights, shadow parameters, and scene environment IBL assets.
- **Scene Rendering & Post-Processing Panel** (Specs 0144, 0190): Unified panel (`Scene → Rendering & Post Processing`) covering launch Render Path badge, Scene Environment shortcut, single-pane Planar Reflection locator/toggle, one-click SSAO/SSGI/TAA/DoF/Shadow Grading switches with live status pills, Exposure, Height Fog with inline RGB picker, HDR Bloom, and `.cube` 3D Look LUT selection/clear.
- **Render Look Presets & Side-by-Side Comparison** (Specs 0145–0146): Compare two complete render looks at a fixed camera without applying edits.
- **Material & Shadow Diagnostics** (Specs 0148–0153): Inspect isolated base color, directional shadow toggle, world normals & roughness, foreground glass Blend alpha, and metallic/environment specular channels directly from viewport pixels.
- **One-Click RenderDoc Frame Capture** (Spec 0192 / ADR 0233): Capture clean scene frames to `.rdc` (on demand or with `--renderdoc`) and auto-open in `qrenderdoc.exe` via the shared `control.captureRenderDoc` protocol.

### First-Person Playtest (Specs 0162–0163)

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0162/s3-storefront-walk-after.jpg" alt="First-person Playtest inside Atlantis Windows Editor" width="840"/>
</p>

Click **Play** in the toolbar to walk through the applied scene in first person inside the embedded viewport. Playtest uses a dedicated hosted play view (`control.playtestView`) tied to the active connection and settled present confirmation, leaving your authoring document and undo/redo history completely untouched when you click **Stop**.

---

## 5. Commit, Apply, Save, Build & Recovery Model

Atlantis intentionally keeps four operations distinct so you always know what is on screen vs. what is on disk:

1. **Commit (Authoring Edit)** — Updates the in-memory authoring document and pushes a record onto Editor Undo/Redo history.
2. **Apply (`authoring.applyTracked`)** — Cooks the document in memory and triggers an atomic Runtime scene reload at the next frame boundary. If reload fails, the viewport safely keeps the previous scene while your document history remains intact so you can fix and retry.
3. **Save (`authoring.saveIfCurrent`)** — Writes a hand-authored `.scene` file atomically to disk, guarded by document ID + revision. (For imported scenes like Bistro, use **Save As** to create a writable hand-authored copy.)
4. **Build / Switch Scene** — Rebuilds cooked assets or switches to another saved scene in the same window without losing unsaved work.
5. **Crash Recovery** — After an unexpected exit, the Editor detects pending recovery copies and lets you preview, restore, or discard them explicitly.

### Troubleshooting & Recovery

- **Apply failed and the viewport still shows old objects:** Inspect the error in the red status-bar failure pill (**Details**) or **`Window → Tasks & Issues`**, fix or Undo the offending reference/field, then click **`Retry Apply`** (toolbar or status bar). Committed nodes stay intact.
- **Request outcome is unknown:** Copy diagnostics and inspect the target scene/catalog files to verify whether the prior request settled before retrying, avoiding duplicate creations.
- **Scene switch failed or requires another Build:** Check the invalidation reason and build log in **Saved Scenes**; rebuild whenever scene source, asset inputs, or runtime binaries change. Your previous document remains editable on launch failure.
- **Recovery copy appears after an unexpected exit:** Preview the recovery copy and check scene name and revision before restoring, then run Apply and Save. If the formal source changed externally, inspect the external file before discarding recovery.
- **Imported asset succeeded but Assets still shows older content:** Check **`Tasks & Issues`** for the published generation and restart into that generation to activate it (publication and activation are intentionally distinct).

---

## 6. Frozen In-Process Debug Editor (`atlantis_runtime --editor`)

Atlantis also retains the original in-process **Dear ImGui** debug overlay (`src/editor/`, launched with `atlantis_runtime --editor`). Per [ADR-0125](https://github.com/slmao/Atlantis/blob/main/docs/adr/0125-out-of-process-editor-platform-and-uniform-client-interface.md), it is **frozen at E2** as a lightweight native debug tool (hierarchy, schema inspector, viewport gizmo, client-side undo); all product editor features live in `Atlantis Editor App`.
