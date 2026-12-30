# TimesFM forecasting benchmark

A reproducible comparison of Google's TimesFM 2.5 (zero-shot) against naive, statistical and machine-learning baselines on a seasonal time series.

I built this as the public version of forecasting work I am doing in an internship, where the data is confidential. The pipeline here runs on an open dataset so anyone can reproduce it.

## Question

Does a pretrained time-series foundation model beat well-tuned classical methods on a series with strong trend and seasonality, and where does each method fail?

## Data

Monthly international airline passengers, 1949 to 1960 (144 points). The last 24 months are held out as the test set, and every model sees only the first 120.

## Models

| Model | Idea |
|---|---|
| Naive | Repeat the last observed value |
| Seasonal naive | Repeat the value from 12 months earlier |
| ETS (Holt-Winters) | Additive trend, multiplicative seasonality |
| XGBoost | 12 lag features plus month, forecasting one step at a time |
| TimesFM 2.5 | Pretrained foundation model, zero-shot, no training on this series |
| TimesFM 2.5 (log input) | Same model, with log-transformed input and exponentiated output |

## Results

| Model | MAE | RMSE |
|---|---|---|
| Naive | 115.25 | 137.33 |
| Seasonal naive | 71.25 | 76.99 |
| ETS (Holt-Winters) | 28.98 | 32.49 |
| XGBoost | 60.42 | 69.51 |
| TimesFM 2.5 | 86.89 | 95.84 |
| TimesFM 2.5 (log-transformed input) | 56.15 | 62.08 |

![All models vs actual](results/all_models.png)

## What I found

- ETS was the most accurate model on this series, cutting MAE by about 59% compared with seasonal naive (28.98 vs 71.25).
- XGBoost improved on seasonal naive by about 15% but could not forecast above the range it saw in training, so its peaks were capped near the historical maximum.
- TimesFM 2.5, run zero-shot with default settings, scored worse than seasonal naive (MAE 86.89 vs 71.25). It reproduced the seasonal shape but damped both the trend and the size of the peaks.
- This is a single series and a single test window, so it says little about TimesFM in general. It says that on a short, strongly trending series with growing seasonality, a classical model was hard to beat.
- Applying a log transform to TimesFM's input cut its error by about 35% (MAE 56.15 vs 86.89), moving it ahead of seasonal naive and XGBoost but still well behind ETS. This suggests much of its weak default result came from the growing seasonal swings in the series.

## Limitations

- One series and one 24-month test window, so these rankings may not generalise.
- TimesFM was run zero-shot with default settings and no tuning.
- XGBoost and ETS were not tuned beyond sensible defaults.
- The next step is rolling-origin evaluation (several forecast start dates) and additional datasets.
- The log transform was tried after seeing TimesFM's default result and was evaluated on the same test window, so its improvement is likely somewhat optimistic. Rolling-origin evaluation would test it fairly.
- TimesFM 3.0 was not tested.

## How to run

1. Open `notebooks/01_baselines.ipynb` in Google Colab.
2. Run all cells. The first TimesFM run downloads the model weights.

## Structure

- `notebooks/` the analysis notebook
- `results/` saved figures
- `data/` reserved for datasets (the current data is downloaded from a public URL)
