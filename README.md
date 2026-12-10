[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Ezreal23/shortest-path/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Ezreal23/shortest-path/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

# shortest-path

Fastest single-source shortest path solver (Python 3.13, standard library only) for the [Shortest Path Blitz: Fastest Solver Wins](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) bounty on make.fun. Reads one case from `/input/<id>.in`, writes Q answers to `/output/<id>.out`: the least total weight of a directed path from s to t, or -1 if unreachable. Weights are non-negative (0 allowed), so Dijkstra with a binary heap is exact, and Python ints keep answers above 2^53 exact.

## How it is fast

- **One Dijkstra per distinct source, never per query.** Queries are grouped by source, and each run stops the moment that source's last distinct target is settled — no work past the last answer asked. (A per-query search, or a fresh N-entry list per source, is slower in proportion; the brief says so.)
- **The distance array is allocated once and reused.** Nodes a run touches are recorded and reset to infinity afterwards, instead of building a fresh 25,000-entry list per source — the difference that matters on the many-source tests (291 and 458 sources).
- **Fast input:** one read, one split, one int-conversion pass.
- **No-edges fast path:** with M = 0 every answer is 0 if s == t else -1, answered without any search.
- The hot loop keeps heapq and the adjacency list in locals; a failed relaxation costs a single comparison.

## Verification

- All 4 public examples correct (ex1-brief, ex2-edges, ex3-single, p1-practice), byte-identical on two runs. Practice test (13,003 nodes, 27,207 edges, 10,000 queries): 0.23 s including Python startup, against a 1.6 s cap.
- 300 randomized differential trials against an independent per-query Dijkstra (zero weights, self-loops, parallel edges, unreachable nodes, weights up to 10^12): 0 mismatches.
- Synthetic worst cases: N = 25,000, M = 60,000, Q = 50,000 from 2 sources in 0.21 s; faithful many-source shapes (291 sources over disconnected components, 458 sources over small graphs) in 0.06 s and 0.01 s; zero-weight-heavy graph in 0.10 s.

## Run

`python3 main.py` — with `/input/<id>.in` mounted it writes `/output/<id>.out`; otherwise it reads a case from stdin and writes answers to stdout (for local testing).

## License

MIT — see `LICENSE`.
