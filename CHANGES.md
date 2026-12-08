# Changes

_Generated. Do not edit by hand._

**Generated:** 2026-12-08T02:05:06Z
**Since:** 2026-12-01T02:05:06Z

Everything below cleared two thresholds fixed in advance: a minimum observation window of 6 hours, and the indicator's own `material_move`. Smaller or faster wobbles are not reported, because they are noise and reporting them as news is how a tracker loses its reader.

A move is not evidence for a hypothesis. It is a change in a number that would *bear on* one, in a direction stated before the move happened.

## Indicators that moved

| Indicator / leg | Exact contract ID | Deadline (UTC) | Then | Now | Move | Window | Points |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| Russia-Iran engagement volume (reporting index) | — | — | 0.35 | 0.16 | -0.19 | 168 h | toward H3, H5; away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — March 31, 2027 | polymarket:us-iran-hormuz-agreement-by-march-31-2027 | 2027-04-01T03:59:00Z | 36.0% | 21.0% | -15.0 pts | 168 h | away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — December 31, 2027 | polymarket:us-iran-hormuz-agreement-by-december-31-2027 | 2028-01-01T04:59:00Z | 70.5% | 55.5% | -15.0 pts | 168 h | away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — June 30, 2027 | polymarket:us-iran-hormuz-agreement-by-june-30-2027 | 2027-07-01T03:59:00Z | 48.0% | 36.5% | -11.5 pts | 168 h | away from H1, H4 |
| Polymarket: US-Iran Hormuz agreement — January 31, 2027 | polymarket:us-iran-hormuz-agreement-by-january-31-2027 | 2027-02-01T04:59:00Z | 19.5% | 11.5% | -8.0 pts | 168 h | away from H1, H4 |
| Polymarket: US gives Ukraine a formal security guarantee — December 31, 2027 | polymarket:us-agrees-to-give-ukraine-security-guarantee-by-december-31-2027 | 2028-01-01T04:59:00Z | 24.0% | 31.5% | +7.5 pts | 168 h | toward H5; away from H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — May 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-may-31-2027 | 2027-06-01T03:59:00Z | 53.5% | 46.5% | -7.0 pts | 168 h | away from H2, H3 |
| Polymarket: US-Iran Hormuz agreement — December 31, 2026 | polymarket:us-iran-hormuz-agreement-by-december-31 | 2027-01-01T04:59:00Z | 10.5% | 3.8% | -6.7 pts | 168 h | away from H1, H4 |
| Polymarket: Russia-Ukraine ceasefire term structure — April 30, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-april-30-2027 | 2027-05-01T03:59:00Z | 32.0% | 25.5% | -6.5 pts | 168 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — March 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-march-31-2027 | 2027-04-01T03:59:00Z | 25.5% | 20.5% | -5.0 pts | 168 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — February 28, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-february-28-2027 | 2027-03-01T04:59:00Z | 19.5% | 15.5% | -4.0 pts | 168 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — June 30, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-june-30-2027 | 2027-07-01T03:59:00Z | 55.5% | 51.5% | -4.0 pts | 168 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — December 31 | polymarket:russia-x-ukraine-ceasefire-agreement-by-december-31-2026 | 2027-01-01T04:59:00Z | 7.5% | 4.5% | -3.0 pts | 168 h | away from H2, H3 |
| Polymarket: Russia-Ukraine ceasefire term structure — January 31, 2027 | polymarket:russia-x-ukraine-ceasefire-agreement-by-january-31-2027 | 2027-02-01T04:59:00Z | 15.5% | 12.5% | -3.0 pts | 168 h | away from H2, H3 |

- **Polymarket: Russia-Ukraine ceasefire term structure** — Read as a ladder, not a price. A parallel shift is sentiment; a change in the shape of the forward hazard curve is news about timing. The far legs have materially less turnover than the near-dated legs; inspect the current per-leg volume printed above before interpreting the shape.
- **Polymarket: US gives Ukraine a formal security guarantee** — One of the two market inputs to the US-posture axis of the discriminator map. A fall is relief toward Moscow.
- **Russia-Iran engagement volume (reporting index)** — Counts REPORTING VOLUME from a news index - GDELT DOC 2.0 in timelinevol mode - and not contacts. It is a proxy for diplomatic tempo rather than a count of contacts: the value is the share of monitored world coverage matching the query, averaged over the fortnight. Only the DIRECTION of change against the pre-25-August baseline is meaningful; the level carries no meaning on its own. A GDELT hit still cannot attest a claim, because counting volume and attesting a claim are different operations, so nothing here promotes anything. The directly collected contact counter runs alongside it and is the auditable one.

_16 smaller move(s) were observed and deliberately not reported, having failed the window or threshold test._

## Resolution wording and new markets

A change to resolution wording is a material event: the same ticker can silently start meaning something different, and a chart plotted straight through such a change is misleading.

### New markets listed in a tracked series

| Ticker | Title | Closes |
| --- | --- | --- |
| KXZELENSKYPUTIN-29-27JUL01 | Volodymyr Zelenskyy and Vladimir Putin meet before Jul 1, 2027? | 2027-07-01 |
| KXHORMUZWEEKLY-26DEC06-T17 | Will there be more than 17 transit calls through the Strait of Hormuz from Nov 30, 2026 to Dec 6, 2026? | 2026-12-08 |
| KXHORMUZWEEKLY-26DEC06-T18 | Will there be more than 18 transit calls through the Strait of Hormuz from Nov 30, 2026 to Dec 6, 2026? | 2026-12-08 |
| KXZELENSKYPUTIN-29-28JUL01 | Volodymyr Zelenskyy and Vladimir Putin meet before Jul 1, 2028? | 2028-07-01 |
| KXHORMUZWEEKLY-26DEC13-T50 | Will there be more than 50 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T5 | Will there be more than 5 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T40 | Will there be more than 40 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T35 | Will there be more than 35 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T30 | Will there be more than 30 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T27 | Will there be more than 27 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T25 | Will there be more than 25 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T23 | Will there be more than 23 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T20 | Will there be more than 20 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T18 | Will there be more than 18 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T17 | Will there be more than 17 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T15 | Will there be more than 15 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T14 | Will there be more than 14 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T13 | Will there be more than 13 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T12 | Will there be more than 12 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC13-T10 | Will there be more than 10 transit calls through the Strait of Hormuz from Dec 7, 2026 to Dec 13, 2026? | 2026-12-15 |
| KXHORMUZWEEKLY-26DEC06-T16 | Will there be more than 16 transit calls through the Strait of Hormuz from Nov 30, 2026 to Dec 6, 2026? | 2026-12-08 |

---

Rendered by `mw diff`. The tracker itself is [TRACKER.md](TRACKER.md).
