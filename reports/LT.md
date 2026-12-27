# LT electricity report

Updated 2026-12-27 16:20 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    43.21 |       2.54 |     -8    |
| Model (no weather)          |    1344 |    78.7  |       4.7  |     -0.87 |
| Naive (same hour last week) |    1344 |   118.55 |       7.16 |     -3.64 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-11-01  |     168 |             73.8 |              4.8 |             -61.9 |           29.2 |            1.9 |            -2.6 |
| 2026-11-08  |     168 |            116.5 |              6.8 |             -46.9 |           53.4 |            3   |           -27.3 |
| 2026-11-15  |     168 |             46.2 |              2.8 |             -19.9 |           29.2 |            1.7 |            10.5 |
| 2026-11-22  |     168 |             36.1 |              2   |             -23.5 |           32   |            1.8 |           -29.2 |
| 2026-11-29  |     168 |             67   |              3.8 |               7.4 |           33.1 |            1.8 |           -30.1 |
| 2026-12-06  |     168 |             61.6 |              3.5 |              -7.4 |           47.7 |            2.6 |           -42.7 |
| 2026-12-13  |     168 |            108.4 |              6.2 |              71.8 |           53.8 |            3.2 |            -7.1 |
| 2026-12-20  |     168 |            119.9 |              7.7 |              73.6 |           67.4 |            4.3 |            64.5 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-20   |         36.4 |         1794.1 |               176.6 |                      0 |                     5.4 |
| 2026-12-21   |         39.8 |         1904.9 |               192.1 |                      0 |                     4.4 |
| 2026-12-22   |         39.8 |         1929.8 |               185   |                      0 |                     6.7 |
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |
| 2026-12-26   |         34   |         1632.8 |                20.6 |                      0 |                     1   |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-27 16:20 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-27 15:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 750 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
