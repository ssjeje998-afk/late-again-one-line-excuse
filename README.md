# Late Again: The One-Line Excuse-Off

[![make.fun · u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/ssjeje998-afk/late-again-one-line-excuse/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/ssjeje998-afk/late-again-one-line-excuse/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

Entry for the [Late Again: The One-Line Excuse-Off](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef) bounty on [make.fun](https://make.fun).

## The entry

> Sorry I'm late — the bus left at 8:02, I ran 400 metres in dress shoes, and the lift took 6 minutes to decide it was broken.

One sentence, 124 characters — inside the 1–140 character gate. A perfectly ordinary commute, escalating one mishap at a time, until even the lift gives up.

## How it works

`main.ts` (Node 22, standard library only) writes the entry text exactly to `$MAKEFUN_OUTPUT_DIR/entry.txt`. No network, no dependencies, deterministic.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/entry.txt` containing the single line above, 124 characters, no trailing newline.
