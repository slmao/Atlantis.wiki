# MCP Server (`atlantis-mcp`)

**Atlantis MCP** (`src/mcp/Atlantis.Mcp/`, Specs 0070 & 0071, [ADR-0138](https://github.com/slmao/Atlantis/blob/main/docs/adr/0138-agent-tool-layer-host.md)) is a managed **.NET 10** Model Context Protocol (MCP) stdio server that lets AI agents inspect scenes, edit authoring documents, manage project assets, capture rendered PNG images, and control a running `atlantis_runtime`.

Like `Atlantis Editor App`, Atlantis MCP adds **zero native code, zero wire extensions, and zero agent-only backdoors**: it is a thin stdio client over `Atlantis.Gameplay.Remote` (`atlantis.remote/1`) with a single pinned NuGet dependency (the official `ModelContextProtocol` C# SDK).

---

## 1. Building & Running

### Build with CMake

Enable `-DATLANTIS_BUILD_MCP=ON` (requires .NET `10.0.1xx` SDK):

```powershell
cmake -S . -B build-mcp -DATLANTIS_BUILD_MCP=ON
cmake --build build-mcp --config Release
```

Output assembly: `build-mcp\csharp\Release\Atlantis.Mcp\Atlantis.Mcp.dll`.

### Launch Workflow (One Process = One Runtime Session)

1. **Start `atlantis_runtime` with `--listen`**:
   ```powershell
   .\build-mcp\src\runtime\Release\atlantis_runtime.exe `
     --scene integrated_showcase_demo `
     --listen 0 `
     --session-file D:\temp\atlantis.session.json
   ```
   *(Pass `--project-assets`, `--allow-scene-save-as`, `--allow-prefab-registration`, or `--render-path deferred` as needed.)*

2. **Point your MCP client at `Atlantis.Mcp.dll` over stdio**:
   - Session discovery mirrors the CLI: `--session <path>`, else `ATLANTIS_SESSION`, else `./.atlantis/runtime.session.json`.
   - `stdout` is strictly reserved for MCP JSON-RPC frames; all server warnings/errors log to `stderr`.
   - `atlantis-mcp` opens no listening socket of its own and exits automatically when stdin closes or when the attached Runtime session terminates (verified every 5 seconds via `control.status`).

### Example MCP Client Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "atlantis": {
      "command": "dotnet",
      "args": [
        "D:/Atlantis/build-mcp/csharp/Release/Atlantis.Mcp/Atlantis.Mcp.dll",
        "--session",
        "D:/temp/atlantis.session.json"
      ]
    }
  }
}
```

---

## 2. Tool Surface Architecture

Atlantis MCP exposes a **closed, schema-validated tool catalog** organized into three tiers (`ToolRegistry`):

1. **Exact Tier (`Mappings`)**: 1-to-1 mappings onto `atlantis.remote/1` methods (`world.*`, `authoring.*`, `assets.*`, `control.*`), preserving wire values, in-band `{"ok":...}` / `{"err":...}` results, and deferred failure semantics verbatim.
2. **Composed Tier (`ConvenienceMappings`)**: Ergonomic single-transaction authoring helpers (`create_node`, `destroy_node`, `set_properties`, `add_component`, `remove_component`, `set_parent`, `set_active_camera`) that compile directly to one `authoring.submitTransaction` call and return its wire ticket.
3. **Event Tier (`EventMappings`)**: Upon startup, `atlantis-mcp` opens two unrestricted subscriptions (`connection.subscribe` and `authoring.subscribe`) exposed as `world.drain_events` and `authoring.drain_events`.

> **Protocol Compatibility**: `ToolRegistry.ForProtocol` automatically wraps non-object structured results into `{"result": ...}` for MCP protocol versions older than `2026-07-28`, while keeping the original Atlantis JSON text, error flag, and PNG image content intact.

---

## 3. Complete Tool Catalog

### Runtime World Tools (Disposable Live Tweaks)

| Tool | Wire Method | Summary |
|---|---|---|
| `world.schema` | `connection.schema` | Read Runtime World schema types, fields, IDs, and constants. |
| `world.list_entities` | `connection.listEntities` | List live entity GUIDs sorted ascending. |
| `world.get_property` | `connection.getProperty` | Read one property by wire address. |
| `world.submit_transaction` | `connection.submitTransaction` | Submit an atomic Runtime command list; returns ticket. |
| `world.drain_failures` | `connection.drainFailures` | Return and clear deferred Runtime command failures. |
| `world.drain_events` | `connection.drainEvents` | Return and clear Runtime World events (does not drain failures). |

### Authoring Document Tools (Persistent Scene Editing)

| Tool | Wire Method / Type | Summary |
|---|---|---|
| `authoring.schema` | `authoring.schema` | Read scene authoring schema types, fields, IDs, and target asset constraints. |
| `authoring.open` | `authoring.open` | Open or reopen the running scene's authoring source document. |
| `authoring.document` / `authoring.document_state` | `authoring.document` / `documentState` | Read document identity, revision, persistence, environment, and source info. |
| `authoring.list_nodes` / `authoring.get_property` / `authoring.active_camera` | `authoring.*` | Inspect document nodes (in order), property values, and active camera. |
| `authoring.submit_transaction` | `authoring.submitTransaction` | Submit an atomic authoring command list; returns wire ticket. |
| `authoring.drain_failures` | `authoring.drainFailures` | Return and clear all outstanding authoring command failures in order. |
| `authoring.drain_events` | `authoring.drainEvents` | Return and clear document events (including `Applied` and sibling moves). |
| `authoring.apply_tracked` / `authoring.apply_status` | `authoring.applyTracked` / `applyStatus` | Snapshot and queue a tracked Runtime scene reload, and poll terminal outcome (`Applied`, failed, or superseded). *(Legacy `authoring.apply` is also exposed.)* |
| `authoring.save` / `authoring.save_if_current` / `authoring.reopen_if_current` | `authoring.*` | Save or reopen a hand-authored source (with optional revision guard). |
| `authoring.save_as` / `authoring.create_scene` | `authoring.saveAs` / `createScene` | Save a named copy or create a new camera-only scene file. |
| `authoring.create_prefab` / `update_prefab` / `sync_prefab` / `replay_prefab` | `authoring.*Prefab` | Register, update, synchronize/instantiate, and replay static Prefabs. |
| `authoring.recovery_status` / `restore_recovery` / `discard_recovery` | `authoring.*Recovery` | Inspect, restore, or discard pending crash-recovery snapshots. |

### Composed Authoring Helpers (Single-Transaction Shorthands)

| Tool | Behavior |
|---|---|
| `create_node` | Mints a GUID, inserts a node at `position` with given `components` (`Transform` implicit). Read `NodeCreated` via `authoring.drain_events` for the minted GUID. |
| `destroy_node` | Destroys a document node by GUID. |
| `set_properties` | Sets ordered `(address, value)` properties in one transaction. |
| `add_component` / `remove_component` | Adds or removes a schema component on a document node. |
| `set_parent` | Sets a node's parent GUID (or `null` for root). |
| `set_active_camera` | Sets the document's active camera node GUID (or `null`). |

### Runtime Control, Viewport, Playtest & Diagnostic Captures

| Tool | Summary |
|---|---|
| `control.status` / `control.pause` / `control.resume` | Read status (`paused`, `frame`, `scene`, `sceneGeneration`) and pause/resume frame execution. |
| `control.step` | Advance `N` frames and optionally return a PNG capture (both path and MCP PNG image content) with optional `withOverlay`. |
| `control.set_viewport_camera` / `control.viewport_navigation` | Override/clear the client viewport camera or query active camera + entity world bounds. |
| `control.set_viewport_overlay` | Publish or clear selection outlines and 3D primitive overlay groups. |
| `control.raycast` / `control.pick_alignment_faces` | Cast world rays against pick geometry or query rectangular alignment faces. |
| `control.viewport_visibility` / `set_viewport_visibility` / `pick_viewport` / `pick_viewport_rectangle` | Manage hosted visibility/lock/isolation policies and visibility-aware ray/marquee picks. |
| `control.playtest_view` | Begin, query, move, or end a temporary hosted play view on this persistent session. |
| `control.pick_material_binding` / `pick_glass_material_binding` | Locate explicit opaque or foreground glass material bindings at a pixel/ray. |
| `control.capture_render_look` / `capture_directional_shadow_diagnostic` / `capture_material_diagnostic` / `capture_glass_diagnostic` / `capture_metallic_environment_diagnostic` / `capture_normal_roughness_diagnostic` | Capture multi-image look comparisons and shader/material/shadow diagnostic PNGs. |
| `control.diagnostics` | Read runtime diagnostics ring after a sequence number. |

### Assets & Managed Asset Jobs

| Tool Group | Tools |
|---|---|
| **Catalog & Inspection** | `assets.list`, `assets.get`, `assets.content_metrics`, `assets.static_group`, `assets.prefab`, `assets.prefab_revision`, `assets.scan_project`, `assets.project_scan_status` |
| **Read-Only Previews (PNG)** | `assets.preview_mesh`, `assets.preview_mesh_material`, `assets.preview_material_draft*` (base, maps, metallic-roughness, occlusion, combined maps) |
| **Material Recipes** | `assets.material_read*`, `assets.material_save*`, `assets.material_status` |
| **Inbox Imports** | `assets.import`, `assets.import_status`, `assets.texture_import`, `assets.normal_map_import`, `assets.metallic_roughness_import`, `assets.occlusion_import` (and matching `*_status` tools) |
| **Catalog Lifecycle & Rebuilds** | `assets.rename_texture`, `assets.move_texture`, `assets.check_texture_removal`, `assets.texture_removal_check_status`, `assets.remove_texture`, `assets.static_group_reimport_review`, `assets.commit_static_group_reimport`, `assets.rebuild`, `assets.rebuild_status` |

---

## 4. Mandatory Agent Operating Rules

When driving Atlantis through MCP, follow these invariant rules built into the tool descriptions:

1. **Ticket ≠ Success**: Submitting a transaction (`authoring.submit_transaction`, `set_properties`, `create_node`, etc.) returns a wire ticket immediately; validation refusals arrive asynchronously. **Always call `authoring.drain_failures` and check your ticket before calling `authoring.apply_tracked`.**
2. **Use Tracked Apply, Not Legacy Apply**: Call `authoring.apply_tracked` to receive an apply receipt ID, then poll `authoring.apply_status` with that ID until it reaches a terminal state (`Applied`, failed, or superseded). Calling `authoring.apply_status` with no ID returns the global newest request, never proof of a lost caller receipt.
3. **Paused Runtime Holds Apply**: If `control.status` shows `paused: true`, an apply waits until the next `control.step` or `control.resume`.
4. **Runtime World vs. Authoring Separation**: `world.submit_transaction` makes disposable runtime tweaks; persistent scene changes belong to `authoring.*` followed by explicit `authoring.apply_tracked` and `authoring.save_if_current`.
5. **Asset Rebuilds Require Restart**: Managed asset imports, material saves, and rebuild jobs write durable build artifacts; the running Runtime projection remains independent until an explicit local Runtime restart.

---

## 5. Testing Atlantis MCP

```powershell
# GPU-free MCP unit + package-policy tests
ctest --test-dir build-mcp -C Release -L mcp -LE gpu --output-on-failure

# Full live stdio MCP integration against real atlantis_runtime (requires Vulkan GPU)
ctest --test-dir build-mcp -C Release -L mcp --output-on-failure
```
