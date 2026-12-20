# MCP Server (`atlantis-mcp`)

**Atlantis MCP** (`src/mcp/Atlantis.Mcp/`, Specs 0070, 0071, 0244, 0249, 0252; [ADR-0138](https://github.com/slmao/Atlantis/blob/main/docs/adr/0138-agent-tool-layer-host.md), [ADR-0285](https://github.com/slmao/Atlantis/blob/main/docs/adr/0285-ui-mcp-tool-tier-scoped-auto-commit-and-bounded-repair.md)) is a **.NET 10** Model Context Protocol stdio host that lets AI agents operate both **3D Runtime/Authoring sessions** (`atlantis.remote/1`) and **UI Authoring sessions** (`--ui-session` or `--ui-dir`) with zero native code and zero agent-only backdoors.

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
| **Standalone UI Dir** | `--ui-dir <dir>` `[--ui-allow-writes]` `[--ui-allow-save]` | Hosts a local `UiAuthoringSession` for the directory. **Defaults to preview-only** (`AllowAiDraftWrites=false, AllowAiDiskSave=false`); draft writes and disk saves are independent opt-ins (Spec 0252 `A1`). |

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
| `ui.describe` / `ui.read` | Inspect active document revision, component/slot tree, catalog ports, locks, and expanded validation diagnostics. |
| `ui.preview_transaction` | Zero-side-effect multi-viewport dry run returning semantic diffs, text overflow, and clipping probes. |
| `ui.commit` | Single-writer OCC atomic commit (`baseRevision`, canonical `requestId` hash covering `Scope` + `SafeArea`, forced `actor=Ai`). |
| `ui.validate_and_repair` | Bounded deterministic layout auto-repair (`autoCommit=false` by default; enforces locks, scopes, and indirect-shift/occlusion guards). |
| `ui.undo` / `ui.redo` | Forward-revision undo/redo with selective `targetRevision` rollback (AI cannot undo human revisions). |
| `ui.set_lock` / `ui.save` | Manage `Position`/`Content`/`Style`/`Subtree` locks (including parts like `race/pause`); atomic save requires explicit `AllowAiDiskSave`. |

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
> 4. **UI Protected Nodes & Idempotency:** Never retry a `ui.*` `requestId` with changed payload, `Scope`, or viewport `SafeArea` (`RequestIdConflict`); edits that indirectly shift or interactively occlude locked controls are rejected across all write paths.
> 5. **Asset Rebuilds Require Restart:** Durable build artifacts become active in Runtime only after an explicit local restart.

---

## 5. Testing Atlantis MCP

```powershell
# Fast CPU-only MCP unit, UI authoring (44/44), and package-policy tests
ctest --test-dir build-mcp -C Release -L mcp -LE gpu --output-on-failure

# Full live stdio MCP integration against real atlantis_runtime (requires Vulkan GPU)
ctest --test-dir build-mcp -C Release -L mcp --output-on-failure
```
