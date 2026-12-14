# LT electricity report

Updated 2026-12-14 01:05 UTC by the scheduled pipeline. Data: ENTSO-E Transparency Platform.

## Day-ahead load forecast, last 8 weeks

| method                      |   hours |   mae_mw |   mape_pct |   bias_mw |
|:----------------------------|--------:|---------:|-----------:|----------:|
| TSO day-ahead forecast      |    1344 |    61.65 |       3.78 |    -45.22 |
| Model (no weather)          |    1344 |    67    |       4.04 |    -26.13 |
| Naive (same hour last week) |    1344 |    93.68 |       5.62 |    -37.64 |

### Week by week

The table above averages over all backtest weeks. A forecast can come out ahead overall because of a few weeks where the other did badly, so check here whether the ranking holds week by week. Bias is forecast minus actual: negative means the forecast was too low.

| week_from   |   hours |   Model MAE (MW) |   Model MAPE (%) |   Model bias (MW) |   TSO MAE (MW) |   TSO MAPE (%) |   TSO bias (MW) |
|:------------|--------:|-----------------:|-----------------:|------------------:|---------------:|---------------:|----------------:|
| 2026-10-19  |     168 |             62.6 |              4.1 |             -13.6 |          186.8 |           12.2 |          -183.3 |
| 2026-10-26  |     168 |             48.1 |              3.2 |             -19.7 |           74.5 |            4.8 |           -44.1 |
| 2026-11-02  |     168 |             71.9 |              4.6 |             -59.6 |           29.7 |            1.9 |            -0.6 |
| 2026-11-09  |     168 |            132.4 |              7.8 |             -60.7 |           52.8 |            3   |           -28.5 |
| 2026-11-16  |     168 |             44.7 |              2.7 |             -22.6 |           28.4 |            1.7 |             7   |
| 2026-11-23  |     168 |             46.7 |              2.6 |             -28.2 |           32.8 |            1.8 |           -31.6 |
| 2026-11-30  |     168 |             67.4 |              3.8 |              15.2 |           33.6 |            1.8 |           -31   |
| 2026-12-07  |     168 |             62.2 |              3.4 |             -19.9 |           54.6 |            3   |           -49.7 |

![Forecasts](LT_forecast.png)

## Last 7 days

| local_date   |   energy_gwh |   peak_load_mw |   avg_price_eur_mwh |   negative_price_hours |   tso_forecast_mape_pct |
|:-------------|-------------:|---------------:|--------------------:|-----------------------:|------------------------:|
| 2026-12-07   |         42.4 |         2084.6 |               236.7 |                      0 |                     2.3 |
| 2026-12-08   |         43.6 |         2096.5 |               177.1 |                      0 |                     2   |
| 2026-12-09   |         44   |         2112   |               249.2 |                      0 |                     1.9 |
| 2026-12-10   |         45.3 |         2180.1 |               201.1 |                      0 |                     2.7 |
| 2026-12-11   |         44.7 |         2165.1 |               243.4 |                      0 |                     3.9 |
| 2026-12-12   |         40.8 |         1952   |               184.8 |                      0 |                     3.7 |
| 2026-12-13   |         40.9 |         1993.7 |               186.4 |                      0 |                     4.6 |

![Daily](LT_daily.png)

## Data quality

Generated 2026-12-14 01:05 UTC

| Zone | Check | Result | Detail |
|---|---|---|---|
| LT | load is fresh | ✅ pass | latest actual load 2026-12-14 00:00 UTC (1 h old) |
| LT | no gaps in actual load | ✅ pass | 0 missing hours, longest gap 0 h (last 30 days) |
| LT | load within 100..5000 | ✅ pass | 0 of 719 hours outside range |
| LT | price within -500..4000 | ✅ pass | 0 of 741 hours outside range |
| LT | complete hours | ⚠️ warn | 3 hours built from incomplete sub-hourly data |
