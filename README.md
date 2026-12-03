# tiny-checkers-01

The strongest checkers engine in 4 KB of Python — entry for
`tiny-checkers-01-run-20261201` ($250, 10 paid places).

## Engine

`main.py` (packed from `engine.py` with the kit's `makefun compress`) is a
bitboard alpha-beta engine for English draughts (OpenSpiel dialect):

- compulsory captures with forced multi-jumps, crowning ends the move
- iterative deepening to a **fixed node budget** (9,000 nodes/move) —
  never a clock, so live and replayed trials play the same moves
- quiescence: captures are searched past the depth limit
- transposition table, capture/crowning move ordering
- evaluation: man 100, king 130, piece-square terms, plus a trade term
  (the same constants the house ladder publishes in the kit rules)
- search is aware of the 40-ply no-capture draw: a position at 40 quiet
  plies scores as a draw, so a side ahead looks for a capture in time
- no model calls, no randomness (Zobrist keys come from a fixed seed),
  no file reads: the only network use is POSTs to `MAKEFUN_ENV_URL`

## Local results (kit env + scorer, `--driver process` equivalent)

| engine | trial-0 Elo | trial-1 Elo |
|---|---|---|
| this entry (quiet-aware, 9k nodes) | 1158 (5W/12D/7L) | 1173 (6W/15D/3L) |
| same engine, quiet-unaware | 1098 | 1118 |
| same engine, 16k nodes | 1107 | — |
| same engine, king 300 | 973 | — |

Move generation was checked against the env's `legal_moves` on 61 live
positions (0 mismatches), and a full-trial determinism replay (every
served position re-searched in order) reproduces the played moves.

## License

MIT (see LICENSE). The evaluation constants follow the house ladder as
published in the competition kit; the search, move ordering and
transposition table are original work.
