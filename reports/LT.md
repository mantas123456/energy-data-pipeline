# LT electricity report

Updated 2026-12-17 15:53 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    53.15 |       3.26 |    -37.12 |
| Model (no weather)          |    1344 |    65.3  |       3.93 |    -12.7  |
| Naive (same hour last week) |    1344 |    95.32 |       5.69 |    -38.66 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-22  |     168 |             55.9 |              4   |              26.3 |          150.4 |           10.1 |          -144.2 |
| 2026-10-29  |     168 |             50.4 |              3.3 |             -25.5 |           37.6 |            2.5 |            -0.3 |
| 2026-11-05  |     168 |             95.3 |              5.7 |             -90.2 |           44.8 |            2.6 |           -27.3 |
| 2026-11-12  |     168 |             75   |              4.5 |               3.9 |           36.7 |            2.1 |             9   |
| 2026-11-19  |     168 |             48.1 |              2.8 |             -23.6 |           31   |            1.8 |           -18   |
| 2026-11-26  |     168 |             56.9 |              3.1 |             -24.4 |           36.1 |            1.9 |           -34.5 |
| 2026-12-03  |     168 |             75.7 |              4.4 |              72.1 |           31.7 |            1.8 |           -24.7 |
| 2026-12-10  |     168 |             65.1 |              3.5 |             -40.2 |           56.9 |            3.2 |           -56.9 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-10   |         45.3 |         2180.1 |               201.1 |                      0 |                     2.7 |
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-17 15:53 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-17 15:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 751 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
