# LT electricity report

Updated 2026-12-21 19:10 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    45.03 |       2.67 |    -20.47 |
| Model (no weather)          |    1344 |    74.64 |       4.41 |    -13.62 |
| Naive (same hour last week) |    1344 |   102.33 |       6.09 |    -29.88 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-26  |     168 |             48.1 |              3.2 |             -19.7 |           74.5 |            4.8 |           -44.1 |
| 2026-11-02  |     168 |             71.9 |              4.6 |             -59.6 |           29.7 |            1.9 |            -0.6 |
| 2026-11-09  |     168 |            132.4 |              7.8 |             -60.7 |           52.8 |            3   |           -28.5 |
| 2026-11-16  |     168 |             44.7 |              2.7 |             -22.6 |           28.4 |            1.7 |             7   |
| 2026-11-23  |     168 |             46.7 |              2.6 |             -28.2 |           32.8 |            1.8 |           -31.6 |
| 2026-11-30  |     168 |             67.4 |              3.8 |              15.2 |           33.6 |            1.8 |           -31   |
| 2026-12-07  |     168 |             62.2 |              3.4 |             -19.9 |           54.6 |            3   |           -49.7 |
| 2026-12-14  |     168 |            123.7 |              7.1 |              86.5 |           53.8 |            3.3 |            14.7 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-21 19:10 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-21 18:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 747 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
