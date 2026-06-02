# MixSignal - Marketing Mix Optimizer

End-to-end Marketing Mix Optimizer using Bayesian MMM (PyMC) to estimate true incremental ROI across digital ad channels, correct platform attribution bias, and simulate optimal budget reallocation.

---

## Overview

Digital advertisers running campaigns across Google, Meta, TikTok, and other platforms face a fundamental measurement problem: platform-native attribution systematically overstates each channel's contribution. Last-click models and siloed reporting make it nearly impossible to isolate true incremental lift from organic growth.

MixSignal addresses this with a statistically rigorous, transparent, and actionable framework built on Bayesian Media Mix Modeling (MMM). Instead of trusting what each platform reports about itself, we model the full marketing system — estimating causal ROI per channel and simulating how budget reallocation would change revenue outcomes.

---

## Results

| Metric | Value |
|--------|-------|
| In-sample R² | 0.9129 |
| Holdout R² (last 10 weeks) | 0.84 |
| MAE (scaled) | 0.1604 |
| RMSE (scaled) | 0.2953 |
| R-hat | < 1.01 (all parameters) |
| Bulk ESS | > 800 (all parameters) |

**Corrected Channel ROI Estimates:**

| Channel | ROI ($/dollar spent) |
|---------|----------------------|
| Facebook | 10.58 |
| Print | 6.66 |
| Search | 4.68 |
| TV | 3.71 |
| OOH | 0.28 |

---

## Project Structure

```
MixSignal/
├── DataExtraction_Preprocessing.ipynb   # Data acquisition, cleaning, EDA, feature engineering
├── Preliminary_Model.ipynb              # Initial Bayesian MMM (baseline, buggy scaler)
├── Updated_Model_Evaluation.ipynb       # Corrected model, holdout validation, ROI evaluation
```

---

## Pipeline

```
Data Acquisition + EDA
        ↓
Feature Engineering
(Geometric Adstock, Revenue Lags, Fourier Seasonality)
        ↓
Bayesian MMM Build
(PyMC, NUTS sampler, HalfNormal priors)
        ↓
Holdout Validation
(Last 10 weeks withheld, no data leakage)
        ↓
ROI Estimation + Budget Simulator
```

---

## Notebooks

### 1. DataExtraction_Preprocessing.ipynb
- Clones and extracts Meta's Robyn simulated dataset from R format using `pyreadr`
- Cleans and standardizes column names, parses dates, sorts chronologically
- EDA: weekly revenue time series, media spend distributions, Spearman correlation heatmap, VIF analysis, ACF/PACF
- Feature engineering:
  - **Geometric Adstock** — applies channel-specific decay rates (TV: 0.5, OOH/print: 0.3, digital: 0.1–0.2)
  - **Revenue Lags** — lag-1, lag-2, lag-4 week revenue features based on ACF/PACF analysis
  - **Fourier Seasonality** — 3 sin/cos harmonic pairs at 52.18-week period
- Outputs `mixsignal_model_ready.csv`

### 2. Preliminary_Model.ipynb
- Baseline Bayesian MMM using PyMC
- HalfNormal priors on media coefficients (enforces ROI ≥ 0)
- Normal priors on control/seasonality coefficients
- NUTS sampler: 4 chains, 2000 draws, 1000 tuning steps
- **Note:** Contains a known scaler bug — `scaler_x` was reused for both media and control features, overwriting `scale_` values and corrupting ROI back-transformation. See Updated_Model_Evaluation.ipynb for the corrected version.

### 3. Updated_Model_Evaluation.ipynb
- Corrects the scaler bug by introducing dedicated `scaler_media` and `scaler_ctrl`
- Adds temporal holdout split (last 10 weeks withheld, scalers fit on training data only)
- Full convergence diagnostics: R-hat and bulk ESS reported for all parameters
- ROI back-transformation: `β_original = β_scaled × (σ_revenue / σ_media_spend)`
- In-sample and holdout evaluation: R², MAE, RMSE
- Actual vs predicted revenue visualization
- Channel ROI bar chart

---

## Features

- **Bayesian MMM Pipeline** — PyMC-based model with full posterior distributions over channel ROI
- **Cross-Channel Attribution** — corrects bias from platform-reported metrics
- **Scaler Correction** — dedicated scalers per feature group ensure valid ROI back-transformation
- **Holdout Validation** — last 10 weeks withheld to benchmark out-of-sample generalization
- **Convergence Diagnostics** — R-hat and bulk ESS verified before interpreting any coefficient

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| Modeling | PyMC, NumPy, pandas |
| Feature Engineering | scikit-learn, scipy, statsmodels |
| Validation | scikit-learn, ArviZ, matplotlib |
| Data | Meta's Robyn simulated MMM benchmark dataset |
| Collaboration | Google Colab, Google Drive, Git |

---

## Project Status

✅ Data extraction and preprocessing  
✅ Exploratory data analysis  
✅ Feature engineering (adstock, lags, seasonality)  
✅ Bayesian MMM baseline model  
✅ Scaler bug identified and corrected  
✅ Holdout validation  

---

## Dataset

We use Robyn's simulated dataset (Meta's open-source MMM library), a widely used benchmark in the MMM research community. It includes 208 weeks of multi-channel ad spend data alongside revenue, making it ideal for controlled experimentation and model validation.

> **Note:** Because this dataset is synthetically generated, findings may not generalize directly to production advertising data.

---

## Team

| Name |
|------|
| Likhita Nallapati |
| Shriya Rawal |
| Arabind Meher |

**Team:** G6 – MixSignal

---

## Intended Users

- **Growth & performance marketing teams** needing a neutral, cross-platform view of ROI
- **Marketing analysts & data scientists** who want a reproducible MMM pipeline they can run on their own spend data
- **Media agencies & consultants** looking for a transparent, auditable attribution methodology

