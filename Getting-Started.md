# Getting Started

Choose your entry path below — from building the native Vulkan engine to launching the **Windows Scene Editor**, standalone **Studio UI Editor (`--ui`)**, or building/publishing standalone C# games with **`atlantis_project`**.

```mermaid
flowchart LR
    Clone["Clone & CMake Build"] --> Path1["3D Vulkan Runtime<br/>atlantis_runtime.exe"]
    Clone --> Path2["Scene Editor<br/>Atlantis.Editor --scene"]
    Clone --> Path3["Studio UI Editor<br/>Atlantis.Editor --ui"]
    Clone --> Path4["Standalone C# Game<br/>atlantis_project build/run/publish"]
    Clone --> Path5["AI Agent MCP<br/>Atlantis.Mcp.dll"]
    Clone --> Path6["Android APK<br/>gradlew / publish --target android"]
```

---

## 1. Prerequisites & CMake Options

| Tool | Requirement | Notes |
|---|---|---|
| **CMake** | **3.24+** | Required for `FetchContent` and host build helpers. |
| **C++ Toolchain** | **MSVC (C++20)** + Windows SDK | Visual Studio 2022 or Build Tools (C++ desktop workload). |
| **Vulkan SDK** | **LunarG Vulkan SDK** (`VULKAN_SDK` set) | Must include `slangc` and `spirv-val` in `$VULKAN_SDK/Bin`. |
| **.NET SDK** *(optional)* | **`.NET 10.0.1xx`** ([`global.json`](https://github.com/slmao/Atlantis/blob/main/global.json)) | Required for C# SDK, `Atlantis.Engine`, UI stack, Windows Editor, and MCP host. |
| **Android SDK / NDK** *(optional)* | AGP + NDK (Clang) + `net10.0-android` | Required only for Android APK builds. |

> [!TIP]
> **Offline NuGet Feeds:** Core C# libraries (`src/csharp/`) have **zero NuGet dependencies**. Only `src/editor_app/` and `src/mcp/` restore pinned packages; pass `-DATLANTIS_NUGET_OFFLINE_FEED=<dir>` for air-gapped builds.

<details>
<summary><strong>Click to expand: CMake Configuration Options Table</strong></summary>

| Option | Default | Effect |
|---|---|---|
| `ATLANTIS_BUILD_TESTS` | `ON` | Catch2 v3 native tests + C#/UI/Editor/MCP tests. |
| `ATLANTIS_BUILD_EXAMPLES` | `ON` | Native & C# demos (`gameplay_demo`, `GameplayDemo`, `RuinsAdventure`, `TimedRacing`, `RpgInventory`). |
| `ATLANTIS_BUILD_EDITOR_APP` | `OFF` | Builds Avalonia Windows Scene & Studio UI Editor (`src/editor_app/`). |
| `ATLANTIS_BUILD_MCP` | `OFF` | Builds `Atlantis.Mcp` stdio server (`src/mcp/`). |
| `ATLANTIS_REQUIRE_CSHARP` | `OFF` | Fails configure if matching `.NET 10.0.1xx` SDK is missing. |
| `ATLANTIS_PROFILING` | `OFF` | Enables `ATL_PROFILE_*`, GPU timers, `--benchmark`, and `--gate` (forced `OFF` on Android). |
| `ATLANTIS_PROFILING_TRACY` | `ON` *(if Profiling `ON`)* | Enables Tracy 0.14.1 sink (set `OFF` for `--gate` runs). |
| `ATLANTIS_GPU_MARKERS` | `ON` (Win) / `OFF` (Android) | RenderDoc `VK_EXT_debug_utils` pass labels & object names. |

</details>

---

## 2. Build & Launch Workflows

### A. Native Vulkan Runtime & Bistro

```powershell
cmake -S . -B build
cmake --build build --config Debug
.\build\src\runtime\Debug\atlantis_runtime.exe --scene integrated_showcase_demo
# Opt-in Windows Deferred path:
.\build\src\runtime\Release\atlantis_runtime.exe --scene integrated_showcase_demo --render-path deferred
```

Built-in scenes (`--list-scenes`): `integrated_showcase_demo` *(default)*, `ibl_material_demo`, `pbr_normal_map_demo`, `pbr_materials_showcase`. To fetch and run **Amazon Bistro** (content-gated):

```powershell
.\tools\content\fetch_bistro.ps1
cmake -S . -B build && cmake --build build --config Release
.\build\src\runtime\Release\atlantis_runtime.exe --scene bistro --render-path deferred
```

### B. Windows Scene Editor & Studio UI Editor

```powershell
cmake -S . -B build-editor -DATLANTIS_BUILD_EDITOR_APP=ON
cmake --build build-editor --config Release

# Scene Editor (embedded Vulkan viewport)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --runtime .\build-editor\src\runtime\Release\atlantis_runtime.exe --scene integrated_showcase_demo

# Studio UI Editor standalone (no 3D runtime needed; auto-discovers ui_catalog.json & .afont)
.\build-editor\csharp\Release\Atlantis.Editor\Atlantis.Editor.exe `
  --ui .\examples\csharp\TimedRacing\assets\ui\race_hud.ui.json
```

See [Windows Editor](Windows-Editor) and [UI System & Studio Editor](UI-System).

### C. Standalone C# Games (`atlantis_project`)

Stage the precompiled Windows SDK once, then create/build/run/publish C# games with zero CMake required in the game project (see [`docs/sdk-quickstart.md`](https://github.com/slmao/Atlantis/blob/main/docs/sdk-quickstart.md)):

```powershell
cmake --build build --config Release --target atlantis_windows_sdk_dist
$env:ATLANTIS_SDK_ROOT = "$PWD\build\dist\atlantis-sdk-win-x64"

# Check prerequisites, then build, verify, and publish TimedRacing as a Zero-SDK standalone folder
.\build\dist\atlantis-sdk-win-x64\bin\atlantis_doctor.exe
.\build\dist\atlantis-sdk-win-x64\bin\atlantis_project.exe build   --project .\examples\csharp\TimedRacing
.\build\dist\atlantis-sdk-win-x64\bin\atlantis_project.exe check   --project .\examples\csharp\TimedRacing
.\build\dist\atlantis-sdk-win-x64\bin\atlantis_project.exe publish --project .\examples\csharp\TimedRacing --out .\dist\TimedRacing
```

### D. CLI & Atlantis MCP Server

```powershell
# Terminal 1: Runtime with remote server
.\build\src\runtime\Debug\atlantis_runtime.exe --scene integrated_showcase_demo --listen 0
# Terminal 2: Standalone CLI query
.\build\src\cli\Debug\atlantis.exe world list --json

# Build MCP Server (3D + 9-tool ui.* tier)
cmake -S . -B build-mcp -DATLANTIS_BUILD_MCP=ON
cmake --build build-mcp --config Release
```

See [Runtime & CLI Reference](Runtime-and-CLI-Reference) and [MCP Server](MCP-Server).

### E. Android APK Packaging

Shaders and assets are **always cooked on the Windows host** ([ADR-0078](https://github.com/slmao/Atlantis/blob/main/docs/adr/0078-android-ndk-build-and-packaging-integration.md)):

```powershell
# 1. Native Android sample APK (after a Windows build in build/)
cd android && .\gradlew.bat assembleDebug

# 2. Managed C# standalone game APK (Spec 0235)
atlantis_doctor --android
atlantis_project publish --project .\examples\csharp\RuinsAdventure --target android
```

---

## 3. Quick Verification

```powershell
# Fast CPU-only unit, boundary, schema, UI, and policy tests
ctest --test-dir build -C Debug -LE gpu --output-on-failure

# Live Vulkan GPU + image regression + live UI/game replay tests (VVL fatal)
ctest --test-dir build -C Debug -L gpu --output-on-failure
```

See [Testing, Profiling & Performance](Testing-Profiling-and-Performance) for Editor, MCP, UI zero-alloc, and `--gate` details.
