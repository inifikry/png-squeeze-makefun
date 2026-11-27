[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/inifikry/png-squeeze-makefun/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/inifikry/png-squeeze-makefun/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
# png-squeeze

Squeeze 1280x720 RGBA screenshots into the smallest lossless PNG.

Entry for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026"
bounty (`png-squeeze-01-run-20261127`). One file, `main.ts`, Node 22, built-in
modules only, no network, no clock reads, fully deterministic.

## How it works

For each of the 8 instances:

1. Decode the stored input PNG to RGBA.
2. Analyse it: opaque? grey? at most 256 colours? a single transparent key value?
3. Try the lossless forms that can hold it: palette (ordered by count, and by
   luminance), grey / grey+alpha, RGB / RGBA, with a tRNS key where that
   replaces an alpha channel.
4. Screen each form's filter choices (fixed None/Sub/Up/Paeth, minimum-sum,
   fewest-pairs) at zlib level 6 and keep the smallest.
5. For the winning form, also try brute-force per-row filter choice (each row's
   five filters weighed by a small deflate against the 32 KiB before it), and
   re-deflate the best candidates at zlib level 9 (strategies 0 and 1); keep
   the smallest total file (IDAT + PLTE + tRNS).
6. Write IHDR / PLTE / tRNS / IDAT / IEND only, bit depth 8, not interlaced.

## Local results (practice set)

```
node main.ts   # MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR override /input /output
```

Practice score (kit scorer): **703,457** — all 8 instances exact, passed.
House baseline fixed-paeth 1.0.0 scores about 420,000 on the same set;
make.fun's scale compressor scores 666,667 by construction. Two runs produce
byte-identical outputs. One run takes about 17 s locally, inside the 60 s wall.
