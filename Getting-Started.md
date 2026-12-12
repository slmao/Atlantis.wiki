# Getting Started

This guide covers prerequisites, CMake configuration options, building and running the native Vulkan runtime on Windows, fetching the Amazon Bistro reference scene, building the optional .NET 10 **Windows Editor** and **MCP server**, and packaging the **Android** APK.

---

## 1. Prerequisites (Windows)

| Tool | Requirement | Notes |
|---|---|---|
| **CMake** | **3.24 or later** | Required for `FetchContent` `DOWNLOAD_EXTRACT_TIMESTAMP` and project build helpers. |
| **C++ Toolchain** | **MSVC (C++20)** + Windows SDK | Visual Studio 2022 or Build Tools with C++ desktop workload. |
| **Vulkan SDK** | **LunarG Vulkan SDK** (`VULKAN_SDK` set) | Must include `slangc` and `spirv-val` in `$VULKAN_SDK/Bin` (confirmed present since SDK 1.3.296.0). Both are mandatory at CMake configure time. |
| **.NET SDK** *(optional)* | **`.NET 10.0.111`** (`10.0.1xx` band, pinned in [`global.json`](https://github.com/slmao/Atlantis/blob/main/global.json)) | Required for the C# SDK (`Atlantis.Gameplay`), the Windows Editor (`ATLANTIS_BUILD_EDITOR_APP=ON`), and the MCP host (`ATLANTIS_BUILD_MCP=ON`). |
| **Android SDK / NDK** *(optional)* | Android Gradle Plugin + NDK (Clang) | Required only for building the Android APK under `android/`. |

> **Offline NuGet Feeds**: Both the Windows Editor (`src/editor_app/`) and Atlantis MCP (`src/mcp/`) use locked-mode NuGet package allow-lists. If building offline, pass `-DATLANTIS_NUGET_OFFLINE_FEED=<dir>` (or set the `ATLANTIS_NUGET_OFFLINE_FEED` environment variable). The core C# SDK (`src/csharp/`) has **zero NuGet dependencies**.

---

## 2. CMake Configuration Options

| Option | Default | Effect |
|---|---|---|
| `ATLANTIS_BUILD_TESTS` | `ON` | Builds Catch2 v3 native unit/GPU tests and C#/Editor/MCP tests (when enabled). |
| `ATLANTIS_BUILD_EXAMPLES` | `ON` | Builds demo programs under `examples/` (including `gameplay_demo` and C# `GameplayDemo`). |
| `ATLANTIS_BUILD_EDITOR_APP` | `OFF` | Builds the out-of-process Avalonia Windows Editor (`src/editor_app/`, restores pinned Avalonia NuGet packages). Requires .NET `10.0.1xx`. |
| `ATLANTIS_BUILD_MCP` | `OFF` | Builds the `Atlantis.Mcp` stdio MCP host (`src/mcp/`, restores pinned official MCP C# SDK). Requires .NET `10.0.1xx`. |
| `ATLANTIS_REQUIRE_CSHARP` | `OFF` | Fails CMake configure if a matching .NET `10.0.1xx` SDK is not found. |
| `ATLANTIS_PROFILING` | `OFF` | Enables `ATL_PROFILE_*` instrumentation, in-process recorder, GPU timestamps, `--benchmark`, and `--gate`. Forced `OFF` on Android. |
| `ATLANTIS_PROFILING_TRACY` | `ON` *(effective only if `ATLANTIS_PROFILING=ON`)* | Feeds the pinned Tracy 0.14.1 client sink. Turn `OFF` for performance-gate builds (see [Testing, Profiling & Performance](Testing-Profiling-and-Performance)). |
| `ATLANTIS_GPU_MARKERS` | `ON` on Windows, `OFF` on Android | Enables `VK_EXT_debug_utils` object names and pass labels for RenderDoc. Independent of profiling. |

---

## 3. Quick Start: Build & Launch the Runtime

Run from the repository root in PowerShell:

```powershell
cmake -S . -B build
cmake --build build --config Debug
.\build\src\runtime\Debug\atlantis_runtime.exe --scene integrated_showcase_demo
```

List all scenes compiled into the current build:

```powershell
.\build\src\runtime\Debug\atlantis_runtime.exe --list-scenes
```

Built-in scenes always available:
- `integrated_showcase_demo` *(default)* — Multi-object PBR, IBL, sky, and directional shadow showcase.
- `ibl_material_demo` — Image-based lighting material matrix.
- `pbr_normal_map_demo` — Tangent-space normal mapping showcase.
- `pbr_materials_showcase` — Clearcoat, Sheen, and Anisotropy BRDF showcase.

To test the opt-in **Windows Deferred** render path:

```powershell
.\build\src\runtime\Release\atlantis_runtime.exe --scene integrated_showcase_demo --render-path deferred
```

---

## 4. Fetching & Running the Amazon Bistro Scene

The large **Amazon Lumberyard Bistro** night-street scene (`bistro`) is content-gated and not committed to the repository. Fetch the pinned archive once, then reconfigure and rebuild so CMake registers the glTF import + cook step:

```powershell
.\tools\content\fetch_bistro.ps1
cmake -S . -B build
cmake --build build --config Release
.\build\src\runtime\Release\atlantis_runtime.exe --scene bistro
```

To run Bistro on the opt-in Windows Deferred path:

```powershell
.\build\src\runtime\Release\atlantis_runtime.exe --scene bistro --render-path deferred
```

---

## 5. Building & Launching the Windows Editor

Configure with `-DATLANTIS_BUILD_EDITOR_APP=ON` (requires .NET `10.0.1xx` SDK):

```powershell
cmake -S . -B build-editor -DATLANTIS_BUILD_EDITOR_APP=ON
cmake --build build-editor --config Release
```

Launch the Editor (pointing `--runtime` at the matching `atlantis_runtime.exe` from the same build):

```powershell
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --runtime .\build-editor\src\runtime\Release\atlantis_runtime.exe `
  --scene integrated_showcase_demo
```

To launch the Editor on Bistro with Vulkan Deferred and full workspace features (Save As, Prefab registration, Project Assets):

```powershell
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --runtime .\build-editor\src\runtime\Release\atlantis_runtime.exe `
  --scene bistro `
  --render-path deferred `
  --project-assets `
  --allow-scene-save-as `
  --allow-prefab-registration
```

See [Windows Editor](Windows-Editor) for the complete workspace tour, saved-scene switching (`--saved-scene-checkout` / `--saved-scene-cmake`), and shortcuts.

---

## 6. Building the CLI & MCP Server

The standalone **`atlantis` CLI** (`atlantis_cli_app` → `atlantis.exe`) is built automatically in every default Windows build:

```powershell
# Terminal 1: start Runtime with remote server on an ephemeral loopback port
.\build\src\runtime\Debug\atlantis_runtime.exe --scene integrated_showcase_demo --listen 0

# Terminal 2: query the running Runtime from the CLI
.\build\src\cli\Debug\atlantis.exe world list --json
```

To also build the **Atlantis MCP** stdio server (`Atlantis.Mcp.dll`):

```powershell
cmake -S . -B build-mcp -DATLANTIS_BUILD_MCP=ON
cmake --build build-mcp --config Release
```

The built MCP host sits at `build-mcp/csharp/Release/Atlantis.Mcp/Atlantis.Mcp.dll`. See [MCP Server](MCP-Server) for stdio setup and agent integration.

---

## 7. Building & Packaging for Android

Per [ADR-0078](https://github.com/slmao/Atlantis/blob/main/docs/adr/0078-android-ndk-build-and-packaging-integration.md) and [ADR-0080](https://github.com/slmao/Atlantis/blob/main/docs/adr/0080-android-asset-delivery-and-composition-root-boundary.md), shaders (`slangc`/`spirv-val`) and assets (`atlantis_asset_cooker`) are **always cooked on the Windows host**, never during the Android build. The Android Gradle build compiles the native C++20 libraries with the Android NDK and packages the already-cooked artifacts from your Windows `build/` directory into the APK.

1. Build on Windows first so `build/` contains all cooked shaders and assets:
   ```powershell
   cmake -S . -B build
   cmake --build build --config Debug
   ```
2. Build the Android APK via Gradle from `android/`:
   ```powershell
   cd android
   .\gradlew.bat assembleDebug
   ```
   If your Windows build directory is not `build/`, pass `-PatlantisBuildDir=<path>`:
   ```powershell
   .\gradlew.bat assembleDebug -PatlantisBuildDir=..\build-custom
   ```

> **Android Scope Notes**:
> - Android runs the **Forward** Vulkan rendering path (`VK_KHR_android_surface`).
> - `ATLANTIS_PROFILING` and `ATLANTIS_GPU_MARKERS` are forced `OFF` on Android.
> - Host-only tools (`shader_compiler`, `asset_cooker`, `gltf_importer`, `sdk_codegen`), C# SDK, Windows Editor App, and MCP host are never declared on Android.

---

## 8. Running a Quick Verification Suite

Run all GPU-independent tests (fast, no GPU or live window required for pure unit tests):

```powershell
ctest --test-dir build -C Debug -LE gpu --output-on-failure
```

Run GPU-required tests (requires a Vulkan-capable Windows machine; Vulkan Validation Layers abort on any warning or error):

```powershell
ctest --test-dir build -C Debug -L gpu --output-on-failure
```

See [Testing, Profiling & Performance](Testing-Profiling-and-Performance) for image regression setup, Editor/MCP CTest labels, and performance gates.
