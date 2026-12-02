# Tiny checkers engine

A checkers engine in at most 4,096 bytes of Python (see `main.py`, built
from the readable `src.py` with the kit's `makefun compress`).

Bitboard negamax with PVS, transposition table, killers/history, LMR and
capture quiescence; iterative deepening on a fixed 9,000-node budget per
move, so replays are deterministic. A total-node cap of 27,000 per move
stops king endgames from ever blowing the 10 s/move limit, and the move
generator collects quiet moves in the same scan as the capture check.
King 160 (self-play: king 160 beats king 200 by +70 Elo over 20 games).
Local practice trials: 1,138-1,261 Elo across instances, 0 move-generation
mismatches against the env. Plays the house gauntlet through the env at
`MAKEFUN_ENV_URL`. Python 3.13, standard library only.
