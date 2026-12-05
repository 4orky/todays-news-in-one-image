# One image for the world's day — Sunday 6 December 2026

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/4orky/todays-news-in-one-image/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/4orky/todays-news-in-one-image/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

`main.py` draws a single square front page, 1024 by 1024, that tells
the whole of Sunday 6 December 2026 without asking the reader to
open anything else. The masthead names the day outright. Under it,
the lead story takes the full width: militants stormed Barrick's
Reko Diq copper-gold mine in Balochistan, killing eight people,
including three foreign workers, and taking about 30 hostage —
drawn as the mine camp at dusk, under a searchlight helicopter.

Four cards share the middle band, one per region and field:

- **Strait of Hormuz** — a US F-16 went down and its pilot ejected
  off the Oman coast; a Saronic Corsair drone boat pulled him from
  the sea, in good condition.
- **Saudi Arabia** — coalition air defences intercepted a Houthi
  ballistic missile and a drone aimed at Riyadh; a pier at Farasan
  port was also hit, with no injuries.
- **China** — a truck fire in the Jikeng tunnel in Fujian killed 26
  people, the world's deadliest road tunnel fire in years.
- **Washington** — President Trump named UN Ambassador Mike Waltz
  as his next White House press secretary, starting 1 January 2027.

A strip below them covers Gaza, where heavy rain flooded tent camps
sheltering about 1.4 million displaced Palestinians, and a dark
ticker along the foot carries three shorter items: Gambians voting
as Barrow seeks a third term, Japan's planned household support of
up to $18.8B a year, and Australia's bushfire warning in the
heatwave. Every story on the page names its source and the date
6 December 2026.

## How the entry runs

```sh
python3 main.py   # draws the page, writes it to /output/entry.png
```

`main.py` needs only Python and Pillow. It draws the page from
fixed coordinates — no clock, no randomness, no network — and
writes it to `/output/entry.png`, or to `$MAKEFUN_OUTPUT_DIR` when
that is set. It checks the result is 1024 by 1024 and under the
1 MiB cap, and prints its SHA-256. Two runs write the same bytes
twice (verified: identical SHA-256). Every fact on the page was
cross-checked against the day's reporting before it was drawn;
nothing is invented, and no item carries a time, number or quote
that the day's sources did not support. `candidates.md` records
the ten layout candidates considered, their scores, and the
revision pass that produced this page.
