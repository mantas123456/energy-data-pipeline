# LT electricity report

Updated 2026-12-10 00:12 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    68.61 |       4.29 |    -49.77 |
| Model (no weather)          |    1344 |    68.69 |       4.18 |    -13.8  |
| Naive (same hour last week) |    1344 |    93.62 |       5.68 |    -38.57 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-14  |     168 |             57.1 |              3.5 |             -50.2 |          150.5 |            9.6 |          -127.6 |
| 2026-10-21  |     168 |             61.6 |              4.3 |              21.2 |          169.5 |           11.3 |          -164.8 |
| 2026-10-28  |     168 |             49.1 |              3.3 |             -18.9 |           48.9 |            3.2 |           -11.8 |
| 2026-11-04  |     168 |             84.3 |              5.2 |             -80.4 |           33.9 |            2   |           -14.5 |
| 2026-11-11  |     168 |             98.4 |              5.8 |             -20.9 |           49.8 |            2.8 |            -8   |
| 2026-11-18  |     168 |             47.3 |              2.8 |             -21.7 |           25.7 |            1.5 |            -8.9 |
| 2026-11-25  |     168 |             57.9 |              3.1 |             -31.2 |           39.6 |            2.1 |           -38.4 |
| 2026-12-02  |     168 |             93.8 |              5.5 |              91.7 |           31   |            1.7 |           -24.1 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-03   |         44.8 |         2170.7 |               261.9 |                      0 |                     2.1 |
| 2026-12-04   |         42.7 |         2048.4 |               480.9 |                      0 |                     0.9 |
| 2026-12-05   |         39.6 |         1893.9 |               295.9 |                      0 |                     1.4 |
| 2026-12-06   |         38.7 |         1873.1 |               259.9 |                      0 |                     1.7 |
| 2026-12-07   |         42.4 |         2084.6 |               236.7 |                      0 |                     2.3 |
| 2026-12-08   |         43.6 |         2096.5 |               177.1 |                      0 |                     2   |
| 2026-12-09   |         44   |         2112   |               249.2 |                      0 |                     1.9 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-10 00:12 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-09 23:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 742 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
