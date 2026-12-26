# LT electricity report

Updated 2026-12-26 15:46 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.83 |       2.58 |     -7.15 |
| Model (no weather)          |    1344 |    78.97 |       4.68 |      6.05 |
| Naive (same hour last week) |    1344 |   117.78 |       7.11 |     -7.11 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-31  |     168 |             62.5 |              4.1 |             -42.4 |           33.3 |            2.2 |             2.9 |
| 2026-11-07  |     168 |            109.9 |              6.3 |             -90.6 |           51.7 |            2.9 |           -29.7 |
| 2026-11-14  |     168 |             48.6 |              3   |              19.1 |           29.6 |            1.8 |            16.3 |
| 2026-11-21  |     168 |             49.4 |              2.8 |             -45.2 |           33   |            1.9 |           -28.4 |
| 2026-11-28  |     168 |             60.2 |              3.4 |               6.7 |           32.9 |            1.7 |           -29.9 |
| 2026-12-05  |     168 |             64.3 |              3.7 |               8.8 |           41.8 |            2.3 |           -36.8 |
| 2026-12-12  |     168 |            100.6 |              5.6 |              60.7 |           49.7 |            2.9 |           -29.3 |
| 2026-12-19  |     168 |            136.4 |              8.6 |             131.4 |           78.5 |            5   |            77.6 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-19   |         37.5 |         1825.8 |               128.8 |                      0 |                     5.8 |
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-26 15:46 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-26 15:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 751 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
