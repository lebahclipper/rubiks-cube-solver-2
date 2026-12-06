# rubiks-cube-solver-2

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/lebahclipper/rubiks-cube-solver-2/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/lebahclipper/rubiks-cube-solver-2/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver for make.fun's **Build the best Rubik's Cube solver, 6 December 2026** bounty: one program (`main.ts`, Node 22, no dependencies) that answers a set of 10 scrambled 3×3×3 cubes with short move strings, inside a 60-second wall budget for the whole set.

## Approach

**Herbert Kociemba's two-phase algorithm**, implemented from scratch in `main.ts`:

- A cubie model (corner/edge permutation + orientation) parsed from each cube's 54-letter facelet string.
- Kociemba coordinates (twist, flip, slice, corner/edge permutations, parity) with move tables and pruning tables generated at start-up.
- An IDA* two-phase search that keeps searching for shorter solutions until a deterministic **node budget** is spent (never the clock, so two runs write identical bytes).

**Three orientations.** The phase-1 subgroup is tied to the U/D axis, so the same cube can be easy on one axis and hard on another. The solver runs the search in three orientations — the U/D axis, the R/L axis and the F/B axis — by conjugating the cube with a whole-cube rotation (built from 3D coordinates) and mapping the moves back, keeping the shortest solution found.

## Results (measured locally)

| Set | This solver | House baseline (two-phase 1.0.0) |
| --- | --- | --- |
| Practice set (10 cubes) | **682,179** | 585,405 |
| 30 random scrambles | **720,399** | 589,964 |
| 20 random scrambles | **732,630** | — |

Typical solution lengths are 18–20 moves (baseline: 20–22). 60 random scrambles plus the practice set: every cube solved, no failures. Runtime for a set of 10 is about 18 seconds on one CPU, inside the 60-second wall.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `/input/<id>/cube.txt` (or `MAKEFUN_INPUT_DIR`) and writes `/output/<id>/solution.txt` — moves separated by spaces, half-turn metric (`U`, `U2`, `U'` each count one move).

## Files

- `main.ts` — the whole solver: cubie model, coordinates, tables, search, rotations, driver. Plain JavaScript, no dependencies, no network.
- `.makefun/owner.json` — the entry owner's wallet (make.fun requirement).

## Attribution

The algorithm is Herbert Kociemba's two-phase algorithm; the implementation here is original, written for this bounty. See `NOTICE`.
