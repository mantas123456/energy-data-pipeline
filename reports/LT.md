# LT electricity report

Updated 2026-12-20 15:18 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    47.56 |       2.86 |    -25.74 |
| Model (no weather)          |    1344 |    69.69 |       4.14 |    -11.39 |
| Naive (same hour last week) |    1344 |    99.46 |       5.9  |    -32.92 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-25  |     168 |             47.9 |              3.2 |             -10.6 |          102.2 |            6.8 |           -77.4 |
| 2026-11-01  |     168 |             73.8 |              4.8 |             -61.9 |           29.2 |            1.9 |            -2.6 |
| 2026-11-08  |     168 |            116.5 |              6.8 |             -46.9 |           53.4 |            3   |           -27.3 |
| 2026-11-15  |     168 |             46.2 |              2.8 |             -19.9 |           29.2 |            1.7 |            10.5 |
| 2026-11-22  |     168 |             36.1 |              2   |             -23.5 |           32   |            1.8 |           -29.2 |
| 2026-11-29  |     168 |             67   |              3.8 |               7.4 |           33.1 |            1.8 |           -30.1 |
| 2026-12-06  |     168 |             61.6 |              3.5 |              -7.4 |           47.7 |            2.6 |           -42.7 |
| 2026-12-13  |     168 |            108.4 |              6.2 |              71.8 |           53.8 |            3.2 |            -7.1 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-20 15:18 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-20 14:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 751 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
