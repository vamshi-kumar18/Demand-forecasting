# Technical reference
# Store-Item Demand Forecasting & Festival A/B Testing

End-to-end retail demand forecasting and experimentation system built with **leakage-safe time-series feature engineering**, **LightGBM / Prophet / SARIMA**, **Prefect orchestration**, **Streamlit**, and **Docker**.

---

## 1. Problem Statement

Retail chains lose revenue to stockouts during festival surges (Diwali, Holi, Eid, Christmas, Independence Day) and tie up working capital in overstock during off-peak weeks. This project builds:
1. A **30-day multi-store, multi-SKU demand forecasting pipeline** that respects strict chronological ordering (zero future leakage).
2. A **statistical A/B testing framework** to evaluate whether a **10% festival discount banner** drives profitable incremental demand after accounting for novelty decay and margin compression.

---

## 2. Data

- **Primary Schema (`date, store, item, sales`):** Compatible with the [Kaggle Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only) (10 stores × 50 items × 5 years of daily sales).
  - To use the Kaggle dataset, download `train.csv` from Kaggle and place it at `data/raw/train.csv`.
- **Out-of-the-Box Synthetic Data:** Run the built-in generator to create a realistic synthetic dataset (with trend, weekly/yearly seasonality, and Indian festival spikes):
  ```bash
  # Full 10-store x 50-item x 5-year dataset -> data/raw/train.csv
  python -m src.generate_sample_data

  # Compact sample dataset (already tracked) -> data/sample/sample_train.csv
  python -m src.generate_sample_data --sample
  ```

---

## 3. Architecture

```mermaid
flowchart LR
    A["Raw Sales CSV (data/raw/train.csv)"] --> B["Leakage-Safe Features (src/features.py)"]
    B --> C["Model Training & 90d Holdout (src/train.py)"]
    B --> D["3-Fold Rolling Backtest (src/backtest.py)"]
    C --> E["Best Model (models/best_model.joblib)"]
    E --> F["Prefect Daily Flow (flows/daily_forecast.py)"]
    F --> G["30-Day Forecasts (data/forecasts/)"]
    G --> H["Streamlit Dashboard (app/streamlit_app.py)"]
    A --> I["EDA & A/B Test Notebooks (notebooks/)"]
```

---

## 4. Approach & Time-Series Discipline

- **Zero Future Leakage:** Never shuffle rows. Train/test splits are strictly chronological (`last 90 days` holdout). All lag (`7, 14, 28, 364` days) and rolling features (`7, 14, 28` days) apply `.shift(1)` before `.rolling(...)` per `(store, item)`.
- **Indian Festival Features:** Uses `holidays.country_holidays("IN")` with custom lunar fallback dates for `Diwali`, `Holi`, `Eid`, `Christmas`, and `Independence Day`, plus `days_before_festival`.
- **Model Comparison (`src/train.py`):** Compares **Seasonal Naive**, **SARIMA**, **Prophet (with IN holidays)**, and **Global LightGBM** (`random_state=42`).
- **Rolling-Origin Backtest (`src/backtest.py`):** 3 expanding-window folds of 90 days each for LightGBM and Prophet, with actual-vs-forecast plots across 3 store-items.
- **A/B Testing (`notebooks/02_ab_test.ipynb`):** Power analysis (`TTestIndPower`), store-level simulation, Welch's t-test, 5,000-resample Bootstrap 95% CI, and Week 1 vs. Weeks 2–4 novelty decay check.

---

## 5. Model Comparison (90-Day Holdout Benchmark)

| Model | Scope | Evaluation Metrics | Notes |
|---|---|---|---|
| **Seasonal Naive** | Global & Store 1 / Item 1 | MAPE, RMSE, MAE | Same-weekday baseline |
| **SARIMA `(1,1,1)(1,1,1,7)`** | Store 1 / Item 1 | MAPE, RMSE, MAE | Classical univariate benchmark |
| **Prophet + IN Holidays** | Store 1 / Item 1 | MAPE, RMSE, MAE | Multiplicative seasonality + Indian holidays |
| **Global LightGBM** | Global & Store 1 / Item 1 | MAPE, RMSE, MAE | Shared cross-SKU patterns and lags |

> Run `python -m src.train` to generate exact metrics on your dataset in `models/metrics.json` and `data/processed/model_comparison.csv`.

---


### Reading the six views

- Demand overview shows the selected pair's latest 90-day holdout errors and compares forecast totals against the preceding equal-length period.
- Forecast explorer offers 7, 14 and 30 days, zoom, festival markers and daily CSV exports. The range uses the 90th percentile of absolute errors on days 1–30 across three rolling origins. The same width applies at each lead. Coverage is not guaranteed.
- Stores & products compares up to four series and ranks demand by store or item.
- Festival insights compares each observed event with four earlier matching weekdays excluding nearby festival windows. The synthetic generator includes built-in event effects.
- Model performance compares the selected pair against the weekly baseline over three folds. Separate fixed benchmarks compare all 15 series or Store 1 / Item 1. In the bundled synthetic run, global LightGBM MAPE was 9.22% in the last fold and 11.21% across folds. Prophet had 8.67% on the single benchmark pair.
- Inventory planner assumes one order arriving at the start of the day after the lead time. Backlogs carry forward. The scenario is illustrative. The sidebar PDF always describes the base forecast, while inventory CSV includes scenario assumptions.

The sample contains 10,965 daily observations across 15 store-item pairs in 2016–2017. Its next 30 days are January 1–30, 2018. No live sales feed is connected.
