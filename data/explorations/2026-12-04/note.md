## wind_solar feed missing for 6 consecutive days

The wind_solar feed has had zero files land for 6 straight days now (2026-11-28 through 2026-12-03 all missing), while every other feed (bm_schedule, demand, id_schedule, lp_schedule, market_index, system_prices) is fully populated for the same window. The daily commit messages show the backfill failure count climbing each day (0 then 1, 2, 3, 5, 6 failed) as the pipeline keeps retrying the same growing backlog without success. Today (2026-12-04) the Actions run succeeded overall (workflow conclusion = success) and added 2026-12-03 data for every feed except wind_solar, which is still absent. Not urgent by itself (shadow P&L and schedules do not depend on wind_solar directly), but worth a look at the wind_solar fetch/source soon before the gap grows further.

![wind_solar feed missing for 6 consecutive days](wind_solar_feed_missing_for_6_consecutive_days.png)

---

