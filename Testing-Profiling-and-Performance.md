# Testing, Profiling & Performance

Verification in Atlantis is layered and non-optional: fast CPU boundary/unit suites, fatal Vulkan Validation Layers on every GPU run, deterministic headless PNG goldens, Release `0 B` allocation benchmarks, and a CPU-pinned Performance Regression Gate (`--gate`).

```mermaid
flowchart TB
    L4["4. Hardware-Profiled Performance Gate (--gate + Release 0 B Benchmarks)"]
    L3["3. Live Vulkan GPU, Headless PNG Goldens & Zero-SDK Standalone Replay (VVL=0)"]
    L2["2. Out-of-Process Integration: Editor App, Studio UI Drag, CLI & MCP stdio"]
    L1["1. Fast CPU Unit, Schema, Codec, UI Core/Authoring & Boundary/NuGet Policy Suites"]
    L1 --> L2 --> L3 --> L4
```

---

## 1. CTest Suites & Automated Guards

Always pass explicit CTest label or regex filters rather than a bare `ctest`:

| Command | Scope | Requirements |
|---|---|---|
| `ctest --test-dir build -C Debug -LE gpu --output-on-failure` | All CPU-only unit, boundary, schema, codec, UI (`csharp: ui-*`), authoring, CLI, and tool tests. | CPU only. |
| `ctest --test-dir build -C Debug -L gpu --output-on-failure` | Vulkan frame execution, headless PNG goldens, GPU instancing/skinning, live `live-ui-batches`, `ruins-adventure-live`, `timed-racing-live`, and 2-process Remote/Editor/MCP tests. | Vulkan Windows GPU (`VVL = 0` fatal). |
| `ctest --test-dir build -C Debug -R "^(csharp: rules\|csharp: ui-\|csharp: engine (ui-\|live-ui-batches\|ruins-adventure\|timed-racing))"` | Focused **UI System** gate (`M1–M10R`: rules, `ui-*` core/authoring/M7–M10R suites, `RpgInventory` M9, headless + live Vulkan GPU suites). | Vulkan GPU for the 3 live suites. |
| `ctest --test-dir build -C Release -R "^(runtime_capi\|csharp: rules\|csharp: anim\|csharp: engine (animation-headless\|anim-\|live-anim\|ruins-adventure))"` | Focused **Animation V1 + V1.1** gate (`Specs 0271–0315`: C ABI `v1.14–v1.23`, authoring/CLI/4-tier `batch-verify`/`release-check`, `0 B/tick` & `(SourceGuid, ClipId)` determinism, live Vulkan skinning/crowd/capture & real skinned `RuinsAdventure` dual-character/socket/VFX replay; pair with `atlantis_runtime_tests "[animation]"` and `atlantis_runtime_gpu_tests "[animation]"`). | Vulkan GPU (`VVL = 0` fatal). |
| `ctest --test-dir build-editor -C Release -L editor_app --output-on-failure` | Editor package policy, `UiEditorTests` (`M3–M10`) & camera conformance, headless `--smoke`/`--ui-smoke`, and live scene integration. | `-DATLANTIS_BUILD_EDITOR_APP=ON`. |
| `ctest --test-dir build-mcp -C Release -L mcp --output-on-failure` | MCP 3D tool mappings, UI authoring tools (`M5–M10` closed 9-tool tier), package policy, and live stdio integration. | `-DATLANTIS_BUILD_MCP=ON`. |

### Enforced Invariant Tests

- **Include-Scanning Boundaries**: Verifies `AssetSystem`, `World`, `Renderer`, `CLI`, `Authoring`, `Remote`, `Editor`, and `Gameplay SDK` never include forbidden module or OS headers.
- **Codegen, Codec & C# Rules (`csharp: rules`)**: Verifies committed C++/C# generated headers and `codec_vectors.jsonl` stay fresh, enforces **zero NuGet** & quarantined interop in `src/csharp/`, `eol=lf`, and locked package allow-lists in `src/editor_app/` and `src/mcp/`.
- **Fatal Vulkan Validation Layers**: Enabled on every debug build and GPU test; any validation **WARNING** or **ERROR** aborts the process (`src/vulkan_backend/src/validation.cpp`).

---

## 2. Headless Image Regression & Release Allocation Benchmarks

- **Headless PNG Goldens (`tests/image_regression/`, Spec 0011)**: Renders through the shared `OffscreenTarget → RenderTarget → Renderer` stack against committed reference goldens (AMD Radeon RX 7900 XT Windows baseline; copy `current_environment.sidecar.txt.example` → `current_environment.sidecar.txt`). Goldens regenerate only via standalone `golden_generator` with explicit human PR review ([ADR-0042](https://github.com/slmao/Atlantis/blob/main/docs/adr/0042-image-regression-testing-comparison-methodology-and-test-ownership-boundary.md)).
- **Release `0 B` UI & Gameplay Benchmarks**:
  - **UI Zero-Alloc, `RpgInventory` & M10 Efficiency Benchmarks (Specs 0252, 0267, 0268)**: Release `Atlantis.Engine.Tests.dll` verifies **`0 B`** across 1,000 forced OFL `.afont` batch rebuilds (`ui-m7-runtime`), **`0 B/frame`** across 600 frames on 1,000-item `RpgInventory` (`poolCap = 36`, source vs `cooked/ui_package` replay parity), and 200-reload GPU `X-2` (`0` texture leaks); `Atlantis.Ui.Cli benchmark` emits `atlantis.ui_m10_benchmark/1` verifying `-50%` batch undos, `-69.1%` `ui.describe` payload, and `0 / 6` asset-protection violations.
  - **Animation `V1` + `V1.1` Zero-Alloc, Unified Pose Cache, Crowd GPU & Isolated Standalone Benchmarks (Specs 0271–0315)**: Release `anim-a6-release-acceptance` verifies **`0 B/tick`** steady-state managed allocation across **64 mixed animators**, 300-tick Playtest ring wrap, canonical V1 speed-ramp/wave/hit determinism (`<= 1e-4`), Human vs. Agent equivalence & selective undo, and 4-tier `batch-verify`/`release-check` (`LogicSimulation` / `PackageReplay` / `AssetPose` / `IsolatedPublish`); native `atlantis_runtime_tests "[animation]"` (`10,679` assertions) verifies **`64 × 13-part + 64` socketed props (`64` pose evals, `64` cache hits, `0 B` steady-state allocs in both `syncSocketAttachments()` and `prepareGpuPalette()`, `0.001 s`)**, world-move-only `0` evals, driven-part single-owner refusal, and **`1 / 64×13 / 1K crowd + 1 socketed hero`** (`0.004 s`); GPU tests verify `16 → 17 → 1 → 17` cache retention & 1,000-crowd coexistence (`Fatal VVL = 0`); cold-start `atlantis_project publish` outside-repo standalone **`RuinsAdventure.exe`** (`457` ticks, 2 skinned roots + 1 shared part + 1 socketed prop + 6 mobile-tier VFX) records `managedTickMs = 45.06 ms` (`0.099 ms/tick`), `gpuFrameP50 = 0.100 ms`, `gpuFrameP95 = 0.150 ms`, **`gcGen0/1/2 = 0`**, `0` leaked authoring binaries, and `Fatal VVL = 0` ([Animation System](Animation-System)).
  - **Gameplay Scale Stress & Profiling (Specs 0225, 0231, 0233)**: Deterministic `gameplay-bench` (1K–100K entities, 10K events/triggers, `0 B/tick` queries/EventBus), opt-in per-system `GameplayProfiler` (`atlantis.gameplay_profile/1`), and `IPlaytestTrace` (`atlantis.playtest_trace/1`).

---

## 3. Profiling, RenderDoc & Tracy 0.14.1

Operator guide: [`docs/process/profiling.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/profiling.md).

```powershell
# Live Tracy 0.14.1 profiling build
cmake -S . -B build-prof -DATLANTIS_PROFILING=ON && cmake --build build-prof --config Release

# Performance-gate build (Tracy OFF)
cmake -S . -B build-prof -DATLANTIS_PROFILING=ON -DATLANTIS_PROFILING_TRACY=OFF && cmake --build build-prof --config Release
```

- **`ATL_PROFILE_*` Macros**: Expand to `((void)0)` without evaluating arguments when `ATLANTIS_PROFILING=OFF`.
- **RenderDoc Markers & One-Click Capture (Spec 0192 / [ADR 0233](https://github.com/slmao/Atlantis/blob/main/docs/adr/0233-runtime-renderdoc-capture-control-and-boundary.md))**: `ATLANTIS_GPU_MARKERS` labels every Vulkan object and RenderGraph pass; `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` (zero overhead when off) enables frame-parked `.rdc` capture via `control.captureRenderDoc` and the Editor toolbar button.
- **Standalone `--benchmark` (Release)**: `atlantis_runtime --benchmark bistro --warmup 120 --frames 300 --resolution 1920x1080 --json` emits `atlantis.benchmark/1` (`avg/p50/p95/p99` CPU/GPU timings + deterministic draw/descriptor counters).

---

## 4. Performance Contract & Regression Gate (`--gate`)

Operator guide: [`docs/process/performance-contract.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/performance-contract.md) (Spec 0060).

```powershell
# 1. Check whether changed paths touch the gated frame path
git diff --name-only origin/main... | .\build-prof\src\runtime\Release\atlantis_runtime.exe --gate --applies

# 2. Run the full gate (Release, TRACY=OFF, clean checkout, mains power)
.\build-prof\src\runtime\Release\atlantis_runtime.exe --gate --json
```

The gate waits for idle, runs a 60 s preheat + 5 CPU-pinned `--benchmark` child processes, and validates against `tests/performance/baselines/<profile>/`:

| Exit Code | Verdict | Meaning |
|---|---|---|
| `0` | `pass` | Zero gated counter growth; CPU/GPU within `gate_policy.json` band. |
| `4` | `fail` | Regression detected (`summary.regressed` lists culprits). |
| `5` | `incomparable` / `inconclusive` | Missing matching baseline, excessive machine noise, or GPU canary clock shift (not a pass). |
| `1` / `2` / `3` | — | Usage/policy error (`1`), child crash/timeout (`2`), or battery power/unsupported build (`3`). |
