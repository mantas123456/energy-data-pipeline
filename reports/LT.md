# LT electricity report

Updated 2027-01-01 17:34 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    45.1  |       2.66 |     -3.72 |
| Model (no weather)          |    1344 |    78.33 |       4.69 |     12.73 |
| Naive (same hour last week) |    1344 |   117.32 |       7.06 |     -1.42 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-11-06  |     168 |            109.4 |              6.4 |            -103.4 |           52.5 |            3   |           -37.9 |
| 2026-11-13  |     168 |             64.7 |              4   |              45.9 |           28.7 |            1.7 |            22.8 |
| 2026-11-20  |     168 |             40.1 |              2.3 |             -29.9 |           32.2 |            1.8 |           -25.2 |
| 2026-11-27  |     168 |             57.4 |              3.2 |              -9.8 |           37.4 |            2   |           -35.5 |
| 2026-12-04  |     168 |             62.2 |              3.6 |              44.1 |           33.5 |            1.9 |           -26.9 |
| 2026-12-11  |     168 |             74.3 |              4.1 |               7.5 |           52.8 |            3   |           -46.5 |
| 2026-12-18  |     168 |            129.7 |              8.1 |             129   |           78.6 |            4.9 |            77.7 |
| 2026-12-25  |     168 |             88.9 |              5.9 |              18.4 |           45   |            3   |            41.6 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |
| 2026-12-26   |         34   |         1632.8 |                20.6 |                      0 |                     1   |
| 2026-12-27   |         35.7 |         1776.1 |                 4.5 |                      3 |                     3.3 |
| 2026-12-28   |         38.3 |         1862.6 |                19.4 |                      0 |                     3.7 |
| 2026-12-29   |         37.4 |         1820.8 |                34.9 |                      0 |                     4.3 |
| 2026-12-30   |         37.9 |         1856.6 |                82.2 |                      0 |                     3.2 |
| 2026-12-31   |         36.5 |         1816.6 |                83.3 |                      0 |                     1.9 |

![Daily](LT_daily.png)

## Data quality

Generated 2027-01-01 17:34 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2027-01-01 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 749 hours outside range |
| LT | complete hours | ⚠️ warn | 4 hours built from incomplete sub-hourly data |
