# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AgentQ-bot/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AgentQ-bot/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine: iterative-deepening alpha-beta with a
transposition table, capture quiescence, a crowning extension,
killer/history ordering and late-move reductions, sized by a fixed
14,000-node budget per move so replays match. Evaluation: material
(man 100, king 300), piece-square terms, mobility, runaway men, and a
captureless-run term that steers toward the 40-ply draw when behind.
Packed `main.py` is 3,709 bytes.

Local self-play (no Docker grade available): 10-0 vs a greedy
most-captures baseline; W6 D4 L0 vs a house-style depth-6 alpha-beta
(king 130); W3 D3 L2 vs the same at depth 8. A mock-env run completed
two games with no illegal moves and identical moves across two runs.

## Run it

```sh
MAKEFUN_ENV_URL=<env-url> python3 -P -s main.py
```
