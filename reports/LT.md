# LT electricity report

Updated 2026-12-28 20:09 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.57 |       2.56 |     -7.46 |
| Model (no weather)          |    1344 |    82.59 |       4.9  |     -6.17 |
| Naive (same hour last week) |    1344 |   118.56 |       7.16 |     -3.39 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-11-02  |     168 |             71.9 |              4.6 |             -59.6 |           29.7 |            1.9 |            -0.6 |
| 2026-11-09  |     168 |            132.4 |              7.8 |             -60.7 |           52.8 |            3   |           -28.5 |
| 2026-11-16  |     168 |             44.7 |              2.7 |             -22.6 |           28.4 |            1.7 |             7   |
| 2026-11-23  |     168 |             46.7 |              2.6 |             -28.2 |           32.8 |            1.8 |           -31.6 |
| 2026-11-30  |     168 |             67.4 |              3.8 |              15.2 |           33.6 |            1.8 |           -31   |
| 2026-12-07  |     168 |             62.2 |              3.4 |             -19.9 |           54.6 |            3   |           -49.7 |
| 2026-12-14  |     168 |            123.7 |              7.1 |              86.5 |           53.8 |            3.3 |            14.7 |
| 2026-12-21  |     168 |            111.7 |              7.1 |              39.9 |           62.8 |            4   |            60   |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |
| 2026-12-26   |         34   |         1632.8 |                20.6 |                      0 |                     1   |
| 2026-12-27   |         35.7 |         1776.1 |                 4.5 |                      3 |                     3.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-28 20:09 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-28 19:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 746 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
