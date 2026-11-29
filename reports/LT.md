# LT electricity report

Updated 2026-11-29 17:57 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    64.31 |       4.02 |    -35.8  |
| Naive (same hour last week) |    1344 |    88.9  |       5.51 |    -47.82 |
| TSO day-ahead forecast      |    1344 |    95.87 |       6.17 |    -77.2  |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-04  |     168 |             61.5 |              4   |             -35.1 |          214.4 |           14.2 |          -210.4 |
| 2026-10-11  |     168 |             70.9 |              4.5 |             -63.3 |          127.2 |            8.3 |          -105.8 |
| 2026-10-18  |     168 |             61.6 |              4   |             -25.1 |          179.5 |           11.6 |          -175.5 |
| 2026-10-25  |     168 |             47.9 |              3.2 |             -10.6 |          102.2 |            6.8 |           -77.4 |
| 2026-11-01  |     168 |             73.8 |              4.8 |             -61.9 |           29.2 |            1.9 |            -2.6 |
| 2026-11-08  |     168 |            116.5 |              6.8 |             -46.9 |           53.4 |            3   |           -27.3 |
| 2026-11-15  |     168 |             46.2 |              2.8 |             -19.9 |           29.2 |            1.7 |            10.5 |
| 2026-11-22  |     168 |             36.1 |              2   |             -23.5 |           32   |            1.8 |           -29.2 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-22   |         37.6 |         1859.5 |               138.9 |                      0 |                     1.2 |
| 2026-11-23   |         42.8 |         2065.9 |               232.1 |                      0 |                     1.4 |
| 2026-11-24   |         43.2 |         2055.6 |               241.4 |                      0 |                     1.6 |
| 2026-11-25   |         44.1 |         2091.1 |               270.3 |                      0 |                     2.8 |
| 2026-11-26   |         44.3 |         2112.3 |               303   |                      0 |                     1.8 |
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-11-29 17:57 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-11-29 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 701 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
