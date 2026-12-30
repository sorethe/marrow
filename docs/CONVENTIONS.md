# Engine Conventions

This document is the single source of truth for coordinate systems, units, paths, ownership, and Blood `v0.0.27` toolchain conventions across the `engine` workspace.

## Coordinate System & Units

- **Handedness:** Right-handed world space: `+X` right, `+Y` up, `-Z` forward (`+X × +Y = +Z`).
- **Units:** meters (length), seconds (time), radians (angles).
- **Matrices:** Column-major storage (`x_axis`, `y_axis`, `z_axis`, `w_axis`), acting on column vectors on the right (`a.mul(b)` applies `b` first, then `a`). Matches HLSL/D3D12, WGSL/`wgpu`, Metal, and Vulkan conventions.
- **Clip-Space Depth:** `[0.0, 1.0]` (`perspective_rh_zo`, `orthographic_rh_zo`), matching D3D12, WebGPU, Vulkan, and Metal natively.
- **2D Mode / Overlay Layering:** XY plane (`+Y` up in world mode; explicitly documented screen-space Y-down in UI overlay passes). The Z coordinate (`z_layer`) is reserved for deterministic back-to-front layer ordering.

## Virtual Asset Paths

- All engine-internal asset keys (`core`, `ecs`, `physics`, `render`, `demo`) use forward-slash normalized relative paths (for example `levels/course.txt`, `textures/grid.png`).
- Reject leading drive letters (`C:`), leading slashes, `..` traversal segments, and raw `\` separators in `core.assets`.
- Convert canonical keys to native OS paths **only** inside `platform` at the host filesystem boundary.

## Workspace Dependency DAG & Capabilities

```text
core     (caps: [])
math     (caps: [])
ecs      (caps: []) -> core, math
physics  (caps: []) -> core, math, ecs
platform (caps: [.Clock, .Env, .Fs, .Stdio]) -> core
render   (caps: []) -> core, math
demo     (caps: [.Clock, .Env, .Fs, .Stdio]) -> core, math, ecs, physics, platform, render
```

- `core`, `math`, `ecs`, and `physics` must remain `caps: []` with zero OS calls, zero FFI, and zero hardcoded drive letters or backslashes.
- Only `platform` (and low-level backend glue inside `render`) may know about Windows (`win32`/D3D12) or future Linux backends.

## Blood `v0.0.27` Rules & Verified Notes

- **Pinned toolchain:** `workspace.blood` pins `toolchain: "0.0.27"` (verified against `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)`).
- **Manifest `Grant.source`:** Every root `Grant` entry added later in `workspace.blood` or standalone `package.blood` must include `source: .Blood` or `source: .Git { url, path? }`.
- **Call aliasing (`call_aliases`):** Avoid nested borrow/mutation patterns like `f(p, g(mut p))`. Compute mutating sub-expressions into a local binding first before passing borrows to `f`.
- **Comments & style:** `//` and `///` only (`/* */` is rejected); omit trailing semicolons; `let` is mutable by default (never write `let mut`); `pub` for exported items/fields and `priv` for hidden helpers; `.len()` not `.len`; no `as` casts (use `.to_u64()`, `.to_f32()`, etc.); brace closures (`{ x => ... }`) and trailing closures.
- **First-party package findings (`blood-ref` @ `v0.0.27`):**
  - `pkg/ui`: On Windows, `pkg/ui` uses an owned **D3D12 + DirectWrite + Win32/DirectComposition + IMM32 + UIA** shell (`win/*.c`) with zero external DLLs (no `wgpu_native` DLL needed on Windows). Linux uses `wgpu_native`/Vulkan + Wayland/X11; macOS uses Metal + AppKit. Consumers declare `Dep { name: "ui", source: .Blood, allow_ffi: true }` (note `pkg/ui` itself has `caps: []`).
  - `pkg/image`: Pure-Blood image probing, decoding, resizing, encoding (`caps: []`, zero FFI).
  - `pkg/audio` (and `pkg/audio.sfx`): Pure-Blood zero-allocation studio DSP, synth racks, score DSL, WAV encode/decode, and QA (`caps: []`, zero FFI). It does **not** include a live OS speaker/audio-device output backend; live Windows output in Milestone 3 will require a thin WinMM/WASAPI bridge inside `platform` (with `core.audio.NullAudio` always available).
  - `pkg/math`: Exists upstream as a pure-Blood 2D/3D math package (`caps: []`, zero FFI) with the same right-handed `+X/+Y/-Z`, column-major, `[0, 1]` clip-space conventions. Our workspace `math` package is standalone to avoid external deps/name collisions (and avoid shadowing `pkg/core` / `pkg/math`).
  - `pkg/gpu` & `pkg/verify`: Pure-Blood (`caps: []`) GPU-host contract/simulator and property-test/simulation libraries.
