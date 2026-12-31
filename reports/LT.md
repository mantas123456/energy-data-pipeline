# LT electricity report

Updated 2026-12-31 17:19 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    45.07 |       2.65 |     -4.07 |
| Model (no weather)          |    1344 |    82.35 |       4.9  |      8.61 |
| Naive (same hour last week) |    1344 |   116.71 |       7.02 |     -0.54 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-11-05  |     168 |             95.3 |              5.7 |             -90.2 |           44.8 |            2.6 |           -27.3 |
| 2026-11-12  |     168 |             75   |              4.5 |               3.9 |           36.7 |            2.1 |             9   |
| 2026-11-19  |     168 |             48.1 |              2.8 |             -23.6 |           31   |            1.8 |           -18   |
| 2026-11-26  |     168 |             56.9 |              3.1 |             -24.4 |           36.1 |            1.9 |           -34.5 |
| 2026-12-03  |     168 |             75.7 |              4.4 |              72.1 |           31.7 |            1.8 |           -24.7 |
| 2026-12-10  |     168 |             65.1 |              3.5 |             -40.2 |           56.9 |            3.2 |           -56.9 |
| 2026-12-17  |     168 |            156.5 |              9.4 |             156.5 |           77.2 |            4.7 |            76.5 |
| 2026-12-24  |     168 |             86.2 |              5.7 |              14.8 |           46.2 |            3.1 |            43.4 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |
| 2026-12-26   |         34   |         1632.8 |                20.6 |                      0 |                     1   |
| 2026-12-27   |         35.7 |         1776.1 |                 4.5 |                      3 |                     3.3 |
| 2026-12-28   |         38.3 |         1862.6 |                19.4 |                      0 |                     3.7 |
| 2026-12-29   |         37.4 |         1820.8 |                34.9 |                      0 |                     4.3 |
| 2026-12-30   |         37.9 |         1856.6 |                82.2 |                      0 |                     3.2 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-31 17:19 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-31 16:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 749 hours outside range |
| LT | complete hours | ⚠️ warn | 4 hours built from incomplete sub-hourly data |
