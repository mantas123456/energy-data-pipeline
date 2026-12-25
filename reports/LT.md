# LT electricity report

Updated 2026-12-25 16:40 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.33 |       2.54 |     -8.24 |
| Model (no weather)          |    1344 |    73.85 |       4.39 |      7.37 |
| Naive (same hour last week) |    1344 |   112.39 |       6.71 |    -13.93 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-30  |     168 |             53.1 |              3.5 |             -24.5 |           30.8 |            2.1 |             5.5 |
| 2026-11-06  |     168 |            109.4 |              6.4 |            -103.4 |           52.5 |            3   |           -37.9 |
| 2026-11-13  |     168 |             64.7 |              4   |              45.9 |           28.7 |            1.7 |            22.8 |
| 2026-11-20  |     168 |             40.1 |              2.3 |             -29.9 |           32.2 |            1.8 |           -25.2 |
| 2026-11-27  |     168 |             57.4 |              3.2 |              -9.8 |           37.4 |            2   |           -35.5 |
| 2026-12-04  |     168 |             62.2 |              3.6 |              44.1 |           33.5 |            1.9 |           -26.9 |
| 2026-12-11  |     168 |             74.3 |              4.1 |               7.5 |           52.8 |            3   |           -46.5 |
| 2026-12-18  |     168 |            129.7 |              8.1 |             129   |           78.6 |            4.9 |            77.7 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-18   |         41.3 |         2014.4 |               181.7 |                      0 |                     2.7 |
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-25 16:40 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-25 16:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 750 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
