# LT electricity report

Updated 2026-12-23 16:44 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    44.09 |       2.59 |    -13.18 |
| Model (no weather)          |    1344 |    79.8  |       4.72 |      2.26 |
| Naive (same hour last week) |    1344 |   107.01 |       6.35 |    -23    |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-28  |     168 |             49.1 |              3.3 |             -18.9 |           48.9 |            3.2 |           -11.8 |
| 2026-11-04  |     168 |             84.3 |              5.2 |             -80.4 |           33.9 |            2   |           -14.5 |
| 2026-11-11  |     168 |             98.4 |              5.8 |             -20.9 |           49.8 |            2.8 |            -8   |
| 2026-11-18  |     168 |             47.3 |              2.8 |             -21.7 |           25.7 |            1.5 |            -8.9 |
| 2026-11-25  |     168 |             57.9 |              3.1 |             -31.2 |           39.6 |            2.1 |           -38.4 |
| 2026-12-02  |     168 |             93.8 |              5.5 |              91.7 |           31   |            1.7 |           -24.1 |
| 2026-12-09  |     168 |             58.9 |              3.2 |             -48.4 |           55.9 |            3.1 |           -55.5 |
| 2026-12-16  |     168 |            148.6 |              8.9 |             147.9 |           68   |            4.1 |            55.8 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-23 16:44 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-23 16:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 750 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
