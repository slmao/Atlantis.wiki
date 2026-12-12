# Windows Editor

**Atlantis Editor App** (`src/editor_app/`, executable `Atlantis.Editor.exe`) is Atlantis's product scene editor on Windows. Built as an out-of-process **.NET 10 Avalonia** desktop application, it embeds the Vulkan viewport as a Platform child window (`--parent-window <HWND>`) and talks to `atlantis_runtime` exclusively through the **Atlantis C# SDK** over `atlantis.remote/1` — zero native engine linkage and zero editor-only backdoors.

> **Complete Illustrated Offline Manual**: For step-by-step tutorials, detailed keyboard/mouse workflows, and troubleshooting checklists, open [`docs/editor/index.html`](https://github.com/slmao/Atlantis/blob/main/docs/editor/index.html) locally in a browser after cloning the repository.

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/editor_workspace.png" alt="Atlantis Windows Editor main workspace with custom title bar and Bistro scene" width="960"/>
</p>
<p align="center"><em>Redesigned Windows Editor workspace (Spec 0184) featuring custom title bar, unified toolbar, clean hierarchy names, embedded Vulkan Deferred viewport, and tabbed Inspector/Tools dock.</em></p>

---

## 1. Visual Design & Layout (Spec 0184)

The Editor uses a cohesive dark-slate visual system (surface hierarchy `#14161A` → `#1E2128` → `#252A34`, Atlantis blue accent `#3B82F6`, semantic amber/emerald/rose status tokens):

- **Custom Title Bar**: Integrated top menu bar (`File`, `Edit`, `View`, `Tools`, `Help`), centered window title displaying the active scene and dirty indicator (`*`), and native-style caption controls (`Minimize`, `Maximize/Restore`, `Close`).
- **Unified Toolbar**: Transform gizmo modes (`Translate`, `Rotate`, `Scale`), coordinate space (`World`/`Local`), explicit `Apply` button with live sync/dirty/failure badges, `Play` / `Stop` first-person playtest trigger, and responsive compact overflow menu (`More`) for narrower windows.
- **Three-Pane Docked Workspace**:
  - **Left Dock**: `Hierarchy` tree (clean display names without GUID noise, search/filter, duplicate-name navigation, visibility/lock/isolation indicators) and `Assets` / `Saved Scenes` tabs.
  - **Center Viewport**: Live embedded Vulkan child window with viewport toolbar (render look, view bookmarks, camera framing, diagnostics) and floating HUD badges.
  - **Right Dock**: Schema-driven `Inspector` (transforms, materials, lights, cameras, post-processing) plus workbench tabs (`Lighting & Environment`, `Post-Processing`, `Diagnostics`, `Selection Sets`, `Scene Statistics`).
- **Bottom Status Bar**: Connection state, frame generation, selection count, and concise recovery/apply feedback.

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
| `--project-assets` | Enables Project Assets explorer & managed asset import/rebuild workflows. |
| `--allow-scene-save-as` | Enables creating independent hand-authored scene copies (`Save As`) and new blank scenes. |
| `--allow-prefab-registration` | Enables creating and updating static Prefabs from scene subtrees. |
| `--saved-scene-checkout <dir>` & `--saved-scene-cmake <exe>` | Enables in-editor saved-scene building and same-window scene switching (Spec 0160; requires `Atlantis.Editor.exe` apphost). |
| `--asset-build-profile <file>` `[--asset-generation <guid>]` | Points Runtime at a managed asset build profile / generation for live asset rebuild iteration. |
| `--smoke` / `--measure-edit` / `--measure-frames` / `--measure-drag` / `--measure-overlay` | Headless/measurement harnesses used by CTest and latency verification (Specs 0064–0068). |

---

## 3. Core Authoring Features

### Selection, Hierarchy & Navigation
- **Viewport Picking & Marquee Selection** (Spec 0158): Click to select nearest mesh (outlined via `ViewportOverlay`), or box-drag marquee selection to select multiple projected mesh centers (including occluded meshes).
- **Duplicate-Name Navigation** (Spec 0156): Jump cleanly across nodes sharing the same display name in large scenes like Bistro.
- **Selection History** (Spec 0157): Navigate Back / Forward through recent selection states.
- **Named Selection Sets** (Spec 0159): Save, recall, and manage named object groups.
- **Visibility, Locking & Isolation** (Spec 0136): Hide, lock, or isolate subsets of the scene in the hosted viewport without modifying the authoring document.
- **View Bookmarks** (Spec 0147): Save and jump between named camera viewpoints (e.g., Bistro reference views).

### Transforms, Placement & Alignment
- **Gizmo Editing**: Live Runtime World preview during drag; releasing commits one coalesced Authoring transaction + explicit Apply, tracked in the Editor's own multi-step Undo/Redo history (Spec 0068, surviving applies and clearing on `DocumentReopened`).
- **Surface Alignment** (Spec 0135): Pick rectangular faces on source and target meshes (`control.pickAlignmentFaces`) to snap/align objects flush against surfaces.
- **Batch Operations** (Spec 0141): Guarded batch rename across multi-selections with document-revision checks.
- **Drag-and-Drop Mesh Placement** (Specs 0128–0129): Drag cooked meshes or static glTF groups directly into the viewport via native OLE drop.

### Assets, glTF Import & Prefabs
- **Assets Explorer with Thumbnails** (Specs 0134, 0142): Browse cooked meshes, textures, materials, environments, and Prefabs with on-demand rendered thumbnails and triangle/texture byte metrics (Spec 0140).
- **Textured Static glTF Import & Structural Reimport** (Specs 0130, 0139, 0161): Import textured static glTF bundles from the project inbox, manage base-color/normal/metallic-roughness/occlusion PNG textures, edit and preview material recipes in-place, and review structural diffs before committing a glTF reimport.
- **Static Prefabs** (Specs 0132–0133): Register committed subtrees as Prefabs, instantiate them into scenes, push donor edits back to Prefab sources, and synchronize instances.

### Materials, Lighting, Post-Processing & Diagnostics
- **Lighting & Environment Workbench** (Specs 0143, 0150): Adjust directional light, point lights, shadow parameters, and scene environment IBL assets.
- **Post-Processing Panel** (Spec 0144): Live controls for manual exposure, SSAO, SSGI, TAA, Far DoF, height fog, HDR bloom, shadow grading, and 3D Look LUT.
- **Render Look Presets & Side-by-Side Comparison** (Specs 0145–0146): Compare two complete render looks at a fixed camera without applying edits.
- **Material & Shadow Diagnostics** (Specs 0148–0153): Inspect isolated base color, directional shadow toggle, world normals & roughness, foreground glass Blend alpha, and metallic/environment specular channels directly from viewport pixels.

### First-Person Playtest (Specs 0162–0163)

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/editor/media/playtest.jpg" alt="First-person Playtest inside Atlantis Windows Editor" width="840"/>
</p>

Click **Play** in the toolbar to walk through the applied scene in first person inside the embedded viewport. Playtest uses a dedicated hosted play view (`control.playtestView`) tied to the active connection and settled present confirmation, leaving your authoring document and undo/redo history completely untouched when you click **Stop**.

---

## 4. Commit, Apply, Save, Build & Recovery Model

Atlantis intentionally keeps four operations distinct so you always know what is on screen vs. what is on disk:

1. **Commit (Authoring Edit)** — Updates the in-memory authoring document and pushes a record onto Editor Undo/Redo history.
2. **Apply (`authoring.applyTracked`)** — Cooks the document in memory and triggers an atomic Runtime scene reload at the next frame boundary. If reload fails, the viewport safely keeps the previous scene while your document history remains intact so you can fix and retry.
3. **Save (`authoring.saveIfCurrent`)** — Writes a hand-authored `.scene` file atomically to disk, guarded by document ID + revision. (For imported scenes like Bistro, use **Save As** to create a writable hand-authored copy.)
4. **Build / Switch Scene** — Rebuilds cooked assets or switches to another saved scene in the same window without losing unsaved work.
5. **Crash Recovery** — After an unexpected exit, the Editor detects pending recovery copies and lets you preview, restore, or discard them explicitly.

---

## 5. Frozen In-Process Debug Editor (`atlantis_runtime --editor`)

Atlantis also retains the original in-process **Dear ImGui** debug overlay (`src/editor/`, launched with `atlantis_runtime --editor`). Per [ADR-0125](https://github.com/slmao/Atlantis/blob/main/docs/adr/0125-out-of-process-editor-platform-and-uniform-client-interface.md), it is **frozen at E2** as a lightweight native debug tool (hierarchy, schema inspector, viewport gizmo, client-side undo); all product editor features live in `Atlantis Editor App`.
