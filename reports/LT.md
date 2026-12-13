# LT electricity report

Updated 2026-12-13 01:16 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    63.28 |       3.92 |    -46.79 |
| Model (no weather)          |    1344 |    63.84 |       3.87 |    -23.5  |
| Naive (same hour last week) |    1344 |    92.88 |       5.59 |    -36.63 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-18  |     168 |             61.6 |              4   |             -25.1 |          179.5 |           11.6 |          -175.5 |
| 2026-10-25  |     168 |             47.9 |              3.2 |             -10.6 |          102.2 |            6.8 |           -77.4 |
| 2026-11-01  |     168 |             73.8 |              4.8 |             -61.9 |           29.2 |            1.9 |            -2.6 |
| 2026-11-08  |     168 |            116.5 |              6.8 |             -46.9 |           53.4 |            3   |           -27.3 |
| 2026-11-15  |     168 |             46.2 |              2.8 |             -19.9 |           29.2 |            1.7 |            10.5 |
| 2026-11-22  |     168 |             36.1 |              2   |             -23.5 |           32   |            1.8 |           -29.2 |
| 2026-11-29  |     168 |             67   |              3.8 |               7.4 |           33.1 |            1.8 |           -30.1 |
| 2026-12-06  |     168 |             61.6 |              3.5 |              -7.4 |           47.7 |            2.6 |           -42.7 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-06   |         38.7 |         1873.1 |               259.9 |                      0 |                     1.7 |
| 2026-12-07   |         42.4 |         2084.6 |               236.7 |                      0 |                     2.3 |
| 2026-12-08   |         43.6 |         2096.5 |               177.1 |                      0 |                     2   |
| 2026-12-09   |         44   |         2112   |               249.2 |                      0 |                     1.9 |
| 2026-12-10   |         45.3 |         2180.1 |               201.1 |                      0 |                     2.7 |
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-13 01:16 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-13 00:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 741 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
