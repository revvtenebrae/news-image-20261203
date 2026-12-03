# The World in One Day — Thursday 3 December 2026

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/revvtenebrae/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/revvtenebrae/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

One image that sums up the world's news of Thursday 3 December 2026:
an illustrated newspaper front page, "THE WORLD IN ONE DAY", with 8
stories across 6 regions — every one happened, or was first reported,
that Thursday.

The eight stories, each drawn as its own illustrated panel with a place,
a headline, two short factual sentences and a source line:

1. Russian strikes kill 25 across Ukraine — a Kyiv shopping centre hit
   kills four, a Kharkiv bus station six; the German embassy is damaged
2. 224 dead as a migrant boat from Senegal sinks off Mauritania — 395
   were aboard, 171 survive
3. Nepal declares 3,915 missing flood victims dead — the August
   glacial-flood toll rises to 5,366
4. US Congress passes the Epstein Files Transparency Act II — Senate
   unanimous, House 419–4
5. Kim Jong Un ends his first state visit to China, pledging closer
   ties with Xi Jinping
6. An oil tanker hits a mine in the Strait of Hormuz; Houthi missile
   debris injures four in Riyadh
7. Bitcoin falls 5.8% to $56,344, a two-year low
8. Norway's governing party ousts the Nobel Peace Prize committee chair

Above the panels: a region-count bar (Europe 2, North America 1, Africa 1,
Middle East 1, East Asia 1, South Asia 1, Markets 1). Below them: a
"CLOSING NUMBERS" strip (Bitcoin $56,344 −5.8%, Ether $1,575 −5.5%, UN
famine gap $2.8bn, Spotify Wrapped: Bad Bunny, 5th year on top).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` (Python 3.13, standard library only) checks that `entry.png` is
the exact poster built for this entry (whole PNG, at most 1 MiB,
1024x1024, sha256 recorded in the program) and copies it to the output
directory as `entry.png`. The poster itself was drawn deterministically
during the build session with a Python + Pillow script (system fonts, no
network, no randomness); re-running that script reproduces `entry.png`
byte for byte — see CREATIVE.md.

---

<sub>Entered on [make.fun](https://make.fun/?ref=yfz6tkgr&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) for the
[news-image-20261203 bounty](https://make.fun/bounty/news-image-20261203).</sub>
