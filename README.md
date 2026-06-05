# 🚲 Washington D.C. Bikeshare — Demand Analysis & Forecasting (2021)

End-to-end analysis of **2.7 million Capital Bikeshare trips (2021)**: from raw trip + weather
data, through exploratory analysis and station-rebalancing insights, to a **leak-free daily-demand
forecasting pipeline** with honest, cross-validated evaluation.

**Dataset:** [Capital Bikeshare 2020–2024 (Kaggle)](https://www.kaggle.com/datasets/taweilo/capital-bikeshare-dataset-202005202408) — 2021 subset (16M raw rows → 2.7M after cleaning).

> A reproducible, leak-free pipeline. An earlier version of this analysis suffered from a
> **data-leakage bug** (future information bleeding into the evaluation); this version identifies
> and fixes it, so the reported numbers are honest and defensible — the kind of careful work
> expected of a data analyst.

---

## 🔑 Headline findings

| # | Finding |
|---|---------|
| 1 | **Temperature is the dominant weather driver** of daily ridership (Pearson r = **0.69**). Humidity, wind and precipitation are secondary negatives. |
| 2 | **2021 was a strong post-COVID growth year** — mean daily rides rose from ~3,800 (Q1) to ~9,600 (Q3), a 2.5× swing. This trend, not the model, is what makes daily demand hard to forecast. |
| 3 | **Members ≈ 61.5%** of trips and behave differently from casual riders (weekday commute peaks vs. weekend leisure). |
| 4 | **Both sky conditions and recent demand drive prediction** — in the best model, `cloudcover` ranks as the single most important feature, followed closely by the recent-demand terms (`roll14`, `roll7`, `lag14`, `lag7`). Clear vs. overcast days matter as much as autoregressive momentum. |
| 5 | **Station rebalancing:** residential/uphill stations (e.g. *14th & Irving St NW*) shed bikes; waterfront destinations (e.g. *Georgetown Harbor*) accumulate them — concrete redistribution candidates. |

### ⚠️ The correction that matters

An earlier version of this analysis reported a much higher R² that was **inflated by data leakage**:
out-of-fold predictions had been smoothed with a rolling mean, leaking future information into the
evaluation.

After fixing the leak (strict chronological split; lag/rolling features that use **only past**
data; log-scale target to handle the growth trend), the honest numbers are:

| Feature set | Model | Single-split RMSE | Single-split R² | CV R² (5-fold) |
|---|---|---|---|---|
| Weather + calendar | Linear | 2,154 | 0.24 | −0.81 ± 1.17 |
| Weather + calendar | LightGBM | 2,642 | −0.14 | −0.59 ± 0.49 |
| + lag features | Linear | 2,171 | 0.18 | −0.53 ± 0.57 |
| + lag features | RandomForest | 2,005 | 0.30 | **−0.02 ± 0.35** |
| **+ lag features** | **LightGBM** | **1,987** | **0.31** | **0.02 ± 0.40** |

On the single chronological split LightGBM leads (R² 0.31); under cross-validation the
RandomForest is the most *stable* (tightest variance band). No model dominates — itself an
honest finding on a short, trend-heavy series.

The **wide cross-validation band is the real story**: early folds can't see the year's growth, so
performance swings hard. The honest, cross-validated figure is a far more credible basis for any
operational decision than a single optimistic split.

> **Note on feature validation:** US-federal-holiday flags were tested and found to *not* improve
> CV performance (2021 has only 15 holidays — too few for a stable signal). They're kept in the code
> but reported honestly as ineffective. Feature *validation*, not feature *hoarding*.

---

## 📊 Selected visuals

| | |
|---|---|
| ![Daily trend](figures/01_daily_trend.png) | ![Weather & weekday](figures/02_weather_and_dow.png) |
| ![Station net flow](figures/03_station_netflow.png) | ![Forecast vs actual](figures/04_forecast_vs_actual.png) |

![Feature importance & residuals](figures/05_importance_residuals.png)

---

## 📓 The notebook

`bikeshare_kaggle.ipynb` is the primary deliverable — a 7-stage, fully-reproducible pipeline that
runs end-to-end on Kaggle against the public dataset:

| Stage | What it does |
|---|---|
| 0 | Locate data under `/kaggle/input/` |
| 1 | Load 2021 trips, parse timestamps (drops ~11% corrupt), clean (duration / test-stations / geo-bounds) |
| 2 | Join daily weather, build the daily table + calendar & holiday features |
| 3 | EDA — trend, temperature scatter, weekday/weekend split |
| 4 | Station rebalancing — net-flow (pickups − dropoffs) source/sink analysis |
| 5 | Forecasting — log-target, leak-free lags + momentum, regularized models, 80/20 split + rolling-origin CV |
| 6 | Feature importance & residual diagnostics |
| 7 | Takeaways & next steps |

An interactive one-page **BI dashboard** is in `dashboard.html`.

---

## ▶️ Reproduce

### On Kaggle (recommended)
1. Create a new Notebook, **Add Input → search** `capital-bikeshare-dataset-202005202408`.
2. Upload `bikeshare_kaggle.ipynb` (File → Import Notebook) and Run All.
   `holidays`, `lightgbm`, `scikit-learn` are pre-installed on Kaggle.

### Locally
```bash
pip install -r requirements.txt
# download the dataset from the Kaggle link above into ./input/
jupyter notebook bikeshare_kaggle.ipynb
```

---

## 🧠 What I'd do next
- Detrend more aggressively (model rides *per active station*, or difference the log series) so
  models stop fighting the growth trend.
- Build an **hourly** model for within-day demand and station-level rebalancing schedules.
- Add an interactive map of station net flow for an operations dashboard.

## 🛠 Tech
Python · pandas · scikit-learn · LightGBM · matplotlib · holidays
