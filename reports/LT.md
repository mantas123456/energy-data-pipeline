# LT electricity report

Updated 2026-12-12 02:36 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    62.53 |       3.78 |    -20.81 |
| TSO day-ahead forecast      |    1344 |    64.06 |       3.98 |    -47.5  |
| Naive (same hour last week) |    1344 |    93    |       5.61 |    -36.2  |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-17  |     168 |             47.7 |              2.9 |             -30.7 |          175.5 |           11.2 |          -170.9 |
| 2026-10-24  |     168 |             57.7 |              4   |               8   |          114.6 |            7.8 |          -103.6 |
| 2026-10-31  |     168 |             62.5 |              4.1 |             -42.4 |           33.3 |            2.2 |             2.9 |
| 2026-11-07  |     168 |            109.9 |              6.3 |             -90.6 |           51.7 |            2.9 |           -29.7 |
| 2026-11-14  |     168 |             48.6 |              3   |              19.1 |           29.6 |            1.8 |            16.3 |
| 2026-11-21  |     168 |             49.4 |              2.8 |             -45.2 |           33   |            1.9 |           -28.4 |
| 2026-11-28  |     168 |             60.2 |              3.4 |               6.7 |           32.9 |            1.7 |           -29.9 |
| 2026-12-05  |     168 |             64.3 |              3.7 |               8.8 |           41.8 |            2.3 |           -36.8 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-05   |         39.6 |         1893.9 |               295.9 |                      0 |                     1.4 |
| 2026-12-06   |         38.7 |         1873.1 |               259.9 |                      0 |                     1.7 |
| 2026-12-07   |         42.4 |         2084.6 |               236.7 |                      0 |                     2.3 |
| 2026-12-08   |         43.6 |         2096.5 |               177.1 |                      0 |                     2   |
| 2026-12-09   |         44   |         2112   |               249.2 |                      0 |                     1.9 |
| 2026-12-10   |         45.3 |         2180.1 |               201.1 |                      0 |                     2.7 |
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-12 02:36 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-12 02:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 740 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
