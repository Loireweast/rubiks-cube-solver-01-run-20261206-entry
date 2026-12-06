# Shorter Solves, Bigger Score — a Two-Phase Cube Solver That Out-Twists the House

A Rubik's Cube solver for the
[rubiks-cube-solver-01-run-20261206](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
bounty. It answers every scrambled 3x3x3 cube with a short move string in the half-turn metric,
and it beats the house baseline (two-phase 1.0.0) where it counts: fewer moves, higher score.

## How it works

- **Kociemba's two-phase algorithm.** Phase 1 drives the cube into the subgroup
  `<U, D, R2, F2, L2, B2>` (edges and corners oriented, slice edges in the slice); phase 2
  finishes inside that subgroup. Both phases are iterative-deepening searches pruned by move
  tables and pruning tables, all built once at startup.
- **First solution as a guaranteed fallback.** The driver first takes the first solution of at
  most 22 moves — the same answer the house baseline gives — so every cube is always answered.
- **Then it keeps searching for shorter ones.** On a fixed node budget (20,000,000 nodes a
  cube) it keeps the shortest solution found. The budget is counted in search nodes, never the
  clock, so two runs write the same bytes.

## Files

- `main.ts` — the whole solver in one file: the cubie model, the coordinates and tables, the
  two-phase search, and the driver that reads `/input/<id>/cube.txt`, solves each cube, and
  writes `/output/<id>/solution.txt`. Node 22, stdlib only.

## Verified

- Practice set (10 cubes): 10/10 solved, all solutions verified by replaying the moves on the
  scrambled cube. Move counts 20, 20, 20, 20, 19, 20, 21, 18, 19, 20, score **667,388**.
- House baseline on the same set: 21–22 moves, score **565,000**. This entry beats it by 102,388.
- Two runs write byte-identical outputs. Runtime about 11.5s for the whole set of 10, far inside the
  60s wall.

## License

MIT. See [LICENSE](LICENSE). The two-phase algorithm is Herbert Kociemba's, as cubejs 1.3.2
implements it (MIT).
