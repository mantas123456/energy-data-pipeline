# LT electricity report

Updated 2026-12-15 06:48 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    59.84 |       3.67 |    -43.41 |
| Model (no weather)          |    1344 |    67.17 |       4.03 |    -19.74 |
| Naive (same hour last week) |    1344 |    94.89 |       5.67 |    -38.9  |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-20  |     168 |             60.9 |              4.1 |               1.4 |          184.2 |           12.1 |          -177.1 |
| 2026-10-27  |     168 |             45   |              3   |             -17   |           58.4 |            3.9 |           -25.2 |
| 2026-11-03  |     168 |             82.7 |              5.1 |             -78.3 |           27.8 |            1.7 |            -3.8 |
| 2026-11-10  |     168 |            111.2 |              6.5 |             -62.4 |           54   |            3   |           -26.6 |
| 2026-11-17  |     168 |             47.3 |              2.8 |              10   |           28.8 |            1.7 |             2.4 |
| 2026-11-24  |     168 |             47.6 |              2.7 |             -16.4 |           37.8 |            2   |           -36.8 |
| 2026-12-01  |     168 |             80.5 |              4.6 |              57.8 |           31.1 |            1.7 |           -24.1 |
| 2026-12-08  |     168 |             62.2 |              3.3 |             -53.1 |           56.6 |            3.2 |           -56   |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-08   |         43.6 |         2096.5 |               177.1 |                      0 |                     2   |
| 2026-12-09   |         44   |         2112   |               249.2 |                      0 |                     1.9 |
| 2026-12-10   |         45.3 |         2180.1 |               201.1 |                      0 |                     2.7 |
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |
| 2026-12-14   |         45.4 |         2198.6 |               259.9 |                      0 |                     3.1 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-15 06:48 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-15 06:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 720 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 736 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
