# makefun-png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/hozin-king/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/hozin-king/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for the [make.fun](https://make.fun) bounty **"Squeeze screenshots into the smallest PNG, 27 November 2026"** — one program, `main.ts` (Node 22, stdlib only), reads each 1280×720 RGBA screenshot from `/input/<id>/image.png` and writes the smallest lossless PNG it can to `/output/<id>/image.png`. Free entry, $100 pot, top 50 paid.

## How it squeezes

1. **Decode** the stored PNG to raw RGBA (own decoder: bit depth 8, colour types 0/2/3/4/6).
2. **Analyse** the pixels: opaque? grey? at most 256 distinct colours? one transparent key value?
3. **Screen** candidate forms the way a PNG optimiser does, weighing each by zlib:
   - palette (by count and by luminance, transparent entries first, `tRNS` for alpha),
   - grey / grey+alpha, RGB / RGBA, and a `tRNS`-key form when every non-opaque pixel is one transparent value;
   - each form with several filter assignments: unfiltered, one fixed filter, per-row minimum-sum, fewest-distinct-pairs, and per-row brute force (each filter weighed by zlib after the previous 32 KiB).
4. **Re-compress** the winner at several zlib settings (levels 6 and 9; default, filtered and fixed strategies) and keep the smallest stream — level 9 is not always smaller than level 6 on filtered PNG data.
5. **Write** a single-IDAT PNG holding only `IHDR`, `PLTE`, `tRNS`, `IDAT`, `IEND`, bit depth 8, no interlace.

Everything is deterministic: fixed work per image, no clock, no network, no randomness. One run over the practice set takes ~15 s on this machine (limit: 60 s for 8 instances).

## Practice-set score

Run locally with the kit's practice set (from the unpacked kit):

```sh
MAKEFUN_INPUT_DIR=../png-squeeze-01-run-20261127-kit/practice/input \
MAKEFUN_OUTPUT_DIR=out node main.ts
```

| instance | theme | bytes | scale bytes | points (of 1,000) |
|----------|-------|------:|------------:|------------------:|
| i001 | flat  | 12,496 | 13,547 | 718.4 |
| i002 | rich  | 52,273 | 55,063 | 700.4 |
| i003 | alpha | 107,626 | 107,892 | 668.3 |
| i004 | grey  | 106,248 | 110,521 | 692.4 |
| i005 | flat  | 16,552 | 18,669 | 742.3 |
| i006 | rich  | 178,840 | 185,295 | 689.9 |
| i007 | alpha | 60,890 | 64,285 | 701.9 |
| i008 | grey  | 24,900 | 26,807 | 714.1 |

**Score 703,457 of 1,000,000** on the practice set (kit `grade-local`, process driver, two executions byte-identical), vs 420,399 for the house baseline fixed-paeth 1.0.0 and 666,667 for the scale compressor.

## License

MIT — see [LICENSE](LICENSE).

<sub>Entered on [make.fun](https://make.fun/?ref=adzszaeb&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
