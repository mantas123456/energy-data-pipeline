# LT electricity report

Updated 2026-12-19 15:03 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    48.33 |       2.94 |    -29.81 |
| Model (no weather)          |    1344 |    69.14 |       4.11 |     -9.39 |
| Naive (same hour last week) |    1344 |    98.7  |       5.88 |    -33.72 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-24  |     168 |             57.7 |              4   |               8   |          114.6 |            7.8 |          -103.6 |
| 2026-10-31  |     168 |             62.5 |              4.1 |             -42.4 |           33.3 |            2.2 |             2.9 |
| 2026-11-07  |     168 |            109.9 |              6.3 |             -90.6 |           51.7 |            2.9 |           -29.7 |
| 2026-11-14  |     168 |             48.6 |              3   |              19.1 |           29.6 |            1.8 |            16.3 |
| 2026-11-21  |     168 |             49.4 |              2.8 |             -45.2 |           33   |            1.9 |           -28.4 |
| 2026-11-28  |     168 |             60.2 |              3.4 |               6.7 |           32.9 |            1.7 |           -29.9 |
| 2026-12-05  |     168 |             64.3 |              3.7 |               8.8 |           41.8 |            2.3 |           -36.8 |
| 2026-12-12  |     168 |            100.6 |              5.6 |              60.7 |           49.7 |            2.9 |           -29.3 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-19 15:03 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-19 14:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 751 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
