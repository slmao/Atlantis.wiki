# Runtime & CLI Reference

Atlantis ships two complementary native command-line executables:

1. **`atlantis_runtime`** (`src/runtime/`) — Runs the Vulkan engine, hosts scenes, executes `--exec` scripts, serves `atlantis.remote/1` clients (`--listen`), hosts the legacy in-process debug UI (`--editor`), and executes `--benchmark` / `--gate` / `--canary` performance workflows.
2. **`atlantis`** (`src/cli/`, CMake target `atlantis_cli_app`) — Standalone machine-operable CLI client that connects to any running `atlantis_runtime --listen` over loopback TCP (`atlantis.remote/1`) with human-readable or `--json` output, structured diagnostics, atomic transactions, and an interactive `repl`.

---

## 1. `atlantis_runtime` Reference

### Synopsis

```text
atlantis_runtime [--scene <name>] [--render-path forward|deferred]
                 [--exec <script|->]
                 [--listen <port> [--session-file <path>]]
                 [--editor]
                 [--parent-window <handle>] [--no-pick-geometry]
                 [--asset-build-profile <file> [--asset-generation <guid>]]
                 [--allow-scene-save-as] [--allow-prefab-registration] [--project-assets]

atlantis_runtime --list-scenes
atlantis_runtime --help

atlantis_runtime --benchmark <scene> [--render-path forward|deferred]
                 [--warmup <n>] [--frames <n>] [--resolution <W>x<H>]
                 [--variant <v>] [--json] [--output <path>] [--baseline <path>]
                 [--series] [--gpu-timing=on|off] [--warmup-seconds <s>] [--pin-process on|off]

atlantis_runtime --gate [options]
atlantis_runtime --gate --record --record-to <dir> --reason-category <1-4> --reason <text> [options]
atlantis_runtime --gate --applies [--applicability <file>]
atlantis_runtime --canary [--output <path>] [--json] [--pin-process on|off]
```

### Key Runtime Flags

| Flag | Description |
|---|---|
| `--scene <name>` | Scene to load: `integrated_showcase_demo` *(default)*, `ibl_material_demo`, `pbr_normal_map_demo`, `pbr_materials_showcase`, plus `bistro` (when fetched) and `saved_scene` (when built). |
| `--list-scenes` | Prints the whitelisted scenes compiled into this build and exits `0`. |
| `--render-path forward\|deferred` | Selects Forward (default) or opt-in Windows Deferred lighting (scene and benchmark modes). |
| `--listen <port>` | Opens loopback-only TCP server (`127.0.0.1:<port>`; `0` picks an ephemeral port) speaking `atlantis.remote/1` and retains pick geometry by default. |
| `--session-file <path>` | Writes the JSON discovery file here instead of `./.atlantis/runtime.session.json` (requires `--listen`). |
| `--exec <script\|->` | Runs an in-process CLI script (file path or `-` for stdin), executing one line per frame (mutually exclusive with `--editor`). |
| `--editor` | Launches the frozen in-process Dear ImGui debug editor (mutually exclusive with `--exec` and `--parent-window`). |
| `--parent-window <handle>` | Embeds Runtime as a Win32 `WS_CHILD` window under the given decimal `HWND` (used by `Atlantis.Editor`). |
| `--no-pick-geometry` | Disables CPU pick-geometry retention under `--listen` (`control.raycast` then returns `NoGeometry`). |
| `--project-assets`, `--allow-scene-save-as`, `--allow-prefab-registration`, `--asset-build-profile`, `--asset-generation` | Enables project asset scanning, scene Save As, Prefab registration, and managed rebuild profiles. |

---

## 2. `atlantis` Standalone CLI Reference

### Global Flags & Session Discovery

```text
atlantis [--json] [--diagnostics=json] [--session <path>] <command>
```

Session discovery order:
1. `--session <path>`
2. `ATLANTIS_SESSION` environment variable (if set and non-empty)
3. `./.atlantis/runtime.session.json` relative to the current working directory

### Exit Codes

| Exit Code | Meaning |
|---|---|
| `0` | Success (`ok: true`) |
| `1` | Command or transaction refused by the Runtime / Authoring / Asset boundary |
| `2` | CLI usage error or malformed text argument |
| `3` | Connection or session-file error (no attachable Runtime, bad token, wrong protocol) |
| `4` | Runtime execution error |

### Structured `--json` Output

Every command supports `--json`, emitting a single compact JSON envelope on stdout:

```json
{
  "atlantis": "1",
  "command": "world list",
  "ok": true,
  "result": { "...": "..." },
  "diagnostics": []
}
```

Pass `--diagnostics=json` to stream structured error and runtime diagnostic objects to stderr as JSON lines.

---

## 3. Command Groups

### Schema & Runtime World Inspection

| Command | Description |
|---|---|
| `schema list` | List all Runtime World component schema types. |
| `schema inspect <Type>` | Inspect fields, types, enum constants, and writability of a component type. |
| `world list` / `world inspect` | List entities or inspect full Runtime World state. |
| `entity list [--with <Type>]... [--where <Type>.<field>=<value>]...` | Filter live entities by component presence and field values (pipelined queries). |
| `entity inspect <guid>` | Inspect all components and property values of an entity. |
| `entity create [<guid>] [--component <Type>]...` | Create a Runtime World entity. |
| `entity destroy <guid>` | Destroy a Runtime World entity. |
| `component add <guid> <Type>` / `component remove <guid> <Type>` | Add or remove a component on a Runtime entity. |
| `property get <guid> <Type>.<field>` | Read a property (canonical text round-trips through `set`). |
| `property set <guid> <Type>.<field> <value...>` | Set a property on a Runtime entity (takes effect next frame). |
| `tx <file\|->` | Read write commands (one per line) and submit them as a single atomic Runtime World transaction. |

### Runtime Control, Viewport, Playtest & Diagnostics

| Command | Description |
|---|---|
| `runtime pause` / `runtime resume` | Pause or resume command application and pending scene reloads. |
| `runtime step [--frames <n>] [--capture [<path>] [--with-overlay]]` | Step `n` frames (default 1) and optionally write an offscreen PNG capture. |
| `runtime capture-renderdoc [--output <prefix>] [--title <text>] [--with-overlay]` | Capture one Vulkan frame to `.rdc` when Runtime was launched with RenderDoc attached (`ENABLE_VULKAN_RENDERDOC_CAPTURE=1`); suppresses Viewport overlays by default (`--with-overlay` includes them). |
| `runtime camera set --matrix <16 floats> --fov <rad> --near <n> --far <f>` / `clear` | Override or clear this client's viewport camera. |
| `runtime camera navigation [GUID ...]` | Read active scene camera + world bounds of target entities. |
| `runtime raycast --origin <x y z> --direction <x y z>` | Raycast against pick geometry and return nearest mesh hit. |
| `runtime alignment faces --origin <x y z> --direction <x y z> [<second ray>]` | Query checked rectangular first-hit faces for surface alignment. |
| `runtime overlay set <file\|->` / `select <guid>...` / `clear` | Set selection outline and 3D primitive overlays for this client. |
| `runtime visibility status \| set GEN REV [--hide GUID] [--lock GUID] [--keep GUID] \| clear GEN REV` | Inspect or replace hosted viewport visibility policy. |
| `runtime visibility pick ...` / `rectangle ...` | Perform visibility-aware ray or marquee rectangle picking. |
| `runtime playtest status \| begin \| pose \| end ...` | Drive a temporary hosted play view (keep the same `repl` connection across Play → Pose → Stop). |
| `runtime material-binding ...` / `pick-glass-material-binding <manifest>` | Resolve explicit opaque or foreground glass material bindings. |
| `runtime capture-look <manifest>` | Capture two complete render looks at a fixed camera without Apply. |
| `runtime capture-directional-shadow-diagnostic <manifest>` | Capture shading with and without directional shadows. |
| `runtime capture-material-diagnostic <manifest>` | Capture normal shading and isolated base color. |
| `runtime capture-glass-diagnostic <manifest>` | Capture normal shading and isolated Blend alpha. |
| `runtime capture-metallic-environment-diagnostic <manifest>` | Capture with/without environment specular + effective metallic. |
| `runtime capture-normal-roughness-diagnostic <manifest>` | Capture shading, world normal, and effective roughness. |

### Authoring Document (`scene`)

| Command | Description |
|---|---|
| `scene schema <Type>` | Inspect a scene authoring component type. |
| `scene open` | Open or reopen the running scene's authoring source document. |
| `scene document-state [--with-source-fingerprint]` | Read document ID, revision, persistence state, and optional source fingerprint. |
| `scene nodes` / `scene get <guid> <Type>.<field>` / `scene camera [<guid>\|none]` | Inspect document nodes, properties, and active camera. |
| `scene set <guid> <Type>.<field> <value...>` / `scene name <guid> <json-string>` | Edit properties or display names in the authoring document. |
| `scene create [<guid>] [--at <n>] [--component <Type>]...` / `scene destroy <guid>` | Create or destroy authoring nodes (`scene create <name>` creates a new camera-only scene file). |
| `scene add\|remove <guid> <Type>` / `scene parent <guid> <parent-guid>\|none` | Modify authoring components or reparent nodes. |
| `scene environment [<inherit\|asset-guid> <document-id> <revision>]` | Read or update the scene's environment IBL override. |
| `scene tx <file\|->` | Submit an atomic authoring transaction (supports `require-duplicate-revision`, `require-name-document`, `require-render-look-document` guards). |
| `scene apply` / `scene apply-status [id]` | Apply the authoring document to Runtime and query tracked reload status. |
| `scene save` / `scene save-if-current <doc-id> <rev>` / `scene reopen-if-current ...` | Save hand-authored source atomically (with optional optimistic concurrency guard). |
| `scene save-as <name>` | Save an independent hand-authored scene copy. |
| `scene create-prefab` / `prefab-update` / `prefab-sync` / `prefab-replay` | Author, update, synchronize, and replay static Prefabs. |
| `scene recovery-status [copy-id]` / `restore-recovery` / `discard-recovery` | Inspect, restore, or discard pending crash-recovery copies. |

### Cooked Assets & Managed Asset Operations (`asset` / `assets`)

| Command | Description |
|---|---|
| `asset list` / `asset get <asset-guid>` | Query the read-only cooked asset catalog and direct dependencies. |
| `asset static-group <scene-guid>` / `asset prefab <prefab-guid>` / `asset prefab-revision <guid>` | Inspect managed static glTF groups and frozen Prefabs. |
| `asset scan-project` / `asset project-scan-status <scan-id>` | Run and poll bounded project source scans. |
| `asset preview <mesh-guid>` / `asset preview-material <mesh-guid> <material-guid>` | Render read-only PNG mesh or mesh+material previews. |
| `assets import` / `texture-import` / `normal-map-import` / `metallic-roughness-import` / `occlusion-import` | Register inbox glTF/PNG sources and poll `*-status`. |
| `assets material-read*` / `material-save*` / `material-status` / `preview-material-draft*` | Read, save, poll, and preview opaque PBR material recipes (including map slots). |
| `assets rename-texture` / `move-texture` / `check-texture-removal` / `remove-texture` | Managed texture catalog lifecycle operations. |
| `assets static-group-reimport-review` / `commit` / `assets rebuild` / `rebuild-status` | Review structural glTF reimports and poll managed rebuild jobs. |

### Interactive Session

- `atlantis repl` — Runs one command per line from stdin on a single persistent TCP connection until `exit`, `quit`, or EOF (required for persistent state such as `runtime playtest`, client-owned overlays, and viewport cameras).

---

## 4. End-to-End Automation Recipe (PowerShell)

```powershell
# 1. Start the Runtime with loopback remote listening enabled
Start-Process .\build\src\runtime\Release\atlantis_runtime.exe `
  -ArgumentList "--scene", "integrated_showcase_demo", "--listen", "0"

# 2. Discover schema & list all light entities
.\build\src\cli\Release\atlantis.exe schema inspect Light
.\build\src\cli\Release\atlantis.exe entity list --with Light --json

# 3. Pause, brighten the directional light, step 1 frame, and capture a PNG
.\build\src\cli\Release\atlantis.exe runtime pause
.\build\src\cli\Release\atlantis.exe property set 0b2c1db2-43ab-4eb1-af89-1a9ae5ef89ea Light.intensity 6
.\build\src\cli\Release\atlantis.exe runtime step --frames 1 --capture .\brightened.png --json
.\build\src\cli\Release\atlantis.exe runtime resume
```
