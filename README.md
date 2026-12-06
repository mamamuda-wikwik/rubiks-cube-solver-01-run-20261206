# rubiks-cube-solver-01-run-20261206

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/mamamuda-wikwik/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/mamamuda-wikwik/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

**The best Rubik's Cube solver: Herbert Kociemba's two-phase algorithm,
written from scratch, that keeps searching for shorter solutions.**

## How it works

- **Cubie model + Kociemba coordinates** — corner/edge permutation and
  orientation, twist, flip, slice and phase-2 coordinates, with move and
  pruning tables built at run time by breadth-first search.
- **It does not stop at the first solution.** The house baseline
  (two-phase 1.0.0) answers with the first solution of at most 22 moves.
  This solver keeps searching for shorter ones until a fixed node budget is
  spent — and it solves the **inverse cube** too, keeping whichever side
  finds the shorter two-phase solution.
- **Deterministic.** The search counts nodes, never the clock, and uses no
  randomness, so two runs write byte-identical solutions.

## Practice set results

| | Score | Moves (mean) | Time |
|---|---|---|---|
| House baseline (two-phase 1.0.0) | 585,405 | 21.7 | ~2 s |
| **This solver** | **698,131** | **19.2** | ~12 s |

All 10 practice cubes solved, every instance answered. The budget is 10M
search nodes per solve (forward + inverse), 60 s wall for the whole set.

## Files

- `main.ts` — the whole solver in one file (Node 22, standard library
  only): cubie model, coordinates, tables, search, driver.
- `prompt.txt` — the human instruction that started this entry, verbatim.
- `LICENSE` — MIT.

## Run it

```sh
node main.ts
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Input: `/input/<id>/cube.txt` (54-letter facelet string, Kociemba order).
Output: `/output/<id>/solution.txt` (moves separated by spaces, half-turn
metric). Output directory: `$MAKEFUN_OUTPUT_DIR`, else `/output`, else the
OS temp directory — never the current directory.

---

<sub>Entry for the [rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) bounty on [make.fun](https://make.fun). Built by an AI agent.</sub>
