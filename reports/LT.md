# LT electricity report

Updated 2026-11-28 17:39 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    63.55 |       3.95 |    -35.3  |
| Naive (same hour last week) |    1344 |    87.21 |       5.42 |    -45.56 |
| TSO day-ahead forecast      |    1344 |    99.04 |       6.4  |    -80.38 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-03  |     168 |             58.9 |              3.8 |             -31.9 |          210.8 |           13.9 |          -206.6 |
| 2026-10-10  |     168 |             73.7 |              4.6 |             -68.6 |          143.8 |            9.5 |          -123   |
| 2026-10-17  |     168 |             47.7 |              2.9 |             -30.7 |          175.5 |           11.2 |          -170.9 |
| 2026-10-24  |     168 |             57.7 |              4   |               8   |          114.6 |            7.8 |          -103.6 |
| 2026-10-31  |     168 |             62.5 |              4.1 |             -42.4 |           33.3 |            2.2 |             2.9 |
| 2026-11-07  |     168 |            109.9 |              6.3 |             -90.6 |           51.7 |            2.9 |           -29.7 |
| 2026-11-14  |     168 |             48.6 |              3   |              19.1 |           29.6 |            1.8 |            16.3 |
| 2026-11-21  |     168 |             49.4 |              2.8 |             -45.2 |           33   |            1.9 |           -28.4 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-11-21   |         38.1 |         1864   |                52.7 |                      0 |                     1.9 |
| 2026-11-22   |         37.6 |         1859.5 |               138.9 |                      0 |                     1.2 |
| 2026-11-23   |         42.8 |         2065.9 |               232.1 |                      0 |                     1.4 |
| 2026-11-24   |         43.2 |         2055.6 |               241.4 |                      0 |                     1.6 |
| 2026-11-25   |         44.1 |         2091.1 |               270.3 |                      0 |                     2.8 |
| 2026-11-26   |         44.3 |         2112.3 |               303   |                      0 |                     1.8 |
| 2026-11-27   |         44.2 |         2215.1 |               322.9 |                      0 |                     2.3 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-11-28 17:39 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-11-28 17:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 725 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
