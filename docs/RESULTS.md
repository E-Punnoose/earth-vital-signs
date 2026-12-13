# Results — models run 2026-12-13T21:46:33+00:00

Generated automatically from `data/processed/dashboard.json`. Reference month October 2026; forecast window November 2026 – October 2028.

## Ranking: parameters projected to increase

Change = forecast mean Nov 2027–Oct 2028 minus the mean of the latest 12 observed months. P(increase) uses the selected model's out-of-sample error for that 12-month mean.

| # | Parameter | Unit | Latest 12 months | Nov 2027–Oct 2028 | Change (95% interval) | P(increase) | Likelihood | 30-yr trend | Selected model |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CO₂ | ppm | 428.87 (2025-11 to 2026-10) | 434.75 | +5.89 (+4.92 to +6.85) | 100.0% | Virtually certain to increase | increasing (strong seasonal cycle) | Polynomial regression (quadratic) |
| 2 | Sea level | mm | 103.2 (2025-11 to 2026-10) | 112.1 | +8.9 (+3.5 to +14.3) | 99.9% | Virtually certain to increase | increasing (strong seasonal cycle) | ARIMA / SARIMA |
| 3 | Aerosol optical depth | unitless | 0.158 (2025-09 to 2026-08) | 0.168 | +0.010 (-0.001 to +0.022) | 95.9% | Very likely to increase | no statistically significant trend (strong seasonal cycle) | Linear regression (trend + month effects) |
| 4 | Global temperature | °C | 1.21 (2025-10 to 2026-09) | 1.29 | +0.08 (-0.20 to +0.35) | 70.4% | Likely to increase | increasing | ARIMA / SARIMA |
| 5 | Sea surface temperature | °C | 0.97 (2025-12 to 2026-11) | 1.02 | +0.05 (-0.18 to +0.27) | 65.7% | About as likely as not | increasing | ARIMA / SARIMA |
| 6 | Land temperature | °C | 1.48 (2025-10 to 2026-09) | 1.47 | -0.01 (-0.30 to +0.29) | 48.1% | About as likely as not | increasing | ARIMA / SARIMA |
| 7 | Arctic sea ice | million km² | 10.20 (2025-12 to 2026-11) | 10.17 | -0.03 (-0.62 to +0.56) | 45.7% | About as likely as not | decreasing (strong seasonal cycle) | ARIMA / SARIMA |
| 8 | Precipitation | mm/day | 2.805 (2025-11 to 2026-10) | 2.626 | -0.179 (-0.308 to -0.051) | 0.3% | Virtually certain to decrease | no statistically significant trend | ARIMA / SARIMA |

## Latest observations and projections

| Parameter | Latest observation | Baseline 1991–2020 | Rate (last 30 yr) | +6 mo (Apr 2027) | +12 mo (Oct 2027) | +18 mo (Apr 2028) | +24 mo (Oct 2028) |
|---|---|---|---|---|---|---|---|
| CO₂ (ppm) | 426.69 (Oct 2026) | 381.91 | +2.24/yr (95% CI +2.18 to +2.3) | 434.55 [433.32, 435.79] | 429.90 [428.59, 431.21] | 437.34 [436.00, 438.69] | 432.71 [431.35, 434.07] |
| Sea level (mm) | 114.7 (Oct 2026) | 39.8 | +3.318/yr (95% CI +3.21 to +3.42) | 103.5 [99.1, 108.0] | 117.5 [111.5, 123.6] | 106.8 [100.4, 113.2] | 120.8 [114.2, 127.4] |
| Aerosol optical depth (unitless) | 0.202 (Aug 2026) | 0.168 | +5.78e-05/yr (95% CI -0.000196 to +0.000312) | 0.177 [0.156, 0.198] | 0.156 [0.135, 0.177] | 0.177 [0.156, 0.198] | 0.156 [0.132, 0.180] |
| Global temperature (°C) | 1.38 (Sep 2026) | 0.61 | +0.02535/yr (95% CI +0.0206 to +0.0301) | 1.28 [0.87, 1.69] | 1.31 [0.86, 1.77] | 1.28 [0.82, 1.73] | 1.33 [0.88, 1.79] |
| Sea surface temperature (°C) | 1.12 (Nov 2026) | 0.47 | +0.01823/yr (95% CI +0.0139 to +0.0225) | 1.08 [0.93, 1.23] | 1.04 [0.82, 1.27] | 1.02 [0.77, 1.27] | 1.01 [0.71, 1.30] |
| Land temperature (°C) | 1.46 (Sep 2026) | 0.79 | +0.03073/yr (95% CI +0.0258 to +0.0357) | 1.44 [0.90, 1.99] | 1.46 [0.89, 2.02] | 1.47 [0.91, 2.03] | 1.48 [0.92, 2.05] |
| Arctic sea ice (million km²) | 8.93 (Nov 2026) | 11.10 | -0.05166/yr (95% CI -0.061 to -0.0423) | 13.63 [12.79, 14.47] | 6.25 [5.38, 7.13] | 13.62 [12.67, 14.57] | 6.22 [5.27, 7.17] |
| Precipitation (mm/day) | 3.204 (Oct 2026) | 2.629 | +0.0002926/yr (95% CI -0.00316 to +0.00374) | 2.628 [2.264, 2.993] | 2.627 [2.262, 2.991] | 2.626 [2.262, 2.991] | 2.626 [2.254, 2.999] |

Values in brackets are 95% prediction intervals.

## Model validation

Rolling-origin evaluation: 20 origins, 6 months apart, each forecasting to October 2028.

| Parameter | Selected | RMSE | MAE | MAPE | MASE | Skill vs best baseline | Best baseline | 80% / 95% coverage | Residual check |
|---|---|---|---|---|---|---|---|---|---|
| CO₂ | Polynomial regression (quadratic) | 0.5761 | 0.4579 | 0.11% | 0.117 | +53% | Random walk with drift | 84% / 97% | one-step errors remain autocorrelated (Ljung-Box p <= 0.05): the model misses some persistent structure, so intervals may be optimistic; no significant bias; errors are non-normal (heavy tails or skew). |
| Sea level | ARIMA / SARIMA ARIMA(2, 1, 1)x(0, 1, 1)[12] | 2.643 | 2.047 | n/a | 0.395 | +14% | Random walk with drift | 81% / 97% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); no significant bias; errors consistent with normality. |
| Aerosol optical depth | Linear regression (trend + month effects) | 0.00983 | 0.007823 | 4.61% | 0.844 | +18% | Seasonal naive | 83% / 97% | one-step errors remain autocorrelated (Ljung-Box p <= 0.05): the model misses some persistent structure, so intervals may be optimistic; systematic bias of +0.00398 per month (t-test p <= 0.05); errors consistent with normality. |
| Global temperature | ARIMA / SARIMA ARIMA(2, 1, 1)x(0, 1, 1)[12] | 0.1717 | 0.1315 | n/a | 0.720 | +23% | Random walk with drift | 88% / 97% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); systematic bias of -0.029 per month (t-test p <= 0.05); errors consistent with normality. |
| Sea surface temperature | ARIMA / SARIMA ARIMA(1, 0, 1) trend=ct | 0.1119 | 0.08421 | n/a | 0.854 | +14% | Persistence (naive) | 83% / 94% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); no significant bias; errors consistent with normality. |
| Land temperature | ARIMA / SARIMA ARIMA(1, 0, 1) trend=ct | 0.2143 | 0.1673 | n/a | 0.712 | +20% | Seasonal naive | 90% / 98% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); systematic bias of -0.0657 per month (t-test p <= 0.05); errors consistent with normality. |
| Arctic sea ice | ARIMA / SARIMA ARIMA(1, 1, 2)x(0, 1, 1)[12] | 0.3881 | 0.317 | 3.70% | 0.877 | +16% | Seasonal naive | 84% / 98% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); no significant bias; errors consistent with normality. |
| Precipitation | ARIMA / SARIMA ARIMA(1, 0, 1) trend=ct | 0.1467 | 0.1169 | 4.53% | 0.773 | +23% | Persistence (naive) | 89% / 99% | no significant autocorrelation left in one-step errors (Ljung-Box p > 0.05); no significant bias; errors consistent with normality. |

### All models (RMSE)

| Parameter | Persistence (naive) | Seasonal naive | Random walk with drift | Linear regression (trend + month effects) | Polynomial regression (quadratic) | Exponential smoothing (Holt-Winters, damped) | ARIMA / SARIMA | Gradient boosting (lag features) |
|---|---|---|---|---|---|---|---|---|
| CO₂ | 5.039 | 4.17 | 1.218 | 3.477 | **0.5761** | 1.071 | 0.8769 | 1.097 |
| Sea level | 8.876 | 6.047 | 3.081 | 5.686 | 3.187 | 3.229 | **2.643** | 2.723 |
| Aerosol optical depth | 0.02669 | 0.01195 | 0.01216 | **0.00983** | 0.01002 | 0.01082 | 0.009903 | 0.0132 |
| Global temperature | 0.2409 | 0.2301 | 0.2242 | 0.182 | 0.1824 | 0.2098 | **0.1717** | 0.2163 |
| Sea surface temperature | 0.1301 | 0.1524 | 0.1307 | 0.1391 | 0.1198 | 0.1298 | **0.1119** | 0.1195 |
| Land temperature | 0.2885 | 0.2678 | 0.2935 | 0.2162 | 0.2197 | 0.2518 | **0.2143** | 0.2671 |
| Arctic sea ice | 3.689 | 0.4602 | 0.4605 | 0.4872 | 0.4577 | 0.4994 | **0.3881** | 0.4597 |
| Precipitation | 0.1899 | 0.1985 | 0.1929 | 0.1472 | 0.1569 | 0.1544 | **0.1467** | 0.1632 |

## Not available


## Insights

- **Very likely to be higher by 2028.** The validated forecasts give at least a 90% chance that the November 2027 – October 2028 average will exceed the latest 12 months for CO₂ (100.0%), sea level (99.9%) and aerosol optical depth (96%).
- **Likely, but not certain, to be higher.** Global temperature (70%): more likely than not to rise, with probabilities between 66% and 90%. Year-to-year variability is large enough that a lower two-year average remains possible.
- **Projected to be lower.** Precipitation (0.3% chance of an increase) is projected lower: an expected return toward normal after an unusually high recent 12 months, not a long-term decline (its 30-year trend is not statistically significant).
- **No clear direction over two years.** For sea surface temperature (66%), Arctic sea ice (46%) and land temperature (48%), the projected change is small compared with year-to-year variability and forecast error. Their long-term records still show: sea surface temperature increasing; Arctic sea ice decreasing; land temperature increasing. A clear long-term trend can coexist with an uncertain two-year outlook.
- **CO₂ growth is the most predictable signal.** Mauna Loa CO₂ averaged 428.9 ppm over Nov 2025 – Oct 2026. The selected model (Polynomial regression (quadratic)) projects 434.8 ppm for Nov 2027-Oct 2028 (95% interval +4.9 to +6.8 ppm change). The 30-year trend is 22.4 ppm per decade and the recent 15-year rate is 25.2 ppm per decade versus 19.8 before.
- **Sea-level rise has accelerated.** Satellite altimetry shows global mean sea level rising 3.6 mm/yr over Nov 2011 – Oct 2026 compared with 2.6 mm/yr over Nov 1996 – Oct 2011. The projected change in the annual mean to Nov 2027-Oct 2028 is +8.9 mm (95% interval +3.5 to +14.3).
- **Global temperature: high level, but year-to-year swings dominate a 2-year outlook.** GISTEMP's latest monthly anomaly is +1.38 °C (Sep 2026, vs 1951-1980), ranked #2 of 147 for that calendar month. The 30-year trend is +0.25 °C/decade, but over two years ENSO-driven variability (not modelled explicitly) is comparable in size, which is why the interval is wide.
- **Arctic sea ice continues its long decline, with large variability.** The 30-year trend in monthly extent is -0.52 million km² per decade. September 2026 extent was 4.81 million km²; the three lowest Septembers on record are 2012 (3.57), 2020 (4.00), 2007 (4.27).
- **Where warming is strongest.** In GISTEMP's 1981-2025 change map the Arctic (64-90°N) warmed 2.94 °C versus 0.93 °C for the globe (about 3.1×). Northern mid-latitudes (24-64°N) warmed 1.46 °C, the tropics 0.71 °C and the Southern Ocean belt (64-24°S) only 0.44 °C.
- **Co-variability (not causation).** After removing shared trends (year-to-year differences, 1993-2025), the strongest statistically significant associations are: Global temperature & Land temperature r = +0.94; Global temperature & Sea surface temperature r = +0.84; Sea surface temperature & Land temperature r = +0.67. These reflect shared physical drivers (e.g. ENSO) or measurement overlap and do not by themselves establish cause.
- **What the uncertainty bands mean.** Intervals come from each model's own errors when it was repeatedly re-trained on past data and asked to forecast the following months (20 rolling origins). They capture typical forecast error, not structural surprises such as a major volcanic eruption, a step change in emissions, or an instrument change.
- **Why these trends matter.** Rising CO₂ is the dominant driver of the long-term warming seen in the temperature records (an attribution established by physical climate science, not by the correlations computed here). Warmer oceans and melting land ice raise sea level, which compounds coastal flooding; Arctic sea-ice loss reduces surface reflectivity and amplifies regional warming.
