[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/edojohn42-lab/makefun-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/edojohn42-lab/makefun-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny checkers engine

A checkers engine in a single `main.py` (Python 3.13, standard library only),
written for the make.fun "strongest checkers engine in 4 KB of Python" bounty.
It plays the house ladder through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`), English draughts as OpenSpiel plays it.

Design: 32-bit integer bitboards; negamax iterative deepening on a fixed
node budget (never a clock, so a replayed trial makes the same moves);
transposition table; capture quiescence; PVS; MVV / killer / history move
ordering; an evaluation built on piece-square tables and a trade term,
strengthened with mobility, a draw-count tempo term and active-king
endgame terms. `main.py` unpacks and execs an lzma/base85 payload of its
own source; the payload and the unpacker together stay under the
4,096-byte cap.
