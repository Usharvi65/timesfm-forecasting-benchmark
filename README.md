# timesfm-forecasting-benchmark
## What I found

- ETS was the most accurate model on this series, cutting MAE by about 59% compared with seasonal naive (28.98 vs 71.25).
- XGBoost improved on seasonal naive by about 15% but could not forecast above the range it saw in training, so its peaks were capped near the historical maximum.
- TimesFM 2.5, run zero-shot with default settings, scored worse than seasonal naive (MAE 86.89 vs 71.25). It reproduced the seasonal shape but damped both the trend and the size of the peaks.
- This is a single series and a single test window, so it says little about TimesFM in general. It says that on a short, strongly trending series with growing seasonality, a classical model was hard to beat.