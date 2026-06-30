# Solar Energy Demand Forecasting

This project builds a time-series forecasting pipeline for solar electricity using the [Our World in Data energy dataset](https://raw.githubusercontent.com/owid/energy-data/master/owid-energy-data.csv).

It includes:

- Data download and cleaning
- Feature engineering with lag and rolling statistics
- Baseline and machine learning model comparison
- Temporal train/test evaluation
- Recursive multi-year forecasts
- Saved metrics, plots, and model artifacts

## Dataset

The source dataset contains annual energy statistics for many countries. This project filters to real countries, keeps observations with solar electricity values, and turns the data into a supervised forecasting frame.

Target column: `solar_electricity`

## Models

- Naive last-value baseline
- Ridge regression
- Random forest regression
- HistGradientBoosting regression

The best model is chosen on a holdout window defined by the most recent years in the dataset.

## Run It

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the full pipeline:

```bash
python -m solar_forecasting
```

Optional arguments:

```bash
python -m solar_forecasting --country Germany --forecast-years 5 --test-years 5 --top-countries 12
```

## Outputs

Running the pipeline writes files into `artifacts/`:

- `metrics.csv` with baseline and model scores
- `predictions.csv` with holdout predictions
- `forecasts.csv` with recursive future forecasts
- `feature_importance.csv` with permutation importance for the best model
- `best_model.joblib` with the trained model
- `figures/` with comparison plots

## Notes

- The dataset is annual, so this is an annual forecasting project rather than a daily solar irradiance model.
- Forecasts are generated recursively using lag-based features, which makes the project fully self-contained.
