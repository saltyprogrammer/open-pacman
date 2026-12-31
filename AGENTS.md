# AGENTS.md

Vanilla JS Pac-Man (canvas 2D). No build, package manager, tests, or lint configured.

## Run
- Open `src/index.html` directly, or serve `src/` (e.g. `python3 -m http.server -d src`). Scripts are classic globals, not ES modules, so order in `index.html` matters: `maze.js -> game.js -> render.js -> main.js`.

## Architecture / gotchas
- `maze.js`: `MAZE_STR` (28x31 chars) parsed into `MAZE` (tile codes: 0 empty, 1 wall, 2 dot, 3 ghost door). Exports to `window`. `y=14` is the wrap tunnel; starts/constants also on `window`. `MAZE` is pristine — never mutate it; `createGame()` copies it to `game.grid`.
- `game.js`: pure state/rules (`createGame`, `update`), no DOM. Movement only turns/eats at integer-aligned cells (`aligned()`); speeds (0.125, 0.1 cells/frame) are chosen so actors land on integer cells. Pac-Man cannot pass doors (`3`); ghosts can. Keep this in mind before changing speeds/movement.
- `render.js`: `draw(ctx, game, frame)` reads `game.grid`, not `MAZE`; `TILE=20` matches canvas 560x620 (28x31).
- `main.js`: RAF loop, overlay/start/restart, Arrow-key input; win/loss overlay triggers on `game.state` becoming `won`/`lost`. Global functions are shared across scripts via `window`.
- UI text and comments are Spanish; keep comments Spanish, identifiers English.

## Spec-driven workflow
- Skills live in `.agents/skills/` (`spec`, `spec-impl`), tracked in `skills-lock.json`; source is `Klerith/fernando-skills`. Do not edit them when changing game code.
- Specs go in `specs/NN-slug.md` (currently no `specs/` dir). Workflow config is `specs/.spec-config.yml` (`AutoCreateBranch: true`, `AutoCommitSteps: false` by default); `/spec-impl` only accepts specs whose status means Approved, creates branch `spec-NN-slug`, and pauses for review after each plan step.
- Do not commit automatically unless explicitly asked or `AutoCommitSteps: true`.
