## Shadow P&L spike on 2026-12-02 tracks price volatility, same pattern as 11-26/27

**What stood out:** today's (2026-12-02) shadow net P&L was **£110,746**, roughly 2.7x the £41,275/day average of the 4 quiet days just before it (2026-11-28 to 12-01). This isn't a new anomaly — it's the same pattern seen on 2026-11-26/27 (also ~£102-112k days): the day-ahead price range widened to £147/MWh (vs ~£50-65/MWh on the quiet days in between), and the shadow P&L scaled with it across all three legs (DA, intraday, BM).

**Why it matters:** this is consistent with the strategy working as intended — bigger spreads mean bigger arbitrage opportunity, and all three revenue legs moved together rather than one leg spiking in isolation (which would suggest a bug or a data glitch instead). Nothing here looks like a data-quality issue.

**Urgency:** not urgent. Flagging only because it's a real jump worth a quick look, not because anything looks wrong. Standard caveat applies: this is a cost-aware shadow-logged figure using mean_7/reg_demand day-ahead basis, not a perfect-foresight backtest and not a real trade (see BRIEFING.md §10/10d).

![Shadow P&L spike on 2026-12-02 tracks price volatility, same pattern as 11-26/27](shadow_p_l_spike_on_2026_12_02_tracks_price_volatility__same.png)

---

