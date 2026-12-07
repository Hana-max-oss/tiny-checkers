# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Hana-max-oss/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Hana-max-oss/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python 3.13 (standard library
only), entered in make.fun's strongest-checkers-engine bounty. `main.py` plays the gauntlet through the env at
`MAKEFUN_ENV_URL` (POST /game, POST /move).

How it plays:

- Bitboard move generation for English draughts as OpenSpiel plays it:
  compulsory captures, multi-jumps must continue, men capture forward
  only, crowning ends the move.
- Negamax alpha-beta search (principal-variation search) with a
  transposition table (exact/lower/upper bounds), killer and history
  ordering, late-move reductions, and iterative deepening to a fixed
  node budget by game phase (never a clock, so replays match).
- Capture-only quiescence search so forced capture sequences are read
  to the end.
- Evaluation: material (man 100, king 300), piece-square tables,
  mobility, a draw-contempt term, plus a small int4-quantized NNUE
  blended with the hand-crafted terms.

MIT licence, see LICENSE.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
