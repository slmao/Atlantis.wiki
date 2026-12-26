# Runtime & CLI Reference

Atlantis provides five focused command-line tools across 3D runtime control, standalone C# game packaging, declarative UI validation, and headless animation automation:

```mermaid
flowchart LR
    RT["atlantis_runtime<br/>(Vulkan Engine · --listen · --benchmark · --gate)"]
    CLI["atlantis<br/>(3D Remote CLI · --json · repl)"] -- "atlantis.remote/1" --> RT
    Proj["atlantis_project<br/>(create · build · run · test · check · publish)"] --> UiCli["Atlantis.Ui.Cli<br/>(check-project · build-package · benchmark · loopback UI)"]
    Proj --> AnimCli["Atlantis.Animation.Cli<br/>(validate · compile · package · compare · 4-tier verify · release-check)"]
    UiCli -. "atlantis.ui_authoring/1" .-> Studio["Atlantis.Editor --ui"]
    AnimCli -. "atlantis.anim.authoring/1" .-> AnimEd["AnimationEditorWindow"]
```

---

## 1. `atlantis_runtime` Reference

```text
atlantis_runtime [--scene <name>] [--render-path forward|deferred]
                 [--exec <script|->] [--listen <port> [--session-file <path>]]
                 [--editor] [--parent-window <handle>] [--no-pick-geometry]
                 [--catalog <path> --scene-guid <guid> [--catalog-source <p> --assets-root <d>]]
                 [--asset-build-profile <file> [--asset-generation <guid>]]
                 [--allow-scene-save-as] [--allow-prefab-registration] [--project-assets]
                 [--present-mode fifo|mailbox|immediate]

atlantis_runtime --list-scenes | --help
atlantis_runtime --benchmark <scene> [--render-path forward|deferred] [--warmup <n>] [--frames <n>]
                 [--resolution <W>x<H>] [--variant <v>] [--json] [--output <path>] [--baseline <path>]
                 [--series] [--gpu-timing=on|off] [--warmup-seconds <s>] [--pin-process on|off]
atlantis_runtime --gate [--applies] [--record --record-to <dir> --reason-category <1-4> --reason <text>] [options]
atlantis_runtime --canary [--output <path>] [--json] [--pin-process on|off]
```

<details>
<summary><strong>Click to expand: Key <code>atlantis_runtime</code> Flags</strong></summary>

| Flag | Description |
|---|---|
| `--scene <name>` | Built-in scene (`integrated_showcase_demo` default, `ibl_material_demo`, `pbr_normal_map_demo`, `pbr_materials_showcase`, `bistro`, `saved_scene`). |
| `--render-path forward\|deferred` | Forward (default) or opt-in Windows Deferred lighting (scene & benchmark modes). |
| `--present-mode fifo\|mailbox\|immediate` | Configurable swapchain present mode with deterministic fallback (Spec 0243). |
| `--listen <port>` `[--session-file <path>]` | Loopback-only TCP server (`127.0.0.1:<port>`, `0` = ephemeral) speaking `atlantis.remote/1` and writing `./.atlantis/runtime.session.json`. |
| `--exec <script\|->` / `--editor` / `--parent-window <HWND>` | In-process CLI script runner, frozen ImGui debug UI, or Win32 `WS_CHILD` Editor embed. |
| `--catalog <path> --scene-guid <guid>` | Launches an external cooked catalog directly without recompiling (Spec 0194). |
| `--project-assets` / `--allow-scene-save-as` / `--allow-prefab-registration` | Opt-in workspace authoring capabilities. |

</details>

---

## 2. `atlantis` Standalone 3D CLI

```text
atlantis [--json] [--diagnostics=json] [--session <path>] <command>
atlantis repl    # Persistent TCP session (required for playtest, overlays & viewport cameras)
```

- **Session Discovery:** `--session <path>` → `ATLANTIS_SESSION` → `./.atlantis/runtime.session.json`.
- **Exit Codes:** `0` ok · `1` boundary refusal · `2` usage/parse error · `3` connection/session error · `4` runtime execution error.
- **JSON Envelope (`--json`):** `{"atlantis":"1","command":"...","ok":true,"result":{...},"diagnostics":[]}` (`--diagnostics=json` streams structured errors to stderr).

<details>
<summary><strong>Click to expand: World, Entity &amp; Schema Commands</strong></summary>

| Command | Description |
|---|---|
| `schema list` / `schema inspect <Type>` | Inspect live Runtime World schema types, fields, enums, and writability. |
| `world list` / `world inspect` | List entities or inspect full Runtime World state. |
| `entity list [--with <Type>]... [--where <Type>.<field>=<val>]...` | Filter live entities by components and values. |
| `entity inspect\|create\|destroy <guid>` | Inspect, spawn, or destroy Runtime entities. |
| `component add\|remove <guid> <Type>` | Add or remove Runtime components. |
| `property get\|set <guid> <Type>.<field> [<val>]` | Read or mutate Runtime properties (takes effect next frame). |
| `tx <file\|->` | Submit an atomic Runtime World transaction. |

</details>

<details>
<summary><strong>Click to expand: Runtime Control, Viewport, Playtest &amp; Diagnostic Commands</strong></summary>

| Command | Description |
|---|---|
| `runtime pause` / `resume` / `step [--frames <n>] [--capture [<path>] [--with-overlay]]` | Control execution and capture offscreen PNGs. |
| `runtime capture-renderdoc [--output <prefix>] [--title <text>] [--with-overlay]` | Capture one Vulkan `.rdc` frame when RenderDoc is attached (Spec 0192). |
| `runtime camera set\|clear\|navigation` / `runtime overlay set\|select\|clear` | Override viewport camera, query bounds, or publish selection/3D primitive overlays. |
| `runtime raycast` / `alignment faces` / `visibility status\|set\|clear\|pick\|rectangle` | Raycast picking, surface alignment faces, and visibility-aware picks. |
| `runtime playtest status\|begin\|pose\|end` | Drive a hosted playtest view (use inside `atlantis repl`). |
| `runtime capture-look` / `capture-*-diagnostic` / `material-binding` | Look comparisons and shadow/material/glass/normal-roughness/metallic diagnostics. |

</details>

<details>
<summary><strong>Click to expand: Authoring Document (<code>scene</code>) &amp; Asset (<code>asset</code> / <code>assets</code>) Commands</strong></summary>

| Command | Description |
|---|---|
| `scene open` / `schema` / `document-state` / `nodes` / `get` / `set` / `name` / `camera` | Open and inspect/edit the authoring document. |
| `scene create\|destroy\|add\|remove\|parent\|environment\|tx` | Structural authoring edits and guarded atomic transactions. |
| `scene apply` / `apply-status [id]` / `save` / `save-if-current` / `reopen-if-current` / `save-as` | Tracked Runtime reload, optimistic-guarded save, and Save As. |
| `scene create-prefab\|prefab-update\|prefab-sync\|prefab-replay` / `recovery-*` | Static Prefab lifecycle and crash-recovery management. |
| `asset list\|get\|static-group\|prefab\|scan-project\|preview\|preview-material` | Read-only cooked catalog queries and PNG previews. |
| `assets import\|*-import\|material-read*\|material-save*\|preview-material-draft*\|rebuild*` | Managed inbox imports, PBR recipes, texture lifecycle, reimport reviews, and rebuilds. |

</details>

---

## 3. Standalone Project, UI & Animation CLIs (`atlantis_project`, `Atlantis.Ui.Cli` & `Atlantis.Animation.Cli`)

- **`atlantis_project`** (`src/tools/project_cli/`): CMake-free game lifecycle CLI — `create`, `build`, `run`, `test` (`--profile-json`, `--trace-json`, `--fail-on-assertion`), `check [--impact]`, `import-gltf [--reimport]`, and `publish [--target windows|android]` with incremental asset/UI/animation stamp caching, sibling `*.anim.gltf` auto-append cooking, `sdk.tools.animTool` package validation, and authoring-binary isolation enforcement (Specs 0305, 0315).
- **`Atlantis.Ui.Cli`** (`sdk/dotnet/ui_tool/`): Offline UI validation & packaging (`check-project`, `build-package`), headless preview/layout/repair (`preview-diff`, `query-layout`, `validate-repair` with `--file-digest` CAS), paired M10 efficiency/cost benchmarking (`benchmark --repo <dir> [--out <json>]`), and live loopback commits to a running Studio UI Editor. See [UI System](UI-System).
- **`Atlantis.Animation.Cli`** (`src/csharp/Atlantis.Animation.Cli/`, zero NuGet): Headless animation authoring and CI automation — `describe`, `validate`, `compile`, `package` (`atlantis.anim_package/1` + `atlantis.anim_dependencies/1`), `simulate`, `compare` (clip-metadata-aware A/B diff), `commit`, 4-tier `batch-verify` (`--tier logic|replay|asset-pose|isolated`, `--cooked-dir`, `--allow-unmeasured-pose`), and `release-check --isolated-package` emitting version-matched `atlantis.anim_verification_report/1` jump reports (supports standalone `--dir` and live Editor `--session`). See [Animation System](Animation-System).

---

## 4. End-to-End Automation Recipe (PowerShell)

```powershell
# 1. Start Runtime with loopback listening
Start-Process .\build\src\runtime\Release\atlantis_runtime.exe -ArgumentList "--scene", "integrated_showcase_demo", "--listen", "0"

# 2. Discover schema & list all lights
.\build\src\cli\Release\atlantis.exe schema inspect Light
.\build\src\cli\Release\atlantis.exe entity list --with Light --json

# 3. Pause, brighten directional light, step 1 frame with PNG capture, resume
.\build\src\cli\Release\atlantis.exe runtime pause
.\build\src\cli\Release\atlantis.exe property set 0b2c1db2-43ab-4eb1-af89-1a9ae5ef89ea Light.intensity 6
.\build\src\cli\Release\atlantis.exe runtime step --frames 1 --capture .\brightened.png --json
.\build\src\cli\Release\atlantis.exe runtime resume
```
