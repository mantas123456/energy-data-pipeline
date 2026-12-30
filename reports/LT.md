# LT electricity report

Updated 2026-12-30 19:34 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    44.71 |       2.62 |     -5.32 |
| Model (no weather)          |    1344 |    84.13 |       5    |      7.19 |
| Naive (same hour last week) |    1344 |   116.47 |       7.01 |     -2.39 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-11-04  |     168 |             84.3 |              5.2 |             -80.4 |           33.9 |            2   |           -14.5 |
| 2026-11-11  |     168 |             98.4 |              5.8 |             -20.9 |           49.8 |            2.8 |            -8   |
| 2026-11-18  |     168 |             47.3 |              2.8 |             -21.7 |           25.7 |            1.5 |            -8.9 |
| 2026-11-25  |     168 |             57.9 |              3.1 |             -31.2 |           39.6 |            2.1 |           -38.4 |
| 2026-12-02  |     168 |             93.8 |              5.5 |              91.7 |           31   |            1.7 |           -24.1 |
| 2026-12-09  |     168 |             58.9 |              3.2 |             -48.4 |           55.9 |            3.1 |           -55.5 |
| 2026-12-16  |     168 |            148.6 |              8.9 |             147.9 |           68   |            4.1 |            55.8 |
| 2026-12-23  |     168 |             83.8 |              5.5 |              20.5 |           53.9 |            3.5 |            51   |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-23   |         39.5 |         1907.5 |               166.1 |                      0 |                     6.6 |
| 2026-12-24   |         34.7 |         1721.9 |               108.2 |                      0 |                     2.3 |
| 2026-12-25   |         32.3 |         1492.9 |               127.9 |                      0 |                     3.8 |
| 2026-12-26   |         34   |         1632.8 |                20.6 |                      0 |                     1   |
| 2026-12-27   |         35.7 |         1776.1 |                 4.5 |                      3 |                     3.3 |
| 2026-12-28   |         38.3 |         1862.6 |                19.4 |                      0 |                     3.7 |
| 2026-12-29   |         37.4 |         1820.8 |                34.9 |                      0 |                     4.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-30 19:34 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-30 19:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 747 hours outside range |
| LT | complete hours | ⚠️ warn | 4 hours built from incomplete sub-hourly data |
