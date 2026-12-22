# Sudoku SportWatch

6 x 6 Sudoku for round SportWatch screens. The first page selects EASY, MEDIUM or HARD; the game page shows the grid, a timer and a Clear button, marks conflicting numbers in red and shows a victory card with the final time. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`) |
| System modules | `@system.router` |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/level/level.js` | Start page: difficulty selection, passes `selectedLevel` (1 to 3) |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Board generation, taps, conflict check, win check, timer |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Grid, Clear button, victory card |
| `entry/src/main/js/MainAbility/common/sudoku_engine.js` | Helper versions of the validity, conflict and win checks. Not imported by any page |
| `entry/src/main/js/MainAbility/common/images/medal.png` | Victory medal |

## How the game works

| Item | Detail |
|---|---|
| Board | Flat array of 36 cells `{ value, isFixed, isError }`; 0 is empty. Row = `floor(i / 6)`, column = `i % 6`, blocks are 2 rows x 3 columns |
| Generation | `fillGrid` fills a full grid by backtracking with shuffled digits |
| Difficulty | Each cell stays visible with probability 0.6, 0.45 or 0.3, so the number of clues varies |
| Input | A tap cycles a non-fixed cell through 1 to 6, then empty |
| Win | All cells filled and no `isError` |

- Puzzles are not checked for a unique solution; any grid without conflicts wins. `solution` is stored but not used.
- Conflict and win checks run 50 ms after a tap, on a copy of the board; reassign `this.board` so the UI updates.
- The timer interval is cleared on a win, a new game and MENU, not in `onDestroy`.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator ([Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator)) or a physical device ([Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch)).

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- Game rules live in `pages/index/index.js`; `sudoku_engine.js` is an unused duplicate, so a change there has no effect.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
