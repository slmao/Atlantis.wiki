# Testing, Profiling & Performance

Verification in Atlantis is layered and explicit: fast GPU-independent tests catch architecture, schema, and codec regressions; fatal Vulkan Validation Layers guard every GPU call; headless PNG goldens catch visual regressions; and a repeatable hardware-profiled Performance Contract catches frame-path regressions.

---

## 1. Test Suites & CTest Labels

Atlantis uses **Catch2 v3** for native tests and dedicated managed runners for C#, Editor App, and MCP tests. Always pass explicit CTest label filters rather than a bare `ctest`:

| Command | What It Runs | Requirements |
|---|---|---|
| `ctest --test-dir build -C Debug -LE gpu --output-on-failure` | All GPU-independent unit, boundary, schema, codec, authoring, CLI, and tool tests (excluding `gpu`-labeled suites). | None (CPU only; Windows smoke tests create a lightweight Win32 window). |
| `ctest --test-dir build -C Debug -L gpu --output-on-failure` | Vulkan presentation, frame execution, headless rendering, image regression goldens, live two-process CLI/Remote/SDK/Editor/MCP GPU integration tests. | Vulkan-capable Windows GPU; `tests/image_regression/current_environment.sidecar.txt` populated for golden checks. |
| `ctest --test-dir build-editor -C Release -L editor_app --output-on-failure` | Editor App package policy, C# model conformance vectors, headless smoke, and live default/Bistro integration. | Built with `-DATLANTIS_BUILD_EDITOR_APP=ON`. |
| `ctest --test-dir build-mcp -C Release -L mcp --output-on-failure` | MCP tool mappings, composition, events, captures, package policy, and live stdio integration. | Built with `-DATLANTIS_BUILD_MCP=ON`. |

### Module Boundary & Staleness Guards

Several automated tests enforce architectural invariants on every run:
- **Include-Scanning Boundary Tests**: Verify `AssetSystem`, `World`, `CLI`, `Authoring`, `Remote`, `Editor`, and `Gameplay SDK` never include forbidden module or OS headers.
- **Codegen & Conformance Staleness Tests**: Fail if `worldSchema()` / `assetSystemSchema()` diverge from committed `generated/world.h` or `Generated/World.g.cs`, or if C++ and C# `atlantis.remote/1` codecs diverge from `codec_vectors.jsonl`.
- **NuGet Package Policy Tests**: Enforce zero NuGet packages in `Atlantis.Gameplay`, and strictly pinned allow-lists + locked restore in `src/editor_app/` and `src/mcp/`.

---

## 2. Vulkan Validation Layers (Fatal Policy)

- Validation Layers are **always enabled** in debug builds and on all GPU-touching tests.
- Any validation **WARNING** or **ERROR** aborts the process (`src/vulkan_backend/src/validation.cpp`) — a clean exit is itself the validation-clean proof.
- No PR merges with validation warnings or errors on any GPU path.

---

## 3. Headless Image Regression Testing

Implemented in [Spec 0011](https://github.com/slmao/Atlantis/blob/main/docs/specs/0011-image-regression-testing-foundation.md) (`tests/image_regression/`):

- Renders scenes headlessly through the shared `OffscreenTarget` → `RenderTarget` → `Renderer` stack (no swapchain/window) and compares readback pixels against committed PNG goldens.
- **Reference Environment**: AMD Radeon RX 7900 XT Windows desktop (one golden set; no per-vendor golden forks). Copy `tests/image_regression/current_environment.sidecar.txt.example` to `current_environment.sidecar.txt` (git-ignored) before running locally.
- **Golden Regeneration Governance** ([ADR-0042](https://github.com/slmao/Atlantis/blob/main/docs/adr/0042-image-regression-testing-comparison-methodology-and-test-ownership-boundary.md)): Goldens are regenerated only via the standalone, non-CTest `golden_generator` tool against a clean tree, reviewed by a human, and explicitly categorized in the PR (intentional rendering change, reference-environment change, or approved rebaseline).

---

## 4. Profiling, RenderDoc Markers & Tracy 0.14.1

Operator guide: [`docs/process/profiling.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/profiling.md).

### Build Switches

```powershell
# Profiling build with Tracy 0.14.1 enabled (live visualization)
cmake -S . -B build-prof -DATLANTIS_PROFILING=ON
cmake --build build-prof --config Release

# Profiling build WITHOUT Tracy (required for Performance Contract --gate)
cmake -S . -B build-prof -DATLANTIS_PROFILING=ON -DATLANTIS_PROFILING_TRACY=OFF
cmake --build build-prof --config Release
```

- **Instrumentation Macros (`atlantis/profile.h`)**: `ATL_PROFILE_FRAME()`, `ATL_PROFILE_SCOPE(name)`, `ATL_PROFILE_SCOPE_DYNAMIC(view)`, `ATL_PROFILE_GPU_SCOPE(cmd, name)`, `ATL_PROFILE_VALUE` / `ATL_PROFILE_ADD`. When `ATLANTIS_PROFILING=OFF`, every macro expands to `((void)0)` without evaluating arguments — never place side effects inside a macro argument.
- **RenderDoc GPU Markers (`ATLANTIS_GPU_MARKERS`, default `ON` on Windows)**: Names Vulkan objects and labels every RenderGraph pass via `VK_EXT_debug_utils`, independent of profiling.
- **RenderDoc In-Application Frame Capture (Spec 0192 / [ADR 0233](https://github.com/slmao/Atlantis/blob/main/docs/adr/0233-runtime-renderdoc-capture-control-and-boundary.md))**: `atlantis_runtime` includes an executable-private, zero-link Windows RenderDoc bridge (`src/runtime/renderdoc_capture.*`, never linked into `atlantis_runtime_host` and adding zero RHI/Vulkan Backend coupling). When `atlantis_runtime` runs with `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` (on demand from the Windows Editor viewport button, via `Atlantis.Editor --renderdoc`, or manually for CLI), it resolves `renderdoc.dll` dynamically via `GetModuleHandleW` + `RENDERDOC_GetAPI`, suppresses RenderDoc's in-viewport HUD (`MaskOverlayBits(0, 0)`), and exposes frame-parked single-frame capture via `control.captureRenderDoc` / `atlantis runtime capture-renderdoc` (defaulting to clean scene output without viewport overlays). Normal runs and `--gate` benchmarks do not load `renderdoc.dll` and pay zero overhead.
- **Tracy 0.14.1**: Pinned client release fetched only when `ATLANTIS_PROFILING=ON` and `ATLANTIS_PROFILING_TRACY=ON`, loopback-only; connect with the matching **Tracy 0.14.1** viewer while running `atlantis_runtime --scene bistro`.

### Running a Standalone Benchmark (`--benchmark`)

Always measure in **Release**:

```powershell
.\build-prof\src\runtime\Release\atlantis_runtime.exe `
  --benchmark bistro --warmup 120 --frames 300 --resolution 1920x1080 --json
```

Supports `--variant baseline|no-point-lights|no-fog|no-bloom`, `--render-path forward|deferred`, `--output <path>`, `--baseline <path>`, `--series`, `--gpu-timing=on|off`, `--warmup-seconds <s>`, and `--pin-process on|off`. Outputs an `atlantis.benchmark/1` JSON document with `avg`, `p50`, `p95`, `p99`, `min`, `max` for `frame_ms`, `cpu_active_ms`, `gpu_busy_ms`, `wait_previous_gpu_ms`, per-zone/pass timings, and deterministic counters (`draw_calls`, `descriptor_writes`, etc.).

---

## 5. Performance Contract & Regression Gate (`--gate`)

Operator guide: [`docs/process/performance-contract.md`](https://github.com/slmao/Atlantis/blob/main/docs/process/performance-contract.md) (Spec 0060 / ADR-0118 & ADR-0119).

### Checking Applicability for a PR

Check whether a branch touches the frame path ([`tests/performance/applicability.txt`](https://github.com/slmao/Atlantis/blob/main/tests/performance/applicability.txt)):

```powershell
git diff --name-only origin/main... | .\build-prof\src\runtime\Release\atlantis_runtime.exe --gate --applies
```

### Running the Gate

Build in **Release** with **`ATLANTIS_PROFILING=ON` and `ATLANTIS_PROFILING_TRACY=OFF`** from a clean checkout, on **mains power** (battery power exits `3`), and run:

```powershell
.\build-prof\src\runtime\Release\atlantis_runtime.exe --gate --json
```

The gate waits for machine idle, runs a 60 s preheat followed by five independent, CPU-pinned `--benchmark` child processes (pinned to one fixed logical processor with power throttling disabled and high priority), and compares against the hardware-profile baseline under `tests/performance/baselines/<profile>/`.

### Gate Verdicts & Exit Codes

| Exit Code | `verdict` | Meaning |
|---|---|---|
| `0` | `pass` | No gated metric regressed beyond tolerance (counters must never grow; CPU/GPU compared against baseline noise band in `tests/performance/gate_policy.json`). |
| `4` | `fail` | One or more gated metrics regressed (`summary.regressed` lists each culprit). |
| `5` | `incomparable` | No matching baseline for this hardware/driver/scene/build/pinning configuration (not a pass). |
| `5` | `inconclusive` | Machine noise exceeded baseline dispersion or the GPU canary (`--canary`) detected a shifted GPU clock/power state. |
| `1` / `2` / `3` | — | Usage/policy error (`1`), benchmark child crash/timeout (`2`), or unsupported build / battery power / absent scene (`3`). |

> **Baseline Governance**: Committed baselines under `tests/performance/baselines/` are updated only via a dedicated, human-reviewed PR (`--gate --record --record-to <dir> --reason-category <1-4> --reason "<why>"`). Policy bounds in `gate_policy.json` are never relaxed to force a gate to pass.
