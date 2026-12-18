# LT electricity report

Updated 2026-12-18 15:51 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    50.03 |       3.05 |    -33.25 |
| Model (no weather)          |    1344 |    65    |       3.9  |     -7.42 |
| Naive (same hour last week) |    1344 |    97.17 |       5.79 |    -36.42 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-23  |     168 |             58.8 |              4.1 |              10.7 |          132.2 |            9   |          -122.3 |
| 2026-10-30  |     168 |             53.1 |              3.5 |             -24.5 |           30.8 |            2.1 |             5.5 |
| 2026-11-06  |     168 |            109.4 |              6.4 |            -103.4 |           52.5 |            3   |           -37.9 |
| 2026-11-13  |     168 |             64.7 |              4   |              45.9 |           28.7 |            1.7 |            22.8 |
| 2026-11-20  |     168 |             40.1 |              2.3 |             -29.9 |           32.2 |            1.8 |           -25.2 |
| 2026-11-27  |     168 |             57.4 |              3.2 |              -9.8 |           37.4 |            2   |           -35.5 |
| 2026-12-04  |     168 |             62.2 |              3.6 |              44.1 |           33.5 |            1.9 |           -26.9 |
| 2026-12-11  |     168 |             74.3 |              4.1 |               7.5 |           52.8 |            3   |           -46.5 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |
| 2026-12-15   |         45.2 |         2175.1 |               211.4 |                      0 |                     2.1 |
| 2026-12-16   |         43.9 |         2080.6 |               151.8 |                      0 |                     2.3 |
| 2026-12-17   |         42.1 |         2009.2 |               163.7 |                      0 |                     1.5 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-18 15:51 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-18 15:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 751 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
