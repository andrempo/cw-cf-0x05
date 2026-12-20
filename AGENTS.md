# Repository Guidelines

## Project Structure & Module Organization

This repository is the Pacman clockface component (`cw-cf-0x05`) for the
Clockwise firmware. Source and headers live at the repository root:

- `Clockface.h` declares the `Clockface` class interface. `Clockface.cpp`
  implements the core lifecycle (constructor, destructor, `setup`, `update`
  game loop, clock display, and `directionDecision`).
- `clockface_map.cpp` handles map operations and rendering: `drawMap`,
  `resetMap`, `nextBlock`, `turnRandom`, food drawing, death/respawn logic.
- `clockface_pathfinding.cpp` contains BFS pathfinding: `bfs`,
  `findShortestPath`, `findPathTo`, `superFoodReachable`, `nearestGhost`.
- `clockface_ai.cpp` implements Pacman and ghost AI: flee/safety scoring,
  tiered decision logic, `ghostDirectionDecision`, `pinkyAmbushTarget`,
  and movement helpers (`canMove`, `isAtGridJunction`, `isValid`).
- `pacman.*` and `ghost.*` contain sprite state, animation, and movement AI.
- `assets.h` and `hour_font.h` hold bitmap and font data; keep generated or
  large visual data separate from behavior code.
- `CMakeLists.txt` registers this component with ESP-IDF. PlatformIO
  auto-discovers all `.cpp` files via `SRC_DIRS "."` — no explicit listing
  needed when adding new source files.
- `openspec/` contains active and archived change proposals and specifications.

## Build, Test, and Development Commands

This component is built as part of the Clockwise ESPHome firmware rather than
as a standalone executable. From the firmware project root (`clockwise-esphome/`), use:

- ESPHome: `uv run esphome compile clockwise.yaml`

The component is included only when `CONFIG_CLOCKFACE_PACMAN` is enabled.

There is no committed unit-test runner or formatter in this component. Verify
changes through the parent firmware build and, for animation or movement
changes, on the target device or its supported simulator.

## Coding Style & Naming Conventions

Write C++ consistent with the existing code: two-space indentation, opening
braces on the declaration line, and concise methods. Use `PascalCase` for
classes (`Pacman`, `Ghost`), `camelCase` for methods, and leading underscores
for instance fields (`_direction`, `_startX`). Keep sprite dimensions and
shared constants in headers. Prefer explicit `Direction`/`State` values over
raw integers, and avoid unrelated formatting churn.

## Testing Guidelines

Exercise changed behavior in the full firmware build. Check movement at grid
boundaries, sprite orientation in all four directions, collision/state
transitions, and redraw cleanup. When fixing a regression, add or update the
relevant `openspec/changes/<change-id>/` task or spec when the project’s
spec-driven workflow applies.

## Commit & Pull Request Guidelines

Recent history uses short imperative subjects, commonly Conventional Commit
style such as `fix: ghost and pacman bugs`; follow that pattern (`fix:`,
`feat:`, `refactor:`). Keep commits focused. Pull requests should state the
user-visible behavior change, identify relevant clockface/device testing, link
the issue or OpenSpec change when available, and include screenshots or a
short recording for visual animation changes.
