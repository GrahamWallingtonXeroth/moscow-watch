# Changes

_Generated. Do not edit by hand._

**Generated:** 2026-12-04T07:58:36Z
**Since:** 2026-11-27T07:58:36Z

Everything below cleared two thresholds fixed in advance: a minimum observation window of 6 hours, and the indicator's own `material_move`. Smaller or faster wobbles are not reported, because they are noise and reporting them as news is how a tracker loses its reader.

A move is not evidence for a hypothesis. It is a change in a number that would *bear on* one, in a direction stated before the move happened.

## Indicators that moved

| Indicator / leg | Exact contract ID | Deadline (UTC) | Then | Now | Move | Window | Points |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| IMF PortWatch: daily Strait of Hormuz transits | — | — | 2.71 | 1.71 | -1 | 167 h | away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — March 31, 2027 | polymarket:us-iran-hormuz-agreement-by-march-31-2027 | 2027-04-01T03:59:00Z | 44.5% | 23.0% | -21.5 pts | 167 h | away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — January 31, 2027 | polymarket:us-iran-hormuz-agreement-by-january-31-2027 | 2027-02-01T04:59:00Z | 23.5% | 12.0% | -11.5 pts | 167 h | away from H1, H4 |
| Polymarket: Russia-Ukraine ceasefire term structure — April 30, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-april-30-2027 | 2027-05-01T03:59:00Z | 34.5% | 25.5% | -9.0 pts | 167 h | away from H2, H3 |
| Polymarket: US-Iran Hormuz agreement — December 31, 2026 | polymarket:us-iran-hormuz-agreement-by-december-31 | 2027-01-01T04:59:00Z | 11.5% | 4.5% | -7.0 pts | 167 h | away from H1, H4 |
| Polymarket: Russia-Ukraine ceasefire term structure — May 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-may-31-2027 | 2027-06-01T03:59:00Z | 54.0% | 48.5% | -5.5 pts | 167 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — March 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-march-31-2027 | 2027-04-01T03:59:00Z | 25.5% | 20.5% | -5.0 pts | 167 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — June 30, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-june-30-2027 | 2027-07-01T03:59:00Z | 56.5% | 51.5% | -5.0 pts | 167 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — January 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-january-31-2027 | 2027-02-01T04:59:00Z | 17.5% | 13.5% | -4.0 pts | 167 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — August 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-august-31-2027 | 2027-09-01T03:59:00Z | 62.0% | 58.5% | -3.5 pts | 167 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — December 31 | polymarket:russia-x-ukraine-ceasefire-agreement-by-december-31-2026 | 2027-01-01T04:59:00Z | 7.5% | 4.5% | -3.0 pts | 167 h | away from H2, H3 |

- **IMF PortWatch: daily Strait of Hormuz transits** — The project's one counted physical quantity. Updates weekly with roughly a week to ten days of lag, so the newest row is never today, and the lag is printed beside every reading. Counts are currently extraordinarily low, consistent with AIS jamming and dark-vessel behaviour in the strait; this measures observed transits, not all transits.
- **Polymarket: Russia-Ukraine ceasefire term structure** — Read as a ladder, not a price. A parallel shift is sentiment; a change in the shape of the forward hazard curve is news about timing. The far legs have materially less turnover than the near-dated legs; inspect the current per-leg volume printed above before interpreting the shape.

_15 smaller move(s) were observed and deliberately not reported, having failed the window or threshold test._

## Resolution wording and new markets

A change to resolution wording is a material event: the same ticker can silently start meaning something different, and a chart plotted straight through such a change is misleading.

### New markets listed in a tracked series

| Ticker | Title | Closes |
| --- | --- | --- |
| KXZELENSKYPUTIN-29-27JUL01 | Volodymyr Zelenskyy and Vladimir Putin meet before Jul 1, 2027? | 2027-07-01 |
| KXHORMUZWEEKLY-26DEC06-T17 | Will there be more than 17 transit calls through the Strait of Hormuz from Nov 30, 2026 to Dec 6, 2026? | 2026-12-08 |
| KXHORMUZWEEKLY-26DEC06-T18 | Will there be more than 18 transit calls through the Strait of Hormuz from Nov 30, 2026 to Dec 6, 2026? | 2026-12-08 |

---

Rendered by `mw diff`. The tracker itself is [TRACKER.md](TRACKER.md).
