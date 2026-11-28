# PNG Squeeze — lossless PNG recompressor for make.fun

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/kinoy-1/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/kinoy-1/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Entry for the [PNG Squeeze bounty](https://make.fun/bounty/png-squeeze-01-run-20261127)
($100, 50 places) — squeeze 8 screenshots of 1280×720 RGBA into the smallest
lossless PNG, beating make.fun's own fixed-paeth 1.0.0 house baseline.

Referral: [make.fun](https://make.fun/bounty/png-squeeze-01-run-20261127?ref=qzezv1jd)

## How it works

`main.ts` (Node 22, no dependencies) reads `/input/<id>/image.png` for the
8 instances and writes `/output/<id>/image.png` for each, inside one 60 s
wall budget:

1. Decodes the input PNG to raw RGBA with its own decoder.
2. Analyses the image: opaque? grey? at most 256 distinct colours? one
   fully-transparent value usable as a tRNS key?
3. Tries the lossless forms that can hold it exactly: a palette (colour
   type 3, transparent entries first) when it has at most 256 colours, grey
   / grey+alpha (types 0 / 4) when every pixel is grey, RGB / RGBA (types 2
   / 6) otherwise, with a tRNS key instead of an alpha channel when a single
   transparent value qualifies.
4. Screens filter choices per row — every row unfiltered, one fixed filter,
   each row its own by the minimum-sum heuristic, by the fewest-distinct-
   byte-pairs heuristic, or by brute force (each of the five filters
   compressed by zlib after the 32 KiB written before it) — weighing every
   choice with an actual zlib run plus its PLTE / tRNS chunk bytes, and
   keeping the best two candidates.
5. Re-encodes each kept candidate at zlib level 9 under four settings and
   keeps the smallest stream.

Everything is deterministic: fixed work per image size, no clock, no
randomness, no reads outside `/input`, `/bot` and `/tmp`.

## Local results (practice set)

| instance | theme | result | house baseline (fixed-paeth) |
|----------|-------|--------|------------------------------|
| i001 | flat | 12,496 | 25,099 |
| i002 | rich | 51,852 | 59,994 |
| i003 | alpha | 106,527 | 107,297 |
| i004 | grey | 105,605 | 159,860 |
| i005 | flat | 16,552 | 30,157 |
| i006 | rich | 178,606 | 203,550 |
| i007 | alpha | 60,890 | 78,176 |
| i008 | grey | 24,897 | 44,018 |
| **total** | | **557,425** | **708,151 (−21.3%)** |

Practice score with the kit's scorer: **705,542** (passed 1, answered 8/8,
all exact), vs the house baseline's 420,399. Two runs write byte-identical
outputs; a run under the grader's sandbox (uid 65534, Node 22.23.4, read-only
repo, empty output dir) exits 0 with the same bytes.

## License

MIT — see [LICENSE](LICENSE).
