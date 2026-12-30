# Render Notes (Phase 2A Findings — Blood `v0.0.27`)

Inspected against sibling reference clone `../blood-ref` (`anomalyco/blood` @ `v0.0.27`) and dry-run probed with `blood 0.0.27`.

## 1. Is `pkg/ui` + `pkg/gpu` 3D-capable on Windows D3D12?

**No — it is 2D UI / vector-canvas only.**

- `pkg/gpu` (`caps: []`, zero FFI) provides pure-Blood GPU-host primitives (`RowLayout`, `LeaseTracker`, `FrameRing`, `CacheKey`, linear handles, `service Gpu`, and in-memory `Gpu.Sim` test layer). It contains no hardware driver.
- `pkg/ui/win/d3d12_win.c`, `ui_win.h`, and `shaders.hlsl` implement a zero-external-DLL **2D UI/vector/text/image compositor** (`quad_fs`, `vibrancy_fs`, `tri_fs`, `glyph_fs`, `stroke_fs`, `image_fs`, `dcomp_fs`).
  - `d3d12_win.c:380-381` explicitly sets `DepthStencilState.DepthEnable = FALSE` and `StencilEnable = FALSE`.
  - No 3D vertex/index buffers, no depth-stencil view (DSV), and no custom 3D shader/uniform API.
- `pkg/ui` *does* expose `ui_gpu_upload_external_pixels(...)` for blitting a CPU BGRA/RGBA pixel buffer into an external texture slot (`ImageId.external(slot)`), plus offscreen readback (`ui_gpu_read_pixels`, exercised by `ui.smoke --headless-render out.png --frames 20`).

## 2. Manifest Requirements (`allow_ffi: true` / `Grant` @ `v0.0.27`)

Verified via `blood pkg add <pkg> --dry-run` (requires `git` on `PATH` or `BLOOD_GIT` set):

- **`ui`** (13 C sources, 20 system libs; `pkg/ui` itself has `caps: []`):
  ```blood
  Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
  ```
- **`image`** (`image 0.1.0`, pure-Blood, `caps: []`, zero FFI):
  ```blood
  Dep { name: "image", source: .Blood }
  ```
- Root `Grant` rule in `v0.0.27`: every root `Grant` entry in `workspace.blood` or standalone `package.blood` must include `source: .Blood` or `source: .Git { url, path? }`.

## 3. `pkg/image` RGBA Decode API (`caps: []`)

- `image.decode(bytes: [u8], caps: image.Caps) -> image.Image fails { image.Error }`
- Returns tightly packed **straight RGBA8**, row-major left-to-right, top-to-bottom (`Image { w: u32, h: u32, pixels: Vec<u8> }`).
- Supports PNG, JPEG, GIF, WebP, BMP, QOI, PPM, TGA, and TIFF; includes `png_encode(src)`, `resize`, `resample`, `crop`, and `diff`.
- Note: `image.Caps.default()` caps rasters at 32M pixels / 4096 chunks (`MAX_RASTER_PIXELS = 67,108,864`).

## 4. Live Windows 3D Backend Options (Behind `render.Renderer`)

Our backend-agnostic `render.api` (`CameraUniforms`, `MeshCmd`, `QuadCmd` with `z_layer` sorting, `LineCmd`, `RenderFrame`, `Renderer` service) and `render.primitives` / `render.queue` / `render.null` are already implemented. Choose one live backend for Milestone 2B:

- **(a) Minimal Win32 + D3D12 3D+2D backend in `render/win/` *(Recommended)***
  - Zero external DLLs (reuses installed MSVC/Windows 11 SDK + `d3d12`/`dxgi`/`d3dcompiler`/`user32`).
  - Depth buffer (`D32_FLOAT`), indexed mesh pipeline (`Vertex3D`), directional lit flat/textured HLSL shader, orthographic 2D `QuadCmd` overlay pass, and Win32 keyboard/mouse pump feeding `platform.win.WinEventPump`.
  - Pros: True GPU 3D, depth testing, custom shaders, matches `[0, 1]` clip depth natively. Cons: ~350–500 lines of Win32/D3D12 C glue.
- **(b) `pkg/ui` native window + pure-Blood software 3D rasterizer blitted via `ImageId.external`**
  - Pros: Zero custom C/FFI written by us; proves `pkg/ui` links on Windows; free offscreen PNG readback via `pkg/image`. Cons: Slow at 1280×720, no GPU shaders, pulls in 13 C sources + `allow_callbacks`.
- **(c) External `wgpu-native` DLL + thin window/surface FFI**
  - Pros: Unified WGSL shader story across Windows/Linux. Cons: Adds a third-party native DLL download/distribution step.
