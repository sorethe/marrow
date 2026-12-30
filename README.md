# marrow

Lightweight cross-platform game engine written from scratch in **Blood `0.0.27`** (`.blood`).

- **Primary target:** native Windows 10/11 (x86-64), designed so Linux support touches only `platform` and backend glue inside `render`.
- **Unified core:** 3D transforms (`Transform3D`) and a unified `Camera` (`.Perspective` / `.Orthographic`) with `z_layer` ordering so 2D sprites and overlays share the same ECS, asset, and render pipeline.

## Workspace Layout

```text
core/      caps: [] — fixed timestep, InputFrame/InputTape, virtual / assets, RNG/StateHash, AudioSink
math/      caps: [] — Vec2/3/4, Quat, column-major Mat4, Transform3D, Ray, Aabb3D, Sphere, Camera
ecs/       caps: [] — generational EntityId, dense Pool<T>, deterministic systems (deps: core, math)
physics/   caps: [] — collision and kinematics (deps: core, math, ecs)
platform/  OS host boundary — clock, path resolution, window/input pump (deps: core)
render/    render.api, primitives, sorted DrawQueue, NullRenderer/RecordingRenderer (deps: core, math)
demo/      composition root and smoke binary (entry: demo.main)
```

## Requirements

- Blood `0.0.27` (pinned in `workspace.blood`)
- Windows x86-64 native build: LLVM (`clang`, `lld-link`), MSVC Build Tools (C++ desktop workload), Windows 10/11 SDK

## Commands

```powershell
blood check
blood test
blood lint
blood build demo.main -o engine-demo.exe
.\engine-demo.exe
```

## Status

- **Milestones 0–1:** complete (`core`, `math`, `ecs`, deterministic headless tests).
- **Milestone 2:** Phase 2A inspection ([docs/RENDER_NOTES.md](docs/RENDER_NOTES.md)) and headless/native-build `platform` + `render` slice complete; live Windows 3D backend next.
