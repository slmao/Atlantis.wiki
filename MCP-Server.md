# MCP Server (`atlantis-mcp`)

**Atlantis MCP** (`src/mcp/Atlantis.Mcp/`, Specs 0070, 0071, 0244, 0249, 0252, 0254, 0267, 0268, 0277, 0279, 0282, 0285, 0300, 0308; [ADR-0138](https://github.com/slmao/Atlantis/blob/main/docs/adr/0138-agent-tool-layer-host.md), [ADR-0285](https://github.com/slmao/Atlantis/blob/main/docs/adr/0285-ui-mcp-tool-tier-scoped-auto-commit-and-bounded-repair.md), [ADR-0305](https://github.com/slmao/Atlantis/blob/main/docs/adr/0305-ui-m10-batch-authoring-scoped-context-review-handoff-and-benchmarking.md), [ADR-0314](https://github.com/slmao/Atlantis/blob/main/docs/adr/0314-compiled-animation-controller-package-and-shared-coauthoring-session.md), [ADR-0342](https://github.com/slmao/Atlantis/blob/main/docs/adr/0342-unified-animation-coauthoring-review-and-preview-source-separation.md)) is a **.NET 10** Model Context Protocol stdio host that lets AI agents operate **3D Runtime/Authoring sessions** (`atlantis.remote/1`), **UI Authoring sessions** (`--ui-session` / `--ui-dir`), and **Animation Authoring sessions** (`--anim-session` / `--anim-dir`) with zero native code and zero agent-only backdoors.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/ui/demo_ai_mcp_repair.webp" alt="Live AI MCP co-editing, selective undo, lock rejection and 800x600 auto-repair" width="820"/>
</p>
<p align="center"><em><strong>Animated Live Capture (UI MCP):</strong> Human move → AI insert → selective undo → <code>LockedTarget</code> refusal → bounded 800×600 overflow auto-repair (<code>Overflows: 1 → 0</code>).</em></p>

---

## 1. Building & Launch Modes

```powershell
cmake -S . -B build-mcp -DATLANTIS_BUILD_MCP=ON
cmake --build build-mcp --config Release
# Output: build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll
```

| Mode | Launch Arguments | Behavior & Security Ceiling |
|---|---|---|
| **3D Scene Session** | `--session <runtime.session.json>` *(or `ATLANTIS_SESSION` / `./.atlantis/runtime.session.json`)* | Connects to `atlantis_runtime --listen 0` over `atlantis.remote/1`; exposes `world.*`, `authoring.*`, `control.*`, `assets.*`, and composed helpers. |
| **Live UI Co-Editing** | `--ui-session <ui-session.json>` | Attaches to a running **Studio UI Editor** (`Atlantis.Editor --ui`) over loopback `atlantis.ui_authoring/1`; honors Editor session policy & forces `actor=Ai`. |
| **Standalone UI Dir** | `--ui-dir <dir>` `[--ui-allow-writes]` `[--ui-allow-save]` | Hosts a local `UiAuthoringSession` for the directory. **Defaults to preview-only** (`AllowAiDraftWrites=false, AllowAiDiskSave=false, AllowSharedTemplateWrites=false`); draft writes, disk saves, and shared template edits are independent opt-ins (Specs 0252, 0268). |
| **Live Animation Co-Editing** | `--anim-session <anim-session.json>` | Attaches to a running **`AnimationEditorWindow`** over loopback `atlantis.anim.authoring/1`; exposes the closed **11-tool `anim.*` tier** with single-writer OCC, locks, narrowing scope & forced `actor=Ai`. |
| **Standalone Animation Dir** | `--anim-dir <dir>` | Hosts a local `AnimationAuthoringSession` + `AnimationProjectIndex` over `.animcontroller.json`, `.clipmeta.json`, `.animbinding.json`, `.animoverride.json`, and `.animlib.json` files without requiring a desktop Editor or 3D Runtime (Specs 0277–0308). |

> [!NOTE]
> `stdout` is strictly reserved for MCP JSON-RPC frames; diagnostics log to `stderr`. `atlantis-mcp` opens no listening socket and exits cleanly when stdin closes or the attached Runtime terminates.

<details>
<summary><strong>Click to expand: Example <code>mcp.json</code> Client Configuration (3D Scene &amp; UI Mode)</strong></summary>

```json
{
  "mcpServers": {
    "atlantis-3d": {
      "command": "dotnet",
      "args": ["D:/Atlantis/build-mcp/csharp/Release/Atlantis.Mcp/Atlantis.Mcp.dll", "--session", "D:/temp/atlantis.session.json"]
    },
    "atlantis-ui-preview": {
      "command": "dotnet",
      "args": ["D:/Atlantis/build-mcp/csharp/Release/Atlantis.Mcp/Atlantis.Mcp.dll", "--ui-dir", "D:/Atlantis/examples/csharp/TimedRacing/assets/ui"]
    }
  }
}
```

</details>

---

## 2. UI Authoring Tool Tier (Closed 9-Tool `ui.*` Surface)

Exposed when `--ui-session` or `--ui-dir` is active (see [UI System & Studio Editor](UI-System)):

| Tool | Purpose |
|---|---|
| `ui.describe` | Inspect open documents, 17-widget/component/theme schemas, and data/action ports; additive M10.2 filters (`document`, `focusNodes`, `taskGoal`, `includeLayout`, `viewports`) emit compact `taskContext` (`-69.1%` payload). |
| `ui.read` | Read canonical document JSON, current revision, and active locks. |
| `ui.query_layout` | Evaluate multi-viewport rects, size-source provenance, text overflow, clipping, and focus counts without writing. |
| `ui.preview_diff` | Zero-side-effect dry run returning semantic diffs, diagnostics, and multi-viewport layout probes. |
| `ui.commit` | Single-writer OCC atomic commit (`expectedRevision`, canonical `requestId` hash covering `Scope` + `SafeArea`, forced `actor=Ai`). |
| `ui.undo` / `ui.redo` | Forward-revision undo/redo with selective `targetRevision` rollback (AI cannot undo human revisions). |
| `ui.save` | Guarded atomic disk write (never implicit on commit; requires explicit `AllowAiDiskSave`). |
| `ui.validate_and_repair` | Bounded deterministic overflow/narrow-screen/clip auto-repair (`autoCommit=false` default; returns structured `UiRepairFailureHandoff` with 0 writes on lock/scope/budget stop). |

---

## 2.5 Animation Authoring Tool Tier (Closed 11-Tool `anim.*` Surface)

Exposed when `--anim-session` or `--anim-dir` is active (see **[Animation System & Editor](Animation-System)**):

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/animation/demo_anim_ai_coauthoring.webp" alt="Live Animation MCP co-editing walkthrough with lock protection, A/B compare, stale revision refusal, and selective undo" width="800"/>
</p>

| Tool | Purpose |
|---|---|
| `anim.describe` / `anim.read` | Inspect open controllers + clip-metadata/binding/override summaries, per-library `(SourceGuid, ClipId)` clip records, bone names, `operationKinds`, locks, and policy/scope; read any `documentKind` (`controller` \| `clip` \| `binding` \| `override`). |
| `anim.validate` / `anim.preview_diff` | Dry-compile controllers or preview candidate operations across any `documentKind` with semantic diffs and zero revision mutation. |
| `anim.simulate` / `anim.compare` / `anim.inspect` | Run fixed-step simulation, clip-metadata-aware A/B comparison (`stateFirstEntryDiffs`, duplicate events, optional `stageForReview: true` Studio Review handoff), or inspect states/masks/sockets/missed-edge explanations + Editor jump targets. |
| `anim.commit` / `anim.undo` / `anim.redo` / `anim.save` | Single-writer OCC atomic commit across any `documentKind` (`expectedRevision`, idempotent `requestId`, `TargetLocked` guard), policy/lock-enforced forward-revision selective undo & LIFO redo preserving independent human edits and nested subtrees, and explicit atomic disk save (`AllowAiDiskSave`). |

---

## 3. 3D Scene Tool Architecture & Catalog

3D mode organizes tools into three tiers: **Exact** (1:1 onto `atlantis.remote/1`), **Composed** (single-transaction helpers like `create_node` / `set_properties`), and **Events** (`world.drain_events`, `authoring.drain_events`). Non-object structured results are automatically wrapped for older MCP protocol versions.

<details>
<summary><strong>Click to expand: Runtime World, Authoring &amp; Composed 3D Tools</strong></summary>

| Group | Tools |
|---|---|
| **Runtime World (Disposable)** | `world.schema`, `world.list_entities`, `world.get_property`, `world.submit_transaction`, `world.drain_failures`, `world.drain_events` |
| **Authoring Document (Persistent)** | `authoring.schema`, `authoring.open`, `authoring.document`, `authoring.document_state`, `authoring.list_nodes`, `authoring.get_property`, `authoring.active_camera`, `authoring.submit_transaction`, `authoring.drain_failures`, `authoring.drain_events`, `authoring.apply_tracked`, `authoring.apply_status` *(+ legacy `apply`)*, `authoring.save`, `authoring.save_if_current`, `authoring.reopen_if_current`, `authoring.save_as`, `authoring.create_scene`, `authoring.create_prefab` / `update_prefab` / `sync_prefab` / `replay_prefab`, `authoring.recovery_status` / `restore_recovery` / `discard_recovery` |
| **Composed Shorthands (1 Tx)** | `create_node` *(mints GUID; read `NodeCreated` via `drain_events`)*, `destroy_node`, `set_properties`, `add_component`, `remove_component`, `set_parent`, `set_active_camera` |

</details>

<details>
<summary><strong>Click to expand: Runtime Control, Diagnostics &amp; Asset Job Tools</strong></summary>

| Group | Tools |
|---|---|
| **Control & Viewport** | `control.status`, `control.pause`, `control.resume`, `control.step` *(returns PNG path + MCP image content)*, `control.set_viewport_camera`, `control.viewport_navigation`, `control.set_viewport_overlay`, `control.raycast`, `control.pick_alignment_faces`, `control.viewport_visibility`, `control.set_viewport_visibility`, `control.pick_viewport`, `control.pick_viewport_rectangle`, `control.playtest_view`, `control.diagnostics` |
| **Material & Look Diagnostics** | `control.pick_material_binding`, `control.pick_glass_material_binding`, `control.capture_render_look`, `control.capture_directional_shadow_diagnostic`, `control.capture_material_diagnostic`, `control.capture_glass_diagnostic`, `control.capture_metallic_environment_diagnostic`, `control.capture_normal_roughness_diagnostic` |
| **Catalog & Previews** | `assets.list`, `assets.get`, `assets.content_metrics`, `assets.static_group`, `assets.prefab`, `assets.prefab_revision`, `assets.scan_project`, `assets.project_scan_status`, `assets.preview_mesh`, `assets.preview_mesh_material`, `assets.preview_material_draft*` |
| **Recipes, Imports & Rebuilds** | `assets.material_read*` / `material_save*` / `material_status`, `assets.import` / `texture_import` / `normal_map_import` / `metallic_roughness_import` / `occlusion_import` *(+ `*_status`)*, `assets.rename_texture` / `move_texture` / `check_texture_removal` / `remove_texture`, `assets.static_group_reimport_review` / `commit_static_group_reimport`, `assets.rebuild` / `rebuild_status` |

</details>

---

## 4. Mandatory Agent Operating Rules

> [!IMPORTANT]
> 1. **Ticket ≠ Success (3D):** Always call `authoring.drain_failures` and check your ticket before calling `authoring.apply_tracked`.
> 2. **Use Tracked Apply:** Poll `authoring.apply_status` with your receipt ID until terminal (`Applied`, failed, or superseded). Paused runtimes hold apply until `control.step` / `control.resume`.
> 3. **Authoring vs. Runtime World:** Use `authoring.*` + `apply_tracked` + `save_if_current` for persistent scene edits; `world.submit_transaction` is disposable.
> 4. **UI Protected Nodes, Templates & Idempotency:** Never retry a `ui.*` `requestId` with changed payload, `Scope`, or viewport `SafeArea` (`RequestIdConflict`); edits that indirectly shift or interactively occlude locked controls, or mutate shared component templates without `AllowSharedTemplateWrites`, are rejected across all write paths (with `UiRepairFailureHandoff` preserving drafts).
> 5. **Asset Rebuilds Require Restart:** Durable build artifacts become active in Runtime only after an explicit local restart.

---

## 5. Testing Atlantis MCP

```powershell
# Fast CPU-only MCP unit, UI authoring (M5-M10), and package-policy tests
ctest --test-dir build-mcp -C Release -L mcp -LE gpu --output-on-failure

# Full live stdio MCP integration against real atlantis_runtime (requires Vulkan GPU)
ctest --test-dir build-mcp -C Release -L mcp --output-on-failure
```
