# LT electricity report

Updated 2026-12-22 16:57 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.92 |       2.59 |    -16.97 |
| Model (no weather)          |    1344 |    78.74 |       4.65 |     -1.4  |
| Naive (same hour last week) |    1344 |   105.26 |       6.25 |    -25.72 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-27  |     168 |             45   |              3   |             -17   |           58.4 |            3.9 |           -25.2 |
| 2026-11-03  |     168 |             82.7 |              5.1 |             -78.3 |           27.8 |            1.7 |            -3.8 |
| 2026-11-10  |     168 |            111.2 |              6.5 |             -62.4 |           54   |            3   |           -26.6 |
| 2026-11-17  |     168 |             47.3 |              2.8 |              10   |           28.8 |            1.7 |             2.4 |
| 2026-11-24  |     168 |             47.6 |              2.7 |             -16.4 |           37.8 |            2   |           -36.8 |
| 2026-12-01  |     168 |             80.5 |              4.6 |              57.8 |           31.1 |            1.7 |           -24.1 |
| 2026-12-08  |     168 |             62.2 |              3.3 |             -53.1 |           56.6 |            3.2 |           -56   |
| 2026-12-15  |     168 |            153.4 |              9.1 |             148.2 |           56.9 |            3.5 |            34.4 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-22 16:57 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-22 16:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 750 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
