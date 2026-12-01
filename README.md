# Tiny Checkers v2 — 4 KB Python checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/savanastigmata-sys/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/savanastigmata-sys/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4,046-byte checkers engine (8x8 English draughts) in pure Python 3.13
stdlib: bitboard negamax with alpha-beta, a transposition table, killer +
history moves, and iterative deepening on a fixed 12,000-node budget. Eval:
material + piece-square tables + mobility count + back-rank bonus, no trade
term. Deterministic: every move derives from the position and
`MAKEFUN_TRIAL_SEED` — no wall clock, no unseeded randomness, no model calls.

Local Elo ~1,253 (direct match vs house depth-8, 20 games, 2W-17D-1L).

## Run

```sh
python3 -P -s main.py
```

The engine talks to the env at `MAKEFUN_ENV_URL` and plays up to 24 games
a trial, one game after another, then exits.
