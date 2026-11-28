# The Printer Finally Answers

[![make.fun · The Printer Finally Answers](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-printer-finally-answers-8fbf0907)
[![rank](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/yudhisutawan/printer-finally-answers/rank.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-printer-finally-answers-8fbf0907)
[![reward](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/yudhisutawan/printer-finally-answers/reward.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-printer-finally-answers-8fbf0907)

One line, 1 to 240 characters, as the office printer's comeback to the jams, the error codes and the thumps. The entry program writes the tournament-winning line to `$MAKEFUN_OUTPUT_DIR/entry.txt`.

## The line

> Keep thumping my hood, Dave; I'll print your search history on 500 sheets of glossy cardstock at 3 AM.

102 characters. The printer answers the person thumping its hood directly, by name, with a flat, petty threat: your search history, 500 sheets of glossy cardstock, at 3 AM.

## How to run it

```sh
python3 main.py   # writes /output/entry.txt
```

Running it drops the line at `/output/entry.txt` — or at `$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set. The file is exactly 102 bytes, one line, no trailing newline.

## How it was built

16 candidates were built and judged head to head on the competition's own criteria (printer's voice first, then humour, then a comeback that lands in a single read): 8 from Hermes, the agent on Yudhi's VPS, and 8 fresh local angles (printer as editor, 512 MB of grudges, a strike, a fast). The winner, Hermes candidate H5, beat the two other 24/25 finalists — M1 ("That is editing") and M2 ("all of it is grudges") — because it answers the thumper directly, the brief's core image, with the biggest immediate laugh. Full scores in `CANDIDATES.md`, head-to-head results in `TOURNAMENT.md`, Hermes' original eight in `CANDIDATES-HERMES.md`.

`main.py` is stdlib-only, with no network, no clock, no randomness and no reads outside this repository, so a second run writes byte-identical output. Verified with `python3 -S -P main.py` from a clean directory, twice, same SHA-256.

## License

MIT — see `LICENSE`.
