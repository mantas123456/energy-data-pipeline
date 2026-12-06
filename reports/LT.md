# LT electricity report

Updated 2026-12-06 17:58 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    64.99 |       3.99 |    -30.49 |
| TSO day-ahead forecast      |    1344 |    73.2  |       4.62 |    -54.67 |
| Naive (same hour last week) |    1344 |    90.37 |       5.51 |    -47.18 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-11  |     168 |             70.9 |              4.5 |             -63.3 |          127.2 |            8.3 |          -105.8 |
| 2026-10-18  |     168 |             61.6 |              4   |             -25.1 |          179.5 |           11.6 |          -175.5 |
| 2026-10-25  |     168 |             47.9 |              3.2 |             -10.6 |          102.2 |            6.8 |           -77.4 |
| 2026-11-01  |     168 |             73.8 |              4.8 |             -61.9 |           29.2 |            1.9 |            -2.6 |
| 2026-11-08  |     168 |            116.5 |              6.8 |             -46.9 |           53.4 |            3   |           -27.3 |
| 2026-11-15  |     168 |             46.2 |              2.8 |             -19.9 |           29.2 |            1.7 |            10.5 |
| 2026-11-22  |     168 |             36.1 |              2   |             -23.5 |           32   |            1.8 |           -29.2 |
| 2026-11-29  |     168 |             67   |              3.8 |               7.4 |           33.1 |            1.8 |           -30.1 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |
| 2026-12-01   |         46.2 |         2211.1 |               139.4 |                      0 |                     2.3 |
| 2026-12-02   |         45.5 |         2187.3 |               193.3 |                      0 |                     1.3 |
| 2026-12-03   |         44.8 |         2170.7 |               261.9 |                      0 |                     2.1 |
| 2026-12-04   |         42.7 |         2048.4 |               480.9 |                      0 |                     0.9 |
| 2026-12-05   |         39.6 |         1893.9 |               295.9 |                      0 |                     1.4 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-06 17:58 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-06 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 749 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
