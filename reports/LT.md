# LT electricity report

Updated 2026-12-24 16:37 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.99 |       2.58 |     -9.53 |
| Model (no weather)          |    1344 |    77.87 |       4.61 |      3.57 |
| Naive (same hour last week) |    1344 |   108.44 |       6.43 |    -19.88 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-29  |     168 |             50.4 |              3.3 |             -25.5 |           37.6 |            2.5 |            -0.3 |
| 2026-11-05  |     168 |             95.3 |              5.7 |             -90.2 |           44.8 |            2.6 |           -27.3 |
| 2026-11-12  |     168 |             75   |              4.5 |               3.9 |           36.7 |            2.1 |             9   |
| 2026-11-19  |     168 |             48.1 |              2.8 |             -23.6 |           31   |            1.8 |           -18   |
| 2026-11-26  |     168 |             56.9 |              3.1 |             -24.4 |           36.1 |            1.9 |           -34.5 |
| 2026-12-03  |     168 |             75.7 |              4.4 |              72.1 |           31.7 |            1.8 |           -24.7 |
| 2026-12-10  |     168 |             65.1 |              3.5 |             -40.2 |           56.9 |            3.2 |           -56.9 |
| 2026-12-17  |     168 |            156.5 |              9.4 |             156.5 |           77.2 |            4.7 |            76.5 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-24 16:37 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-24 16:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 750 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
