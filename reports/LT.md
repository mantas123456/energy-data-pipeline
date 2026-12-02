# LT electricity report

Updated 2026-12-02 07:02 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    65.23 |       4.03 |    -32.5  |
| TSO day-ahead forecast      |    1344 |    87.67 |       5.59 |    -69.33 |
| Naive (same hour last week) |    1344 |    92.17 |       5.66 |    -53.81 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-07  |     168 |             66.2 |              4.3 |             -57.9 |          183.5 |           12.1 |          -180.6 |
| 2026-10-14  |     168 |             57.1 |              3.5 |             -50.2 |          150.5 |            9.6 |          -127.6 |
| 2026-10-21  |     168 |             61.6 |              4.3 |              21.2 |          169.5 |           11.3 |          -164.8 |
| 2026-10-28  |     168 |             49.1 |              3.3 |             -18.9 |           48.9 |            3.2 |           -11.8 |
| 2026-11-04  |     168 |             84.3 |              5.2 |             -80.4 |           33.9 |            2   |           -14.5 |
| 2026-11-11  |     168 |             98.4 |              5.8 |             -20.9 |           49.8 |            2.8 |            -8   |
| 2026-11-18  |     168 |             47.3 |              2.8 |             -21.7 |           25.7 |            1.5 |            -8.9 |
| 2026-11-25  |     168 |             57.9 |              3.1 |             -31.2 |           39.6 |            2.1 |           -38.4 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-25   |         44.1 |         2091.1 |               270.3 |                      0 |                     2.8 |
| 2026-11-26   |         44.3 |         2112.3 |               303   |                      0 |                     1.8 |
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |
| 2026-12-01   |         46.2 |         2211.1 |               139.4 |                      0 |                     2.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-02 07:02 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-02 06:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 735 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
