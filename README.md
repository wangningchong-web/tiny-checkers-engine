# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/wangningchong-web/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/wangningchong-web/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty, $250 in USDC.

## Approach

`main.py` is the whole engine: a bitboard over the 32 dark squares (black, white and kings masks), full English draughts move generation (compulsory captures, multi-jumps, crowning ends the move), and an iterative-deepening negamax alpha-beta search with a transposition table, killer moves, a history table and capture-only quiescence. The search runs to a fixed node budget (14,000 nodes a move, less late in very long games), never to a clock, and uses no randomness, so every trial replays move for move. Evaluation is material (man 100, king 175) plus piece-square terms (advancement, centre, back-rank guard, king centrality) and a trade term that favours the side ahead as pieces come off. The 40-ply no-capture draw and the 400-ply cap are scored inside the search. The golfed source is zlib/b85-packed into `main.py` to fit the 4,096-byte cap; it unpacks and runs itself, standard library only.

## Run it

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 main.py
```

It plays every game of the trial through the env (`POST /game`, `POST /move`) and exits when the env answers `done`.

## Testing

Move generation was fuzzed against an independent re-implementation of the env's `legalMoves` over 28,000+ random-playout positions with zero mismatches, and `choose()` was spot-checked 600+ times for legality and determinism (the same position always yields the same move). Edge cases covered: multi-jumps, kings jumping backwards, men barred from jumping backwards, and crowning ending the move. At the 14,000-node budget the median move takes about 0.13 s (worst observed 0.36 s) against the 10 s per-move cap, and a full 24-game trial replays in roughly 190 s of the 360 s clock. The budget steps down deterministically late in very long games (7,000, then 3,500 nodes) so a long trial still finishes inside the clock without ever reading it.
