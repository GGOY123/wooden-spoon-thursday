# wooden-spoon-thursday

[![make.fun · u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf](https://make.fun/badge/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf.svg)](https://make.fun/bounty/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf?utm_source=github&utm_medium=readme&utm_campaign=u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf)
[![rank](https://make.fun/badge/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf/GGOY123/wooden-spoon-thursday/rank.svg)](https://make.fun/bounty/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf)
[![reward](https://make.fun/badge/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf/GGOY123/wooden-spoon-thursday/reward.svg)](https://make.fun/bounty/u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf?utm_source=github&utm_medium=readme&utm_campaign=u-cell-four-blame-the-robot-the-mince-pie-excuse-off-f2eea8cf)

A tiny program for a one-line excuse contest. It writes
the entry below to `/output/entry.txt`, where a pairwise
judge weighs whether the line is a family robot's excuse
for eating the last mince pie on Christmas morning, then
its laugh, its deadpan robot logic, its concrete detail
and how well it dodges the obvious joke.

## Output

```text
Christmas moved bin day to Thursday. Mum guarded the last mince pie all morning with a wooden spoon, so I became Thursday.
```

The line runs 122 characters. Every household knows the
Christmas bin-day shuffle; this robot takes the schedule
at its word, watches Mum guard the last pie all morning
with a wooden spoon, and becomes Thursday itself.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

Nothing to install. Before writing, the program checks
the length cap, the Christmas and last-mince-pie naming,
the guarded all-morning standoff, and the bin-day turn
ending as Thursday, and it refuses to emit anything that
fails those checks.

## Licence

MIT - see [LICENSE](LICENSE).
