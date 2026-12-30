# Handoff Status

## Current State

- **Toolchain:** Blood `0.0.27` pinned in `workspace.blood` (`clang 23.1.7`, `lld-link`, MSVC Build Tools, Windows 11 SDK).
- **Reference repo:** `anomalyco/blood` (`v0.0.27`) cloned as sibling directory `../blood-ref` (outside this repository).
- **Completed milestones:**
  - **Milestone 0:** Workspace scaffold, `docs/CONVENTIONS.md`, 7 packages with strict DAG & `caps: []` on `core`/`math`/`ecs`/`physics`.
  - **Milestone 1:** Standalone `core` (fixed timestep, virtual `/` `AssetPath` + generational `AssetStore` over `std.sys.Fs`, `InputFrame`/`InputTape`, SplitMix64 `Rng`, canonical FNV-1a `StateHash`, `AudioSink` + `NullAudio`), `math` (`Vec2/3/4`, `Quat`, column-major `Mat4`, `Transform3D` + `to_2d_layer`, `Ray`, `Aabb3D`, `Sphere`, `Projection`, `Camera`), `ecs` (generational `EntityId`, contiguous dense `Pool<T>`, deterministic `alive_sorted()` iteration, fixed-order systems, two-run deterministic `StateHash` replay test).
  - **Phase 2A inspection:** Documented in [docs/RENDER_NOTES.md](docs/RENDER_NOTES.md). `pkg/ui` + `pkg/gpu` on Windows D3D12 are **2D-only** (`DepthEnable = FALSE`, no 3D vertex/index/shader API).
  - **Core Phase 2B (headless + native build):** `platform` (`WindowConfig`, `WindowEvent`, `resolve_asset_path_for`, `platform.win` clock & `WinEventPump`), `render` (`api`, `primitives`, `queue` with `z_layer` sorting, `NullRenderer`, `RecordingRenderer`), and `demo/main.blood` native `.exe` smoke build.

## Last Verified Gates

- `blood check` -> exit `0` (`ok: check`)
- `blood test` -> exit `0` (`picked=35 passed=35 failed=0 skipped=0 refused=0`, includes `std.Tape`, `MemFs`, `Clock.Fixed`/`Clock.Test`, and two-run `StateHash` tests)
- `blood lint` -> exit `0` (`ok: 0 lint findings`)
- `blood build demo.main -o engine-demo.exe` -> exit `0`
- `.\engine-demo.exe` -> exit `0` (`engine: core+math+ecs+physics+platform+render frames=1 meshes=2 quads=1 dt=0.0001242`)
- Post-`@derive(Copy)` check on `platform.win.WinEventPump`: `blood check` (`0`), `blood lint` (`0 lint findings`), `blood test platform` (`4/4 passed`, exit `0`).

## Next Step

**Finish Milestone 2B (live Windows 3D + ortho 2D window backend)** behind `render.Renderer`:
1. Confirm backend choice from [docs/RENDER_NOTES.md](docs/RENDER_NOTES.md): **(a)** minimal Win32/D3D12 3D+2D backend in `render/win/` *(recommended)*, **(b)** `pkg/ui` + pure-Blood software 3D rasterizer, or **(c)** `wgpu-native` DLL.
2. Note for Milestone 3: `pkg/audio` is pure DSP/WAV only (`caps: []`, zero FFI) — live speaker output on Windows will need a thin WinMM/WASAPI adapter in `platform` (with `core.audio.NullAudio` fallback).
3. Keep `core`, `math`, `ecs`, and `physics` untouched and `caps: []`.
