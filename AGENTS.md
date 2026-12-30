# AGENTS.md — marrow

Lightweight cross-platform game engine written in **Blood `0.0.27`** (`.blood`).
Primary target: native Windows 10/11 (x86-64). Portability goal: adding Linux touches only `platform` and backend glue inside `render`.

## Architecture & Capability Boundaries

See [docs/CONVENTIONS.md](docs/CONVENTIONS.md) for coordinates (`+X` right, `+Y` up, `-Z` forward), column-major `Mat4`, `[0, 1]` clip depth, and virtual `/` asset paths.

```text
core     (caps: [])
math     (caps: [])
ecs      (caps: []) -> core, math
physics  (caps: []) -> core, math, ecs
platform (caps: [.Clock, .Env, .Fs, .Stdio]) -> core
render   (caps: []) -> core, math
demo     (caps: [.Clock, .Env, .Fs, .Stdio]) -> core, math, ecs, physics, platform, render
```

- `core`, `math`, `ecs`, and `physics` must stay `caps: []` with zero OS calls, zero FFI, and zero hardcoded backslashes or drive letters.
- Optional upstream reference clone `../blood-ref` (`anomalyco/blood` @ `v0.0.27`) sits as a sibling directory outside this repository.

## Current Status & Next Step

- **Completed:**
  - **Milestone 0:** Workspace scaffold, `docs/CONVENTIONS.md`, 7 packages with strict DAG and `caps: []` on `core`/`math`/`ecs`/`physics`.
  - **Milestone 1:** Standalone `core` (fixed timestep, virtual `/` `AssetPath` + generational `AssetStore` over `std.sys.Fs`, `InputFrame`/`InputTape`, SplitMix64 `Rng`, canonical FNV-1a `StateHash`, `AudioSink` + `NullAudio`), `math` (`Vec2/3/4`, `Quat`, column-major `Mat4`, `Transform3D` + `to_2d_layer`, `Ray`, `Aabb3D`, `Sphere`, `Projection`, `Camera`), and `ecs` (generational `EntityId`, contiguous dense `Pool<T>`, deterministic `alive_sorted()` iteration, fixed-order systems, two-run deterministic `StateHash` replay test).
  - **Phase 2A (inspection):** Documented in [docs/RENDER_NOTES.md](docs/RENDER_NOTES.md). `pkg/ui` + `pkg/gpu` on Windows D3D12 are **2D-only** (`DepthEnable = FALSE`, no 3D vertex/index/shader API).
  - **Core headless/native slice of Milestone 2B:** `platform` (`WindowConfig`, `WindowEvent`, `resolve_asset_path_for`, `platform.win` clock & `WinEventPump`), `render` (`api`, `primitives`, `queue` with `z_layer` sorting, `NullRenderer`, `RecordingRenderer`), and `demo/main.blood` native `.exe` smoke build.
- **Last verified gates:** `blood check` (`0`), `blood test` (`0`, `35/35` passed including `std.Tape`, `MemFs`, `Clock.Fixed`/`Clock.Test`, and two-run `StateHash`), `blood lint` (`0` findings), `blood build demo.main -o engine-demo.exe` (`0`), smoke run (`0`).
- **Next step (Milestone 2B live backend):** Choose and implement the live Windows 3D + ortho 2D backend behind `render.Renderer` per [docs/RENDER_NOTES.md](docs/RENDER_NOTES.md) — option **(a)** minimal Win32/D3D12 backend in `render/win/` *(recommended)*, **(b)** `pkg/ui` + pure-Blood software 3D rasterizer, or **(c)** `wgpu-native` DLL.
- **Milestone 3 audio note:** `pkg/audio` is pure DSP/WAV only (`caps: []`, zero FFI); live speaker output on Windows requires a thin WinMM/WASAPI adapter in `platform` (with `core.audio.NullAudio` fallback).

## Verified Commands

```powershell
blood check
blood test
blood lint
blood build demo.main -o engine-demo.exe
.\engine-demo.exe
```

## Verified Blood 0.0.27 Idioms & Traps

- **`self` is a reserved keyword** in parameter lists (`syntax_error`): name method receivers shortly (`c`, `f`, `p`, `r`, `h`, `q`, `m`, `t`, `w`).
- **No `try call() catch { .. }`:** `try` without braces already turns failures into a value, causing `unreachable_catch_arm`. Write `call() catch { .. }` or `try { call()? } catch { .. }`.
- **Generic `fn` bounds:** type parameters already require `std.Discard` by default (`Pool.set` uses `<T: std.Storable>` for `std.mem.replace`, not `<T: std.Discard>`).
- **`std.sys.MemFs`:** create parent directories with `std.sys.Fs.make_dir_all(...)` before `std.sys.Fs.write(...)`.
- **Lint `large_copy_struct`:** structs > 64 B (e.g. `math.Camera` at 68 B) drop `Copy` and borrow by default.
- **Lint `unmarked_copy`:** small value structs holding only `Copy` fields (e.g. `ecs.EntitySlot`, `platform.win.WinEventPump`) should declare `@derive(Copy)`.
- **Lint `while_push_grow`:** call `v.reserve(need - v.len())` before a `while` growth loop.
- **Lint `silent_catch`:** avoid wildcard `catch { _ => ... }`; match explicit error variants and propagate or report them.
- **Call aliasing (`call_aliases`):** never pass nested mutating borrows like `f(p, g(mut p))`; bind mutating sub-expressions to locals first.
- **`mut` arguments must be places:** bind `let r = Rng.new(seed)` before calling `r.next_u64()`.
- **Borrowing slices from structs:** returning `Option<[u8]>` via direct index `s.slots[idx].byte_data.view_of()` avoids `view_escapes` on nested `Option<view [u8]>`.
- **Method conventions:** `Renderer.submit_frame(frame)` takes a read borrow (no `move`); `DrawQueue.push_mesh(move cmd)` transfers ownership.
- **Manifest `Grant.source`:** root `Grant` entries in `workspace.blood` / standalone `package.blood` must specify `source: .Blood` or `source: .Git { url, path? }`.
- **`blood pkg add` on Windows:** requires `git` on `PATH` or `BLOOD_GIT` set to an absolute path.
- **No `/* */` block comments, no `let mut`, no `as` casts, no trailing semicolons.**
