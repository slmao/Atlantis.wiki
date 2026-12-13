# Rendering Features

Atlantis renders every frame — windowed (Windows/Android) and headless — through an HDR (`Rgba16Float`) **RenderGraph** built on Vulkan dynamic rendering (no `VkRenderPass` / `VkFramebuffer` anywhere). Shaders are authored in **Slang** (`shaders/`) and compiled at build time into validated **SPIR-V** (`slangc` + mandatory `spirv-val`).

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/bistro_finale.png" alt="Amazon Bistro rendered in Atlantis with PBR, 60+ point lights, height fog, and bloom" width="900"/>
</p>
<p align="center"><em>Amazon Lumberyard Bistro street-at-night scene in Atlantis featuring PBR materials, ~60 point lights, emissive signage, height fog, and HDR bloom.</em></p>

---

## 1. Frame Pipeline Overview

```mermaid
flowchart LR
    Shadow["Shadow Passes<br/>(Directional + optional<br/>Single Point Light)"] --> PlanRef["Optional Single-Pane<br/>Planar Reflection"]
    PlanRef --> Opaque["Opaque Pass<br/>(Forward or Windows<br/>Deferred G-Buffer + Resolve)"]
    Opaque --> AO["Optional SSAO<br/>(from sampled depth)"]
    AO --> SSGI["Optional Screen-Space<br/>Diffuse GI (SSGI)"]
    SSGI --> TAA["Optional Camera TAA<br/>(Temporal Antialiasing)"]
    TAA --> DoF["Optional Far<br/>Depth of Field"]
    DoF --> SkyTrans["Visible Sky &<br/>Back-to-Front Blend<br/>Transparency"]
    SkyTrans --> Bloom["Optional 6-Level<br/>HDR Bloom Chain"]
    Bloom --> ToneMap["Output Transform<br/>(Exposure · Reinhard ·<br/>Shadow Grade · 3D LUT · sRGB)"]
    ToneMap --> Overlay["Optional Viewport Overlay<br/>(Selection Outline + Gizmos)<br/>& In-Process Debug UI"]
```

> **Optional Pass Cost**: Disabled camera effects (Bloom, SSAO, SSGI, TAA, Far DoF, Planar Reflection, Look LUT, Viewport Overlay) are not scheduled in the RenderGraph and allocate no transient GPU targets.

---

## 2. Forward vs. Opt-In Windows Deferred Render Paths

Atlantis supports two lighting paths controlled by `--render-path forward|deferred` on `atlantis_runtime` and `Atlantis.Editor`:

| Capability | Forward (Default) | Windows Deferred (`--render-path deferred`) |
|---|---|---|
| **Platforms** | Windows & Android | **Windows only** (Specs 0175–0183) |
| **Opaque Shading** | Single-pass forward PBR shading directly to HDR color target | 3-attachment HDR G-Buffer (`opaque_surface`, `opaque_shading`, `opaque_payload`) + sampled depth + fullscreen Deferred Resolve pass (`deferred_resolve_*`) sharing the same PBR surface contract (Spec 0176) |
| **Transparency & Sky** | Rendered in HDR after opaques (back-to-front sorted `BLEND`, depth write off) | Full-frame integration copies/continues into `deferred_blend_hdr` for sky and blended transparency (Spec 0178) |
| **Effects Coexistence** | SSAO, SSGI, TAA, Far DoF, Planar Reflection, Fog, Bloom, Shadow Grading, 3D Look LUT | Supports **SSAO** (Spec 0179), **TAA** (Spec 0180), **Far DoF** (Spec 0181), **SSGI** (Spec 0182), **Single-Pane Planar Reflection** (Spec 0183), Fog, Bloom, Shadow Grading, and 3D Look LUT |
| **Memory Guard & Fallback** | Standard transient allocations | Enforces strict bounded allocation budget (72 MiB settled + 12/22 MiB AO budget, max 1920×1080 extent, refuses simultaneous SSGI + DoF); **gracefully falls back to Forward** with an explicit log reason (`extent`, `effect-ssgi-dof`, `budget`, etc.) rather than crashing |

<p align="center">
  <img src="https://raw.githubusercontent.com/slmao/Atlantis/main/docs/images/0183/locked-full.jpg" alt="Windows Deferred rendering with single-pane planar reflection on Bistro storefront glass" width="900"/>
</p>
<p align="center"><em>Windows Deferred rendering with single-pane planar glass reflection (Spec 0183).</em></p>

---

## 3. Materials, BRDFs & Textures

### Supported Material Kinds

| `MaterialKind` | Shading Model & Features |
|---|---|
| `UnlitTextured` | Single sampled albedo texture, no lighting. |
| `LitTextured` | Direct-lit textured baseline material. |
| `PbrDirectLit` | Metallic–roughness Cook-Torrance BRDF lit by Directional + Point lights (no environment IBL). |
| `PbrIbl` | Full metallic–roughness Cook-Torrance BRDF with prefiltered Image-Based Lighting (diffuse irradiance + split-sum specular). |
| `PbrClearcoat` | Dual-lobe PBR with clearcoat layer intensity & roughness (Spec 0035). |
| `PbrSheen` | Cloth/velvet grazing-angle sheen lobe with sheen color & roughness (Spec 0035). |
| `PbrAnisotropic` | Anisotropic metallic–roughness specular highlights with rotation/strength (Spec 0035). |

### Material Maps & Surface Contracts

- **Texture Slots**: Base color (`sRGB`), Tangent-space normal map (`linear +Y`, MikkTSpace-compatible tangent frame, Spec 0029), Metallic–Roughness (`linear`, G=roughness / B=metallic), Ambient Occlusion (`linear`, separate or combined), and an always-bound Emissive texture slot (Spec 0046) combined with linear HDR `emissiveFactor` in `[0, 65504]` (Spec 0041).
- **Alpha Modes** (Spec 0042):
  - `OPAQUE`: Standard opaque draw with depth writes enabled.
  - `MASK`: Alpha cutout (`discard` against `alphaCutoff`).
  - `BLEND`: Sorted back-to-front per frame inside `Renderer::drawFrame()` with depth writes disabled (also models glTF transmission glass at alpha `1 − transmissionFactor`).
- **Texture Compression & Mip Chains**:
  - Supports **PNG** (`Rgba8Srgb` / `Rgba8Unorm`, single-mip) and **BC7 DDS** block-compressed textures (Spec 0038) with verbatim full **mip-chain passthrough** (`.atex` v3, Spec 0045) uploaded level-by-level in one staging buffer with sampler `maxLod` derived from mip count.
- **Mesh Layouts**: Supports both `uint16` and `uint32` index buffers (Spec 0039) with position, vertex color, UV0, object-space normal, and tangent attributes.

---

## 4. Lighting, Shadows & Reflections

- **Directional Light & Shadows**:
  - One active directional light per scene, driving a shadow-map cast pass (`shaders/shadow_cast`, Spec 0027) and optional directional shadow depth offset (Spec 0167).
  - Authored directional shadow coverage for a single map ([Spec 0185](https://github.com/slmao/Atlantis/blob/main/docs/specs/0185-directional-shadow-coverage.md), ADR-0231).
- **Point Lights (Up to 64 Active Lights)**:
  - Up to **64 point lights** per frame packed in the frame lighting buffer (Spec 0040), with clustered/region culling and **zero-intensity point-light culling** (Spec 0174).
  - **Optional Single Point-Light Shadow** (Spec 0164): Supports shadow casting for one designated point light.
- **Image-Based Lighting (IBL) & Visible Sky**:
  - Preprocessed `.aenv` environment assets supply diffuse irradiance, specular prefiltered cubemap, and BRDF LUT (Spec 0025), plus a visible sky background rendered into the shared HDR target (Spec 0026).
  - Scenes can inherit or override their environment asset (`scene environment`), or disable global environment lighting (e.g., `bistro` night street).
- **Single-Pane Planar Reflection**:
  - Renders a planar reflection for one designated glass pane in both **Forward** (Spec 0165) and **Windows Deferred** (Spec 0183) paths.

---

## 5. Post-Processing & Camera Effects

All camera effects are authored as schema-described fields on the `Camera` component and updated live without restarting the Runtime. In the Windows Editor, all 21 camera rendering/post-processing fields — together with the read-only launch Render Path badge, Scene Environment shortcut, and single-pane Planar Reflection locator — are directly accessible under **`Scene → Rendering & Post Processing`** (see [Windows Editor](Windows-Editor#scene-rendering--post-processing-settings-panel-spec-0190), Spec 0190):

| Effect | Description | Spec |
|---|---|---|
| **Screen-Space Ambient Occlusion (SSAO)** | Samples resolved scene depth to compute contact darkening; supports both Forward and Windows Deferred (with filtered/main modes). | Specs 0168, 0179 |
| **Screen-Space Diffuse GI (SSGI)** | Traces current depth and HDR color using material diffuse records for a signed indirect diffuse bounce prior to TAA (Forward & Windows Deferred; mutually exclusive with DoF in Deferred). | Specs 0171, 0182 |
| **Temporal Antialiasing (TAA)** | Camera jitter + temporal reprojection history resolve across frames (Forward & Windows Deferred; history preserved independently of isolated captures). | Specs 0170, 0180 |
| **Far Depth of Field (DoF)** | Gathers far opaque HDR color from resolved HDR + sampled depth after SSGI/TAA while leaving TAA history unfiltered; transparency composites on top before Bloom. | Specs 0173, 0181 |
| **Analytic Exponential Height Fog** | Evaluated in linear HDR space inside the PBR shaders (zero extra render passes); zero density is an exact identity. | Spec 0043 |
| **HDR Bloom** | Filament-style parameterized bright-pass knee into a 6-level half-resolution downsample/upsample pyramid + additive composite (`hdr + strength · bloom / 6`). | Spec 0044 |
| **Manual Camera Exposure** | Explicit camera exposure applied before tone mapping. | Spec 0031 |
| **Camera Shadow Grading** | Optional display-linear shadow tonal grading inside the output transform. | Spec 0166 |
| **3D Look LUT** | Optional single-mip linear `RGBA16F` strip sampled after Reinhard tone mapping and optional shadow grading before target sRGB transfer. | Spec 0172 |
| **Output Transform** | Reinhard tone mapping + explicit Unorm/sRGB transfer targeting swapchain or offscreen readback format. | Spec 0024 |

---

## 6. Overlays, Picking & Material Diagnostics

- **Viewport Overlay (`ViewportOverlay`, Spec 0066)**:
  - Each connected client may publish an independent overlay (selection outlines computed from entity meshes via `selection_mask` + `selection_outline`, plus world- or screen-constant line segments, triangles, and points — depth-tested or on top).
  - The Runtime draws the union of all connected clients' overlays and automatically removes a client's overlay upon disconnect. Captures exclude overlays unless `withOverlay: true` is requested.
- **Built-In Diagnostic Captures (Windows, Specs 0146–0153)**:
  - **Render Look Comparison** (`control.captureRenderLook`): Side-by-side capture of two complete render looks at a fixed camera without applying document edits.
  - **Base Color Diagnostic** (`shaders/base_color_diagnostic`): Isolated material base color vs. normal shading.
  - **Directional Shadow Diagnostic**: Shading with vs. without directional shadows.
  - **Normal & Roughness Diagnostic** (`shaders/normal_roughness_diagnostic`): World-space shading normal and effective roughness buffers.
  - **Glass / Blend Opacity Diagnostic** (`shaders/glass_opacity_diagnostic`): Foreground glass binding lookup and isolated Blend alpha.
  - **Metallic / Environment Specular Diagnostic** (`shaders/metallic_environment_diagnostic`): Shading with/without environment specular + effective metallic map.

---

## 7. Known Disclosed Limits

- **Descriptor Pool Ceiling** ([ADR-0064](https://github.com/slmao/Atlantis/blob/main/docs/adr/0064-vulkan-backend-descriptor-pool-growth-ownership-model.md)): `VulkanDevice` grows descriptor pools geometrically (`4, 8, 16, 32, 64, 128, 256`) up to a hard ceiling of **7 pools (508 concurrent descriptor sets)**. This is intentionally not bindless rendering.
- **Single-Frame-In-Flight Baseline**: `Presentation` synchronizes one frame in flight per acquire/submit/present cycle (FIFO present mode).
- **Direct Unpooled GPU Memory**: `VulkanBackend` currently allocates device memory directly per resource without VMA suballocation ([ADR-0015](https://github.com/slmao/Atlantis/blob/main/docs/adr/0015-vulkan-memory-allocation-deferred.md)).
