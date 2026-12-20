## 2026-12-19 price spread outlier

**Unusually wide intraday price spread on 2026-12-19**

Today's data pulled in by the pipeline for 2026-12-19 shows the widest intraday
price swing of the last 14 days: a £38.23/MWh overnight trough (04:30 UTC)
followed by a £213.51/MWh evening peak (17:00 UTC) — a £175 range, more than
double the ~£40-90 range typical of the prior two weeks (see std dev of
£57.68 vs a ~£8-35 norm over the same window).

This lines up with the shadow log: 2026-12-19 is the best net P&L day in the
last 30 (£108,250 vs a 30-day mean of ~£61,200), and the dispatcher's day-ahead
basis switched from `reg_demand` to `mean_7` for this date (a change the
model makes on its own based on recent forecast performance, not something
the pipeline or this check-in touched). A wider real spread naturally lets
the battery arbitrage model capture more value, so the standout P&L is very
plausibly just the standout spread flowing through — not a data error.

**Not urgent.** No data-quality issue (the shape is smooth and physically
sane: a deep overnight trough, clean ramp, single evening peak — not a spike
or dropout). Flagging only because the shadow P&L swing is large enough that
it's worth knowing *why* before anyone cites a daily number externally
(per BRIEFING.md's caveat that no backtest/shadow figure should be presented
without context). One day's result; no action needed.


![2026-12-19 price spread outlier](2026_12_19_price_spread_outlier.png)

---

