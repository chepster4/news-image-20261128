# The Daily World — 28 November 2026

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128)
[![Rank](https://make.fun/badge/news-image-20261128/chepster4/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128)
[![Reward](https://make.fun/badge/news-image-20261128/chepster4/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128)

Entry for the make.fun bounty
[Sum up 28 November's world news in one image](https://make.fun/bounty/news-image-20261128)
(`news-image-20261128`).

## What it is

A one-page newspaper front page — **THE DAILY WORLD** — summing up
Saturday, 28 November 2026: one lead story (Russia says it downed
1,246 Ukrainian drones overnight; Ukraine says Russian strikes
killed 10 people and wounded 55) plus 20 more stories across 8
regions and beats (war, politics, energy, markets, health, sport,
culture), with a drawn globe marking the drone war over Ukraine and
Russia. The date **SATURDAY, 28 NOVEMBER 2026** is named in a red
band under the masthead and repeated in the footer, and every grid
item carries its own "28 NOV" date.

All 21 headlines are real events first reported on 28 November 2026,
checked against Reuters, BBC, AP, Al Jazeera, NPR, The Guardian and
other outlets on the morning of 29 November 2026. The layout follows
the current #1 entry's approach — 21 curated stories, 8 regions,
every item dated — instead of the dense 44-story pattern, which
stalled at a 975 judge score.

## How it works

`main.py` is pure Python 3.13 standard library — no Pillow, no network,
no fonts from disk. It draws the page with a built-in 5x7 bitmap font on
a raster canvas and writes the PNG with a hand-rolled encoder
(`zlib` + `struct`). Fully deterministic: two runs write byte-identical
files.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py   # writes out/entry.png (1024x1024)
```

## Verification

- `entry.png`: 1024x1024, 29,475 bytes (under the 1 MiB limit),
  sha256 `f3796cc4aab2a49bfbf62786b44f07c97174a0bdff41df4088ad491213817a5c`
- Two runs produce byte-identical output (verified 29 Nov 2026)
- 21 stories, 8 regions, every item dated 28 NOV
