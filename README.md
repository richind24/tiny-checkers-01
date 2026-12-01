# Tiny checkers engine

A checkers engine in at most 4,096 bytes of Python (see `main.py`, built
from the readable `src.py` with the kit's `makefun compress`).

Bitboard negamax with PVS, transposition table, killers/history, LMR and
capture quiescence; iterative deepening on a fixed 9,000-node budget per
move, so replays are deterministic. Plays the house gauntlet through the
env at `MAKEFUN_ENV_URL`. Python 3.13, standard library only.
