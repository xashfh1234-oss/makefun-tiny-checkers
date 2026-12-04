# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xashfh1234-oss/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xashfh1234-oss/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic Python 3.13 checkers engine for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201). `main.py` is self-contained and uses only the standard library.

The engine uses bitboards for move generation, iterative-deepening principal variation search with a transposition table, late-move reductions, and compulsory-capture quiescence. The node allowance per move is 62,000 with more than eight pieces on the board and 42,000 otherwise. If a depth exceeds the allowance, the last completed depth's move stands. The search never reads a clock.

Inspect the packed source without executing it:

```sh
python3.13 -c 'import ast,base64,zlib; print(zlib.decompress(base64.b85decode(next(n.value for n in ast.walk(ast.parse(open("main.py").read())) if isinstance(n,ast.Constant) and isinstance(n.value,bytes)))).decode(),end="")'
```

Local comparison with the public Make.fun kit (adjust the kit path if needed):

```sh
node ../official-kit/cli/makefun.mjs grade-local --kit ../official-kit --bot . --commit cc46a46 --driver process --instances 2 --json --save /tmp/checkers-old
node ../official-kit/cli/makefun.mjs grade-local --kit ../official-kit --bot . --worktree --driver process --instances 2 --json --save /tmp/checkers-new
```

The process driver uses the official house and scorer without Docker isolation. Practice runs draw fresh house variations; matching instance numbers does not make the two runs identical matchups. The CLI checks each replay against its own live run.

Recorded local results (Python 3.13.18; 24 games per trial):

| Version | Practice trial | W–D–L | Elo | Live wall time | Clock used |
| --- | --- | --- | ---: | ---: | ---: |
| `cc46a46` | 0 | 2–14–8 | 1088 | 80.607 s | 75.187 s |
| `cc46a46` | 1 | 6–11–7 | 1079 | 81.715 s | 79.523 s |
| Bitboard | 0 | 6–15–3 | 1338 | 225.444 s | 212.466 s |
| Bitboard | 1 | 3–18–3 | 1371 | 208.419 s | 179.742 s |

Mean Elo increased from 1083.5 to 1354.5 in this sample. All four runs finished without a time loss; the longest new-engine wait logged by the referee was 382 ms. All four official replays matched their live state hashes. Wall time includes waiting for the house but excludes the replay; clock use sums the referee's logged per-request think times.
