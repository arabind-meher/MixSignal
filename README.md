# MixSignal - **Marketing Mix Optimizer**
End-to-end Marketing Mix Optimizer using Bayesian MMM (PyMC) to estimate true incremental ROI across digital ad channels, correct platform attribution bias, and simulate optimal budget reallocation. Features a scenario-based budget simulator and interactive Streamlit dashboard.

---

## Overview

Digital advertisers running campaigns across Google, Meta, TikTok, and other platforms face a fundamental measurement problem: platform-native attribution systematically overstates each channel's contribution. Last-click models and siloed reporting make it nearly impossible to isolate true incremental lift from organic growth.

**MixSignal** addresses this with a statistically rigorous, transparent, and actionable framework built on **Bayesian Media Mix Modeling (MMM)**. Instead of trusting what each platform reports about itself, we model the full marketing system — estimating causal ROI per channel and simulating how budget reallocation would change revenue outcomes.

---

## Features

- **Bayesian MMM Pipeline** — PyMC-based model estimating channel-level incremental ROI with full posterior distributions
- **Cross-Channel Attribution** — Corrects bias introduced by platform-reported metrics using causal inference
- **Budget Simulator** — Scenario-based spend reallocation analysis to surface revenue-maximizing strategies
- **Holdout Validation** — Benchmarks model accuracy against a withheld time period for credibility
- **Interactive Dashboard** — Streamlit UI for exploring ROI insights and running budget planning scenarios

---

## Tech Stack

| Layer | Tools |
|---|---|
| Modeling | PyMC, NumPy, pandas |
| Validation | scikit-learn, matplotlib |
| Dashboard | Streamlit |
| Data | Meta's Robyn simulated MMM benchmark dataset |
| Collaboration | Google Colab, Google Drive, Git |

---

## Project Status

> 🚧 **Work in Progress** — Currently at the midway point.

- [x] Problem scoping & dataset selection
- [x] Exploratory data analysis
- [x] Bayesian MMM model (in progress)
- [ ] Budget simulator
- [ ] Holdout validation report
- [ ] Streamlit dashboard

---

## Dataset

We use **Robyn's simulated dataset** (Meta's open-source MMM library), a widely used benchmark in the MMM research community. It includes multi-channel ad spend data alongside revenue, making it ideal for controlled experimentation and model validation.

> Note: Because this dataset is synthetically generated, findings may not generalize directly to production advertising data.

---

## Team

| Name |
|---|
| Likhita Nallapati | 
| Shriya Rawal | 
| Arabind Meher | 

**Team name:** G6 – MixSignal

---

## Intended Users

- **Growth & performance marketing teams** needing a neutral, cross-platform view of ROI
- **Marketing analysts & data scientists** who want a reproducible MMM pipeline they can run on their own spend data
- **Media agencies & consultants** looking for a transparent, auditable attribution methodology
