# Rendering Features

Atlantis renders every frame — windowed (Windows/Android) and headless — through an HDR (`Rgba16Float`) **RenderGraph** on Vulkan dynamic rendering (no `VkRenderPass`/`VkFramebuffer`). Shaders are authored in **Slang** (`shaders/`) and compiled offline into validated **SPIR-V** (`slangc` + mandatory `spirv-val`) with declarative `shader_manifest.json` metadata.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_exterior_corner.webp" alt="Amazon Bistro exterior corner overlook rendered live in Atlantis Vulkan Deferred" width="920"/>
</p>
<p align="center"><em>Amazon Lumberyard Bistro rendered live in Atlantis (Vulkan Deferred, 1920×1080): Burley/Smith-Joint GGX PBR, IBL v3, 4-cascade CSM (5×5 Tent PCF), Full-Res Temporal GTAO, Multi-Bounce Temporal SSGI, Perceptual TAA, HDR Bloom, and 3D Look LUT.</em></p>

---

## 1. Frame Pipeline Overview

```mermaid
flowchart LR
    Shadow["Shadow Passes<br/>4-Cascade CSM (5×5 Tent PCF)<br/>+ Single Point Shadow"] --> PlanRef["Optional Single-Pane<br/>Planar Reflection"]
    PlanRef --> Opaque["Opaque Pass<br/>Forward or Windows Deferred<br/>GPU Instancing + GPU Skinning"]
    Opaque --> AO["Optional Temporal GTAO<br/>(Full-Res on Deferred)"]
    AO --> SSGI["Optional Temporal SSGI<br/>(Multi-Bounce History)"]
    SSGI --> TAA["Optional Perceptual TAA<br/>(Karis YCoCg + Halton)"]
    TAA --> DoF["Optional Far DoF"]
    DoF --> SkyTrans["Visible Sky &<br/>Premultiplied-Alpha<br/>Blend Transparency"]
    SkyTrans --> Bloom["Optional 6-Level<br/>HDR Bloom"]
    Bloom --> ToneMap["Output Transform<br/>Exposure · Reinhard · Shadow<br/>Grade · Lens · 3D LUT · sRGB"]
    ToneMap --> Overlay["Viewport Overlay<br/>+ 2D UI Batched Pass<br/>(UiOverlayPass)"]
```

> [!TIP]
> Disabled camera effects (GTAO, SSGI, TAA, Far DoF, Planar Reflection, Bloom, 3D LUT, Viewport Overlay, 2D UI) are omitted from the RenderGraph and allocate **zero transient GPU targets**.

---

## 2. Forward vs. Windows Deferred (`--render-path`)

| Capability | Forward (Default) | Windows Deferred (`--render-path deferred`) |
|---|---|---|
| **Platforms** | Windows & Android | **Windows only** (Specs 0175–0183, 0228, 0246, 0248) |
| **Opaque Shading** | Single-pass PBR directly to HDR color target | 3-attachment HDR G-Buffer (`opaque_surface`, `opaque_shading`, `opaque_payload`) + sampled depth + fullscreen Deferred Resolve |
| **Geometry Coalescing** | Contiguous `>= 2` **Static Mesh GPU Instancing** (Spec 0247) & **GPU Skeletal Skinning** crowd SSBO palette (Spec 0251) | Same coalesced static instancing & GPU skeletal skinning paths across G-Buffer, single shadow, and 4-cascade CSM |
| **Temporal Effects** | SSAO/GTAO, SSGI, Perceptual TAA, Far DoF, Planar Reflection, Fog, Bloom, Lens Vignette/CA, 3D LUT | **Full-Res Temporal GTAO** (Spec 0248, reuses main depth), **Multi-Bounce Temporal SSGI** (Spec 0246), Perceptual TAA (Spec 0234), Far DoF, Planar Reflection |
| **Memory Guard** | Standard transient allocations | Enforces strict VRAM budget (`kDeferredExtendedPeakBudget`, max 1920×1080, refuses simultaneous SSGI + DoF); **falls back cleanly to Forward** with an explicit log reason |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_exterior_vespa.webp" alt="Amazon Bistro blue Vespa rendered in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>PBR Materials, IBL v3 &amp; 4-Cascade CSM</strong> — 5×5 Tent PCF &amp; Receiver-Plane Depth Bias</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_exterior_arcade.webp" alt="Amazon Bistro sunlit terrace arcade rendered in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>Full-Res Temporal GTAO &amp; Multi-Bounce SSGI</strong> — Contact AO, indirect bounce &amp; Perceptual TAA</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_interior_bar.webp" alt="Amazon Bistro interior bar rendered in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>Multi-Light Interior &amp; Physical Glass</strong> — Premultiplied-alpha transparency &amp; HDR Bloom</em>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_interior_dining.webp" alt="Amazon Bistro interior dining hall rendered in Atlantis Vulkan Deferred" width="460"/><br/>
      <em><strong>Interior Shading &amp; Output Transform</strong> — Exposure, Reinhard, Lens &amp; 3D Look LUT</em>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/slmao/Atlantis/images/bistro/bistro_unity_comparison.webp" alt="Equal-exposure live comparison of Unity 6.3 LTS HDRP and Atlantis Vulkan Deferred on Exterior and Interior Bistro" width="920"/>
</p>
<p align="center"><em><strong>Reference Parity vs. Unity 6.3 LTS HDRP (Spec 0248 Baseline)</strong> — Equal-exposure live captures (<code>dEV = 0</code>, zero shader overrides): 5-view mean MAE <code>7.30 / 255</code> (Interior mean <code>4.93 / 255</code>) and live GTAO correlation <code>0.955–0.985</code>.</em></p>

---

## 3. PBR Materials, Geometry Acceleration & Shadows

- **Unified PBR BRDF & IBL v3 (Specs 0035, 0212, 0217, 0236)**: Height-correlated Smith-Joint GGX + Turquin multi-scatter + energy-normalized **Burley Disney Diffuse** + `N·V`-aware specular dominant direction, `.aenv` v3 cubemap-pyramid prefiltering, `Clearcoat`, `Sheen`, `Anisotropic`, physical premultiplied-alpha `BLEND` specular preservation with backface culling, `OPAQUE`/`MASK` alpha modes, and PNG + full mip-chain **BC7 DDS** passthrough (`.atex` v3).
- **Hardware GPU Instancing & Skeletal Skinning (Specs 0247, 0251)**:
  - **Static Mesh Instancing**: Core Vulkan 1.0 per-instance stream (`binding = 1`, 64 B `objectToWorld`) with vertex-only shader compilation (`0` fragment duplication) coalescing contiguous runs across Forward, Deferred, and shadows.
  - **GPU Skeletal Skinning & Crowds**: Vertex-shader palette skinning (`binding = 2` 24 B weights, `binding = 1` 80 B transform + `jointBase`, `set = 0, binding = 9` 48 B `SkinMatrix3x4` SSBO) backed by dual-tier `AnimationHost` (continuous hero blend + 60 Hz crowd clip cache).
- **Lighting & Shadows (Specs 0040, 0164, 0185, 0230, 0239)**:
  - **4-Cascade Directional CSM**: Opt-in `Light::shadowCascadeDistance` driving a lazily allocated `2×2` atlas, exact **`5×5` Tent PCF** via `3×3` tile-clamped `GatherRed` (9 fetches), uniform-control-flow Receiver-Plane Depth Bias, smooth inter-cascade blending, and `MASK` shadow casters.
  - **Point Lights**: Up to **64 active point lights** with zero-intensity culling + optional single point-light shadow.
  - **Planar Reflection**: Single-pane reflective glass in both Forward and Windows Deferred.

---

## 4. Post-Processing, Overlays & 2D UI Pass

All camera effects are live schema-editable under **`Scene → Rendering & Post Processing`** in [Windows Editor](Windows-Editor):

| Effect | Key Technique | Specs |
|---|---|---|
| **GTAO (Ambient Occlusion)** | HDRP-aligned GTAO + Jimenez Multi-Bounce Diffuse AO + Lagarde Specular AO; Windows Deferred upgrades to **Full-Res Temporal GTAO** (16 steps, `4×4` depth-bilateral resolve, main-depth reuse). | 0168, 0214, 0224, 0228, 0248 |
| **SSGI (Diffuse GI)** | Perspective-correct 2D ray marching; Windows Deferred adds **Multi-Bounce Temporal SSGI** (ping-pong half-res history, read-only TAA donor feedback, 16-frame R2 accumulation). | 0171, 0182, 0214, 0246 |
| **Perceptual Variance TAA** | Exposure-normalized Karis YCoCg `3×3` variance AABB, anti-ringed 5-tap bicubic history, sky-silhouette depth dilation, and full-pixel 8-phase Halton `(2,3)` jitter. | 0170, 0180, 0234 |
| **Far DoF, Fog & HDR Bloom** | Post-TAA Far DoF; zero-pass analytic exponential Height Fog; 6-level Filament HDR Bloom pyramid. | 0043, 0044, 0173, 0181 |
| **Output Transform & Lens** | Manual exposure, Reinhard tone mapping, optional Shadow Grading, optional Vignette & Chromatic Aberration (`kApplyLens` spec constant), and linear `RGBA16F` **3D Look LUT**. | 0024, 0166, 0172, 0220 |
| **3D Overlays & 2D UI** | Per-client `ViewportOverlay` (mesh outlines + gizmos) and **RenderGraph `UiOverlayPass`** (`ui_batch.slang`, 8 texture slots, per-batch scissor, `0 B/frame` managed submission — see [UI System](UI-System)). | 0066, 0238 |

<details>
<summary><strong>Click to expand: Diagnostic Captures &amp; Known Disclosed Limits</strong></summary>

- **Built-in Diagnostics (Specs 0146–0153)**: Side-by-side `control.captureRenderLook`, Base Color, Directional Shadow toggle, World Normal & Roughness, Foreground Glass Opacity, and Metallic/Environment Specular captures.
- **Descriptor Pool Ceiling ([ADR-0064](https://github.com/slmao/Atlantis/blob/main/docs/adr/0064-vulkan-backend-descriptor-pool-growth-ownership-model.md))**: Geometric pool growth (`4..256`) up to 7 pools / 508 concurrent descriptor sets (intentionally not bindless in Phase 1).
- **Present Mode & GPU Memory**: Configurable `rhi::PresentMode` (`Fifo` default, `Mailbox`/`Immediate` deterministic fallback, Spec 0243) on single-frame-in-flight baseline; direct per-resource device memory without VMA suballocation ([ADR-0015](https://github.com/slmao/Atlantis/blob/main/docs/adr/0015-vulkan-memory-allocation-deferred.md)).

</details>
