# LT electricity report

Updated 2026-12-04 18:07 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    66.56 |       4.1  |    -31.43 |
| TSO day-ahead forecast      |    1344 |    81.25 |       5.16 |    -62.92 |
| Naive (same hour last week) |    1344 |    90.85 |       5.56 |    -52.78 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-09  |     168 |             82   |              5.2 |             -79.6 |          161   |           10.6 |          -153.7 |
| 2026-10-16  |     168 |             67   |              4.2 |             -60.8 |          175.1 |           11.2 |          -157   |
| 2026-10-23  |     168 |             58.8 |              4.1 |              10.7 |          132.2 |            9   |          -122.3 |
| 2026-10-30  |     168 |             53.1 |              3.5 |             -24.5 |           30.8 |            2.1 |             5.5 |
| 2026-11-06  |     168 |            109.4 |              6.4 |            -103.4 |           52.5 |            3   |           -37.9 |
| 2026-11-13  |     168 |             64.7 |              4   |              45.9 |           28.7 |            1.7 |            22.8 |
| 2026-11-20  |     168 |             40.1 |              2.3 |             -29.9 |           32.2 |            1.8 |           -25.2 |
| 2026-11-27  |     168 |             57.4 |              3.2 |              -9.8 |           37.4 |            2   |           -35.5 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |
| 2026-12-01   |         46.2 |         2211.1 |               139.4 |                      0 |                     2.3 |
| 2026-12-02   |         45.5 |         2187.3 |               193.3 |                      0 |                     1.3 |
| 2026-12-03   |         44.8 |         2170.7 |               261.9 |                      0 |                     2.1 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-04 18:07 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-04 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 748 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
