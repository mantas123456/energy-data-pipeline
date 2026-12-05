# LT electricity report

Updated 2026-12-05 18:08 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    63.71 |       3.89 |    -30.48 |
| TSO day-ahead forecast      |    1344 |    76.82 |       4.87 |    -58.29 |
| Naive (same hour last week) |    1344 |    90.21 |       5.51 |    -49.58 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-10  |     168 |             73.7 |              4.6 |             -68.6 |          143.8 |            9.5 |          -123   |
| 2026-10-17  |     168 |             47.7 |              2.9 |             -30.7 |          175.5 |           11.2 |          -170.9 |
| 2026-10-24  |     168 |             57.7 |              4   |               8   |          114.6 |            7.8 |          -103.6 |
| 2026-10-31  |     168 |             62.5 |              4.1 |             -42.4 |           33.3 |            2.2 |             2.9 |
| 2026-11-07  |     168 |            109.9 |              6.3 |             -90.6 |           51.7 |            2.9 |           -29.7 |
| 2026-11-14  |     168 |             48.6 |              3   |              19.1 |           29.6 |            1.8 |            16.3 |
| 2026-11-21  |     168 |             49.4 |              2.8 |             -45.2 |           33   |            1.9 |           -28.4 |
| 2026-11-28  |     168 |             60.2 |              3.4 |               6.7 |           32.9 |            1.7 |           -29.9 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |
| 2026-12-01   |         46.2 |         2211.1 |               139.4 |                      0 |                     2.3 |
| 2026-12-02   |         45.5 |         2187.3 |               193.3 |                      0 |                     1.3 |
| 2026-12-03   |         44.8 |         2170.7 |               261.9 |                      0 |                     2.1 |
| 2026-12-04   |         42.7 |         2048.4 |               480.9 |                      0 |                     0.9 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-05 18:08 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-05 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 748 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
