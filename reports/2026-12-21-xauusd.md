# XAUUSD DAILY QUANTITATIVE ASSESSMENT - 2026-12-21 (Pre-London, 07:00 UTC)

## AT A GLANCE
| | |
|---|---|
| **Stance** | ⚪ STAND ASIDE — no execution authorised |
| **Composite** | 0 / 4 |
| **Confidence** | MODERATE — `market_levels.json` `generated_at_utc` is 2026-12-21T06:55:01Z (~11 min old at read time) and the XAUUSD bid/H4/D1 bars are internally consistent, with the last H4 bar (08:00 UTC) closing exactly at the live bid of $3,652.78; the feed's own `tick_time_utc` field (08:55:01Z) oddly leads `generated_at_utc`, almost certainly an MT5 server-time-offset artifact in that one field rather than a real lag, so it is not treated as a staleness flag. GDX/GDXJ ticks (22:54 UTC Dec-18, Friday's NYSE close) are the correct current read pre-Monday-open. However the DXY feed (Z6 contract) is now frozen a 6th straight day (tick 2026-12-15T14:04Z, bars stale since Dec-11) and USOIL still returns `symbol not found or no tick`, so those two votes again rest entirely on web corroboration rather than the live MT5 feed |
| **Current spot** | $3,652.78 (MT5 bid, live) |
| **Level above** | $3,690.33 (today 00:00 UTC H4 high, immediate overhead/sweep level) · $3,719.40 (Dec-17 H4/D1 high, prior rejection level / further resistance) |
| **Level below** | $3,643.87 (today 04:00 UTC H4 low, immediate support, holding so far) · $3,613.52 (Dec-16 H4/D1 low, structural sweep low / hard invalidation) |
| **Why** | XAUUSD (0, contracting lower-highs/higher-lows range, no confirmed cycle) and USOIL (0, unconfirmed bounce off its four-month low) sit neutral; DXY (-1, pinned near its Dec-16 21-month high) and GDX/GDXJ (+1, holding Dec-16 basing gains) offset each other, leaving composite flat at 0 |
| **Watch today** | US core PCE + Q3 GDP (third estimate), due Dec-23 — falls within the next 1-2 trading sessions (Tue/Wed), so reduce size / flatten ahead of it; no FOMC/CPI/NFP today or tomorrow otherwise (next FOMC Jan-26/27-2027); note holiday-thinned liquidity into the Dec-24 early close / Dec-25 holiday |
| **Vs yesterday** | Dec-18 composite **0 (stand aside) → today 0 (stand aside)**: stance and all four vote readings essentially unchanged — XAUUSD remains unresolved chop (now a tighter lower-highs/higher-lows contraction after today's $3,690.33 high was rejected back to $3,643.87), DXY remains pinned near its Dec-16 high with the MT5 feed frozen a 6th day, USOIL remains an unconfirmed bounce off its four-month low, and GDX/GDXJ still hold their Dec-16 basing gains (as of Friday's close) |

## DAILY 4-VOTE LEDGER
- ⚪ XAUUSD: contracting range, no confirmed cycle extreme | Since the Dec-14 D1 high of $3,747.74, successive D1/H4 highs have stepped down ($3,747.74 → $3,726.67 → $3,719.40 → today's $3,690.33) while swing lows have stepped up ($3,613.52 Dec-16 → $3,627.57 Dec-18 → $3,643.87 today) — a classic lower-highs/higher-lows compression; today's session opened $3,658.06, ran to $3,690.33 (00:00 UTC), then reversed hard to $3,643.87 (04:00 UTC) before closing the last H4 bar at $3,652.78, a failed-breakout-then-partial-recovery inside the range rather than a confirmed DCL or DCH | vote: **0**
- 🔴 DXY: pinned near 21-month highs, no rollover signature | MT5 feed is still frozen at $105.465 (Z6 contract, stale since Dec-11/15), but web reporting (FXStreet, Dec-18) has the index "pinned near 21-month highs on bets of a hawkish Fed" after topping intraday near $105.76-106.65 since Dec-10, with no Dec-19/20/21-dated data showing a pivot failure; the Fed's Dec-9 hike to 4.00-4.25% and signaled further 2027 tightening keep the dollar bid — impulsive/sustained strength at highs, not consolidation | vote: **-1**
- ⚪ USOIL: off-low bounce, not yet a confirmed reversal | MT5 symbol still errors (`symbol not found or no tick`); web data (non-exchange-verified aggregator) puts WTI at $81.26 on Dec-18 (+0.52% d/d), up modestly from a four-month low of $78.73 on Dec-16 on the IEA's 2027-oversupply narrative — a grind back up off the low without a dated distribution-top or impulsive-rally signature, so this still reads as unresolved chop rather than a clean reversal either way | vote: **0**
- 🟢 GDX/GDXJ: holding Dec-16 basing gains into the weekend close | GDX closed Friday (Dec-18, 22:54 UTC) at $77.01 and GDXJ at $93.12 — both only a shallow pullback from Thursday's $77.21/$93.83 closes and still well clear of the Dec-16 cycle lows ($74.21/$88.84); miners are stabilizing rather than breaking down, consistent with a confirmed cycle low in tandem with gold's own range-bound chop, though this print predates today's (Monday) XAUUSD whipsaw and miners have not yet reopened to react to it | vote: **+1**

**COMPOSITE SCORE: 0 / 4**
**STANCE: STAND ASIDE**

## RATIONALE
Gold remains locked in a two-week contracting range — successive lower highs from the Dec-14 peak of $3,747.74 down to today's $3,690.33, against successive higher lows from the Dec-16 sweep low of $3,613.52 up to today's $3,643.87 — and today's own session (open $3,658.06, high $3,690.33, reversal low $3,643.87, close $3,652.78) only reinforced that compression rather than resolving it, so Vote 1 stays at 0. The dollar provides the one directional lean: although the MT5 DXY feed has now been frozen for six straight sessions, web reporting confirms the index remains pinned near its Dec-16 21-month high on hawkish-Fed positioning following the Dec-9 hike, with no sign yet of a pivot failure (Vote 2: -1). WTI has bounced modestly off its Dec-16 four-month low ($78.73 → $81.26 by Dec-18) but without a dated reversal signature, leaving Vote 3 at a genuine 0. Gold miners are the steadying influence: GDX and GDXJ both closed Friday only marginally off their Dec-17 highs and well above the Dec-16 cycle lows, preserving the tandem basing read from earlier in the week (Vote 4: +1), though that print has not yet reopened to react to today's gold whipsaw. Net, the dollar's persistent strength and gold/oil's unresolved chop offset the miners' firmness, holding the composite at 0/4 — squarely inside the stand-aside band — and with US core PCE/Q3 GDP due Dec-23 (within the next two trading sessions) plus holiday-thinned liquidity into the Dec-24/25 close, size should stay minimal regardless of any intraday composite wobble.

## VISUAL TRADE PLAN - PRICE LADDER (XAUUSD)
```
3719.40   ---  Dec 17 H4/D1 high; prior rejection level, further resistance beyond today's high
3690.33   ---  Today 00:00 UTC H4 high; immediate overhead resistance / sweep level
3652.78  >>>  CURRENT SPOT — live MT5 bid
3643.87   ---  Today 04:00 UTC H4 low; immediate support, held so far on the reversal
3627.57   ---  Dec 18 H4 low; next support zone
3613.52   ---  Dec 16 H4/D1 low; structural sweep low, hard invalidation
```

## QUARTERLY THEORY SESSION CADENCE
- Q1 (06:00-07:30 UTC): asian range capture, baseline liquidity formation — today's Asian range is already the full $3,643.87-$3,690.33 swing from the overnight session, so baseline liquidity sits on both sides of the current $3,652.78 print.
- Q2 (07:30-09:00 UTC): judas swing / liquidity run against composite bias — with the ledger flat at 0, a probe toward either $3,643.87 (re-test) or a brief poke above $3,660-3,670 to run stops before fading is more likely than a fresh impulsive breakout in either direction.
- Q3 (09:00-10:30 UTC): true trend distribution in direction of composite bias — no execution is authorised regardless; a confirmed close back above $3,690.33 would be needed to re-open the bullish case, while a confirmed close below $3,643.87 (and ultimately $3,613.52) would start tilting Vote 1 negative.
- Q4 (10:30-12:00 UTC): terminal distribution, reversal or rebalance — expect continued position-squaring ahead of Wednesday's PCE/GDP print and the Dec-24/25 holiday close; no fresh dated catalyst resolves any of the four votes intraday today.

## EXECUTION PARAMETERS
- Directional bias: cash
- Entry trigger: NONE authorised — composite is in the -2/+2 stand-aside band
- Take profit 1: n/a
- Take profit 2: n/a
- Hard invalidation: n/a
- Re-arm conditions: Bullish re-arm needs XAUUSD to close back above $3,690.33 and ideally $3,719.40 (flips Vote 1 to +1) while DXY shows a confirmed pivot failure/rollover off its ~$105.76-106.65 highs (flips Vote 2 to +1) — composite would reach +2/+3. Bearish re-arm needs XAUUSD to lose $3,613.52 on a confirmed close (flips Vote 1 to -1) while GDX/GDXJ break back below their Dec-16 lows on Monday's reopen (flips Vote 4 to -1) — composite would reach -2/-3. No FOMC/CPI/NFP today/tomorrow, but Wednesday's US core PCE/Q3 GDP (third estimate) is a live dollar catalyst within the next two sessions — keep size light / avoid holding through it, and note the DXY (frozen MT5 feed, 6th day) and USOIL (errored symbol) gaps mean two of four votes still rest on web corroboration rather than the live feed.

## SOURCES
- `market_levels.json` (repo root) — MetaTrader5 / IC Markets Global, `generated_at_utc` 2026-12-21T06:55:01Z (XAUUSD fresh and internally consistent; GDX/GDXJ fresh as of Dec-18 NY close; DXY frozen since Dec-11/15, USOIL errored)
- [FXStreet: Dollar pinned near 21-month highs on bets of a hawkish Fed (Dec 18, 2026)](https://www.fxstreet.com/analysis/dollar-pinned-near-21-month-highs-on-bets-of-a-hawkish-fed-202612181207)
- [Newsquawk: Week in Focus 21st-24th December 2026 — US PCE highlighted](https://www.newsquawk.com/headlines/week-in-focus--21st-24th-december-2026-highlights-include-us-pce-chinese-lpr-tokyo-cpi-minutes-from-rba-and-boc)
- [247wallst: Crude Oil Prices Today (Dec 16, 2026)](https://247wallst.com/investing/2026/12/16/crude-oil-prices-today-whats-driving-wti-and-what-investors-should-watch-next-3/)

Price/structure from live MT5 feed (market_levels.json). Not investment advice.
