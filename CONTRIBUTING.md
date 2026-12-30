# Contributing to marrow

`marrow` is an open-source game engine written in [Blood](https://github.com/anomalyco/blood) (`0.0.27`). Bug reports, tests, docs, and focused pull requests are welcome.

Because Blood is early pre-alpha (`0.0.x`), keep changes small, well-tested, and grounded in the installed compiler's actual docs (`blood guide`, `blood map`) rather than assumptions from Rust, Zig, or C++.

## Prerequisites

- Blood `0.0.27` (matching `workspace.blood`)
- Primary target: Windows 10/11 x86-64 with LLVM (`clang`, `lld-link`), MSVC Build Tools, and Windows SDK
- Linux x86-64 support is planned (isolated to `platform` and backend glue in `render`)

## Workspace Boundaries

Respect the package capabilities and dependency direction:

- `core`, `math`, `ecs`, `physics` must remain `caps: []` and 100% OS-agnostic (no Win32 APIs, FFI, hardcoded `\`, or drive letters; use canonical `/` virtual asset paths).
- `platform` is the only package allowed OS-specific clock, filesystem path, window, and audio host adapters.
- `render` owns backend-agnostic draw commands, primitives, sorting, `NullRenderer`, and live GPU backends. `core`, `math`, `ecs`, and `physics` must never depend on `render` or `platform`.
- `demo` is the composition root wiring concrete `provide` layers.

See `docs/CONVENTIONS.md` for math/coordinate conventions (right-handed `+X/+Y/-Z`, column-major `Mat4`, `[0, 1]` clip depth, meters/seconds/radians) and `AGENTS.md` for verified Blood `0.0.27` idioms.

## Code & Design Rules

- Keep files small and single-purpose (~100-250 lines where practical).
- Do not add external C dependencies without opening an issue first; prefer pure Blood and Blood's first-party packages.
- Do not weaken tests, skip capability boundaries, or leave stubbed code presented as finished.
- Agent-assisted PRs are fine as long as the contributor verifies every change and meets the checks below.

## Testing & Verification

Every PR should run from the workspace root and pass:

```sh
blood check
blood test
blood lint
```

- Confirm new tests actually ran (`executed > 0`, not only cached results).
- Keep `blood lint` at `0` findings.
- For changes touching `platform`, `render`, or `demo`, also run `blood build` and verify the built binary starts cleanly (and fails cleanly on invalid inputs).
- Write headless tests for core subsystems using `std.Tape` (property/determinism tests), `std.sys.MemFs` (assets/level loading), `std.sys.Clock.Fixed` (timing), and `NullRenderer` / `NullAudio` so logic stays verifiable without a GUI window.

## Pull Requests & Issues

- Keep each PR focused on a single concern or small vertical slice.
- In your PR description, include:
  - What changed and why
  - Exact `blood --version`
  - Commands run and summary of results
  - Any Blood pre-alpha compiler/linker quirks or workarounds encountered
- For bug reports, include your OS, `blood --version`, exact command/input, minimal reproduction, and full error output.

## License

By contributing, you agree that your contributions are licensed under the repository's `LICENSE` (MIT).
