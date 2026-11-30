# LT electricity report

Updated 2026-11-30 22:42 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    68.22 |       4.24 |    -41.44 |
| Naive (same hour last week) |    1344 |    90.46 |       5.59 |    -50.47 |
| TSO day-ahead forecast      |    1344 |    93.81 |       6    |    -75.21 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-05  |     168 |             64.2 |              4.1 |             -53.9 |          212.7 |           14   |          -209.6 |
| 2026-10-12  |     168 |             75.1 |              4.8 |             -73.3 |          132.8 |            8.6 |          -111   |
| 2026-10-19  |     168 |             62.6 |              4.1 |             -13.6 |          186.8 |           12.2 |          -183.3 |
| 2026-10-26  |     168 |             48.1 |              3.2 |             -19.7 |           74.5 |            4.8 |           -44.1 |
| 2026-11-02  |     168 |             71.9 |              4.6 |             -59.6 |           29.7 |            1.9 |            -0.6 |
| 2026-11-09  |     168 |            132.4 |              7.8 |             -60.7 |           52.8 |            3   |           -28.5 |
| 2026-11-16  |     168 |             44.7 |              2.7 |             -22.6 |           28.4 |            1.7 |             7   |
| 2026-11-23  |     168 |             46.7 |              2.6 |             -28.2 |           32.8 |            1.8 |           -31.6 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-24   |         43.2 |         2055.6 |               241.4 |                      0 |                     1.6 |
| 2026-11-25   |         44.1 |         2091.1 |               270.3 |                      0 |                     2.8 |
| 2026-11-26   |         44.3 |         2112.3 |               303   |                      0 |                     1.8 |
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |

![Daily](LT_daily.png)

## Data quality

Generated 2026-11-30 22:42 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-11-30 22:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 744 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
