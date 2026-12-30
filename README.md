# TimesFM forecasting benchmark

A reproducible comparison of Google's TimesFM 2.5 (zero-shot) against naive, statistical and machine-learning baselines on a seasonal time series.

I built this as the public version of forecasting work I am doing in an internship, where the data is confidential. The pipeline here runs on an open dataset so anyone can reproduce it.

## Question

Does a pretrained time-series foundation model beat well-tuned classical methods on a series with strong trend and seasonality, and where does each method fail?

## Data

Monthly international airline passengers, 1949 to 1960 (144 points).

## Models

| Model | Idea |
|---|---|
| Naive | Repeat the last observed value |
| Seasonal naive | Repeat the value from 12 months earlier |
| ETS (Holt-Winters) | Additive trend, multiplicative seasonality |
| XGBoost | 12 lag features plus month, forecasting one step at a time |
| TimesFM 2.5 | Pretrained foundation model, zero-shot, no training on this series |
| TimesFM 2.5 (log input) | Same model, with log-transformed input and exponentiated output |

## Evaluation

1. **Single window** (`notebooks/01_baselines.ipynb`): the last 24 months are held out, and every model sees only the first 120.
2. **Rolling origin** (`notebooks/02_rolling_origin.ipynb`): 12-month-ahead forecasts from 9 start dates, after 84, 90, ..., 132 months of history. XGBoost was not included in this part.

## Results

### Single 24-month window

| Model | MAE | RMSE |
|---|---|---|
| Naive | 115.25 | 137.33 |
| Seasonal naive | 71.25 | 76.99 |
| ETS (Holt-Winters) | 28.98 | 32.49 |
| XGBoost | 60.42 | 69.51 |
| TimesFM 2.5 | 86.89 | 95.84 |
| TimesFM 2.5 (log-transformed input) | 56.15 | 62.08 |

![ETS vs XGBoost vs TimesFM forecasts](results/all_models.png)

### Rolling origin, 12 months ahead

| Model | Average MAE over 9 start dates |
|---|---|
| ETS | 14.78 |
| TimesFM 2.5 (log) | 16.61 |
| TimesFM 2.5 | 23.39 |
| Seasonal naive | 37.50 |
| Naive | 62.81 |

![12-month-ahead MAE by forecast origin](results/rolling_origin_mae.png)

## What I found

- On the single window, ETS was the most accurate model (MAE 28.98 vs 71.25 for seasonal naive), and TimesFM run zero-shot scored worse than seasonal naive (86.89).
- The rolling-origin evaluation shows that single-window result understated TimesFM. Its error varied a lot between start dates (7.4 to 54.1), and the single-window test happened to start at one of its worst points.
- ETS had the lowest average error (14.78), but TimesFM with a log-transformed input was close (16.61). ETS was best in 3 of 9 windows, TimesFM (log) in 3, default TimesFM in 2 and seasonal naive in 1.
- The log transform improved TimesFM in 6 of 9 windows and cut its average error by about 29%. The gain was concentrated in the later windows. In the first five windows ETS, TimesFM and TimesFM (log) were about equal.
- XGBoost reproduced the seasonal shape in the single-window test but could not forecast above the range it saw in training, so its peaks were capped.

## Limitations

- One series, so none of this says how TimesFM behaves in general.
- The rolling windows overlap (start dates 6 months apart, 12-month horizon), so the 9 results are not independent. With this few windows I make no claim of a significant difference between ETS and TimesFM (log).
- MAE grows with the level of the series, so later windows weigh more in the averages. A scale-free metric such as MASE would be fairer.
- The log transform was chosen after seeing the single-window result, so windows that overlap that period (start dates from 114 onwards) are not a clean test of it.
- TimesFM was run with default settings and no tuning, ETS and XGBoost were not tuned beyond sensible defaults, and TimesFM 3.0 was not tested.
- Next steps: more datasets, a scale-free metric, and XGBoost in the rolling evaluation.

## How to run

1. Open `notebooks/01_baselines.ipynb` or `notebooks/02_rolling_origin.ipynb` in Google Colab.
2. Run all cells. The first TimesFM run downloads the model weights.

## Structure

- `notebooks/` the analysis notebooks
- `results/` saved figures
- `data/` reserved for datasets (the current data is downloaded from a public URL)