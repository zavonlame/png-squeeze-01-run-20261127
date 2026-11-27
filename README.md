# PNG Squeeze — 27 November 2026

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/zavonlame/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/zavonlame/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG re-encoder for the [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty ($100). It reads one 1280×720 RGBA screenshot and writes the same image again as a PNG, losslessly, in as few bytes as it can.

## How it squeezes

1. **The form.** A palette holds a flat screenshot in a third of the bytes of RGB, and a grey form halves a grey one. The program picks the cheapest exact form for each image: palette (by count or by luminance) when there are at most 256 colours, grey or grey+alpha when every pixel is grey, RGB or RGBA otherwise, with a tRNS key where a single transparent value replaces an alpha channel.
2. **The filters.** Each row gets the filter whose bytes compress best, measured by actually compressing the row (brute force over the five PNG filters, plus the minimum-sum and fewest-pairs heuristics), not by a proxy.
3. **The DEFLATE stream.** A hand-built optimal-parsing DEFLATE: a hash-chain longest-match search, a cheapest-path parse over the filtered bytes, and Huffman tables rebuilt from the parse itself and iterated until they settle. Dynamic, fixed and stored block encodings are measured per block and the smallest is written.

Every pixel decodes back bit for bit, including a fully transparent pixel's colour.

## Results (practice set, kit scorer)

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,920 | 697.5 |
| i002 | rich | 52,710 | 695.2 |
| i003 | alpha | 102,813 | 698.1 |
| i004 | grey | 102,713 | 713.8 |
| i005 | flat | 17,753 | 699.4 |
| i006 | rich | 172,954 | 711.1 |
| i007 | alpha | 64,783 | 661.5 |
| i008 | grey | 25,757 | 692.8 |

**Score 696,146 / 1,000,000, all 8 instances passed (exact, lossless).** The house baseline (fixed-paeth) scores 420,399 on the same set. The program runs in ~35 s on one CPU for the whole set of 8, inside the 60 s wall.

## Running it

Node 22 runs `node /bot/main.ts`. It reads `/input/<id>/image.png` (or `$MAKEFUN_INPUT_DIR/<id>/image.png`) and writes `/output/<id>/image.png` (or `$MAKEFUN_OUTPUT_DIR/<id>/image.png`), creating the output directory itself. Self-contained and deterministic: no network, no clock, no environment as a source of variation — the same input always yields the same output bytes.

## Files

- `main.ts` — the whole program: PNG decoder, form and filter screen, optimal-parsing DEFLATE, PNG writer.
- `LICENSE` — MIT.
