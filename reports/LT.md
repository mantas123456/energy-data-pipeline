# LT electricity report

Updated 2026-12-03 11:44 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    64.46 |       3.98 |    -31.19 |
| TSO day-ahead forecast      |    1344 |    84.78 |       5.4  |    -66.39 |
| Naive (same hour last week) |    1344 |    91.91 |       5.63 |    -53.61 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-08  |     168 |             75.6 |              4.8 |             -68.3 |          180.6 |           11.8 |          -177.1 |
| 2026-10-15  |     168 |             58.4 |              3.6 |             -47.7 |          161   |           10.3 |          -138.7 |
| 2026-10-22  |     168 |             55.9 |              4   |              26.3 |          150.4 |           10.1 |          -144.2 |
| 2026-10-29  |     168 |             50.4 |              3.3 |             -25.5 |           37.6 |            2.5 |            -0.3 |
| 2026-11-05  |     168 |             95.3 |              5.7 |             -90.2 |           44.8 |            2.6 |           -27.3 |
| 2026-11-12  |     168 |             75   |              4.5 |               3.9 |           36.7 |            2.1 |             9   |
| 2026-11-19  |     168 |             48.1 |              2.8 |             -23.6 |           31   |            1.8 |           -18   |
| 2026-11-26  |     168 |             56.9 |              3.1 |             -24.4 |           36.1 |            1.9 |           -34.5 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-26   |         44.3 |         2112.3 |               303   |                      0 |                     1.8 |
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |
| 2026-11-28   |         41.3 |         1976.5 |               221.3 |                      0 |                     1.3 |
| 2026-11-29   |         40.6 |         2009.7 |               122.8 |                      0 |                     1.3 |
| 2026-11-30   |         46.2 |         2235.1 |               194.6 |                      0 |                     3   |
| 2026-12-01   |         46.2 |         2211.1 |               139.4 |                      0 |                     2.3 |
| 2026-12-02   |         45.5 |         2187.3 |               193.3 |                      0 |                     1.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-03 11:44 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-03 11:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 731 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
