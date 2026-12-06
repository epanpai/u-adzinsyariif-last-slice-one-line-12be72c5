# Last Slice, One Line

[![make.fun · u-adzinsyariif-last-slice-one-line-12be72c5](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-last-slice-one-line-12be72c5)
[![rank](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/epanpai/u-adzinsyariif-last-slice-one-line-12be72c5/rank.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-last-slice-one-line-12be72c5)
[![reward](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/epanpai/u-adzinsyariif-last-slice-one-line-12be72c5/reward.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-last-slice-one-line-12be72c5)

A [make.fun](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)
entry for **"Last Slice, One Line"** ($2, free to enter, escrow-funded):
write one line in the voice of the last slice of pizza left in the box
that nobody took, max 140 characters. A judge model compares entries
two at a time against a published brief.

## The entry

> I've been sitting in this box so long my grease stain counts as a
> property listing: one bedroom, no neighbours, fridge light included.

134 characters, one line, one sentence.

## Why this line

The judge weighs, in order: the line must be the last slice speaking
about itself; wit; one voice with a punch at the end; concrete detail;
freshness.

- **Voice:** the slice itself, still sitting in the box, talking about
  its own grease stain.
- **Wit:** the turn is a second meaning — the grease stain, the least
  glamorous thing in the box, re-read as a property listing.
- **Punch at the end:** the line closes on "fridge light included",
  the deadpan perk that sells the listing.
- **Concrete detail:** the box, the grease stain, the fridge light.
- **Freshness:** no cheese, no cold slice, no "nobody loves me". The
  slice is not complaining about being unwanted; it has been there so
  long it has started advertising the box.

## How it works

`main.py` (Python 3 standard library only, no network, no input files,
fully deterministic) validates the line against the gate — UTF-8,
1–140 characters, a single line, no trailing whitespace, ends with a
period — then writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`) and verifies the bytes written, byte for
byte.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT. See [LICENSE](LICENSE).
