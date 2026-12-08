# LT electricity report

Updated 2026-12-08 21:28 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| Model (no weather)          |    1344 |    69.43 |       4.25 |    -22.9  |
| TSO day-ahead forecast      |    1344 |    69.99 |       4.38 |    -50.98 |
| Naive (same hour last week) |    1344 |    92.7  |       5.64 |    -41.01 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-13  |     168 |             80.2 |              5.1 |             -78.3 |          137.8 |            8.9 |          -116.6 |
| 2026-10-20  |     168 |             60.9 |              4.1 |               1.4 |          184.2 |           12.1 |          -177.1 |
| 2026-10-27  |     168 |             45   |              3   |             -17   |           58.4 |            3.9 |           -25.2 |
| 2026-11-03  |     168 |             82.7 |              5.1 |             -78.3 |           27.8 |            1.7 |            -3.8 |
| 2026-11-10  |     168 |            111.2 |              6.5 |             -62.4 |           54   |            3   |           -26.6 |
| 2026-11-17  |     168 |             47.3 |              2.8 |              10   |           28.8 |            1.7 |             2.4 |
| 2026-11-24  |     168 |             47.6 |              2.7 |             -16.4 |           37.8 |            2   |           -36.8 |
| 2026-12-01  |     168 |             80.5 |              4.6 |              57.8 |           31.1 |            1.7 |           -24.1 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-02   |         45.5 |         2187.3 |               193.3 |                      0 |                     1.3 |
| 2026-12-03   |         44.8 |         2170.7 |               261.9 |                      0 |                     2.1 |
| 2026-12-04   |         42.7 |         2048.4 |               480.9 |                      0 |                     0.9 |
| 2026-12-05   |         39.6 |         1893.9 |               295.9 |                      0 |                     1.4 |
| 2026-12-06   |         38.7 |         1873.1 |               259.9 |                      0 |                     1.7 |
| 2026-12-07   |         42.4 |         2084.6 |               236.7 |                      0 |                     2.3 |
| 2026-12-08   |         42   |         2096.5 |               177.1 |                      0 |                     1.9 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-08 21:28 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-08 20:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 745 hours outside range |
| LT | complete hours | ⚠️ warn | 2 hours built from incomplete sub-hourly data |
