# Matches against Stockfish 19

Settings: `UCI_LimitStrength` at the listed `UCI_Elo`, 50 ms per move, 1 thread, 16 MB hash.
The model plays its top legal move (no search), sampling its first 8 plies at temperature 0.5
for opening variety, with the repetition filter on (`--avoid-repetition`). Colours alternate,
games are capped at 400 plies. Elo is the maximum-likelihood rating over all games.

    uv run play.py weights/pawn-1m --levels 1600 1900 2200 --games 200 --avoid-repetition

## Final model (180M positions), 200 games per level

| Stockfish UCI_Elo | Win | Draw | Loss | Score | Performance |
|---|---|---|---|---|---|
| 1600 | 154 | 28 | 18 | 0.840 | 1888 |
| 1900 | 111 | 57 | 32 | 0.698 | 2045 |
| 2200 | 75 | 71 | 54 | 0.552 | 2237 |

Estimated Elo on Stockfish's UCI_Elo scale: **2109**.

## Earlier model (60M positions), same settings

| Stockfish UCI_Elo | Win | Draw | Loss | Score | Performance |
|---|---|---|---|---|---|
| 1600 | 150 | 29 | 21 | 0.823 | 1866 |
| 1900 | 104 | 53 | 43 | 0.652 | 2009 |
| 2200 | 68 | 71 | 61 | 0.517 | 2212 |

Estimated Elo: **2073**.

## Why these numbers overstate strength

Most draws are threefold repetitions, and most of those happen in positions where the model is
losing: limited-strength Stockfish fails to convert and repeats. Final positions of repetition
draws, evaluated by full-strength Stockfish at depth 16 (60M model, 100 games per row):

| Opponent | Model winning (> +150 cp) | Roughly equal | Model losing (< −150 cp) |
|---|---|---|---|
| 2200, no filter | 4 | 11 | 26 |
| 2200, filter | 0 | 6 | 16 |
| 2500, no filter | 3 | 11 | 37 |
| 2500, filter | 1 | 7 | 31 |

So the Stockfish-scale Elo is inflated by draws the opponent gives away, and it is not comparable
to Lichess or FIDE ratings. Comparisons between our own models under identical settings are fair.
