# AI Fragility Replication Package

Replication code and generated artifacts for **“Macroeconomic Fragility under AI‑Led Financial Booms”**.

This repository is organized as a **single end-to-end pipeline** that:
1) downloads public market / macro / attention data,  
2) constructs the paper’s key variables (AI factor, macro fragility index, AI attention index), and  
3) reproduces the **main tables, figures, and Appendix C tables** as CSV/PNG outputs.

> **Note:** The repo already contains a set of generated `data/` intermediates and `outputs/` artifacts for convenience. Running the pipeline will (by default) re-download data and **overwrite** these files.

---

## What this reproduces

## Preview

<p align="center">
  <img src="outputs/figures/Figure_1_Corr_Heatmap.png" width="45%" alt="Figure 1: Correlation heatmap">
  <img src="outputs/figures/Figure_2_MS_Prob_Fragile_AI.png" width="45%" alt="Figure 2: Markov-switching fragile-state probability (AI factor)">
</p>

<p align="center">
  <img src="outputs/figures/Figure_3_DCC_AI_QQQ.png" width="45%" alt="Figure 3: Dynamic correlation (DCC-GARCH), AI factor vs QQQ">
  <img src="outputs/figures/Figure_4_IRF_MFI_to_AI.png" width="45%" alt="Figure 4: Local projections IRF, MFI response to AI shock">
</p>

### Main tables (CSV)
Produced under `outputs/tables/`:

- `Table_3_2_Descriptives.csv`
- `Table_3_3_Correlations.csv`
- `Table_4_1_Breaks_AI_Era.csv`
- `Table_4_1_Breaks_FullSample.csv`
- `Table_4_2_MS.csv`
- `Table_4_3_DCC.csv`
- `Table_4_4_MFI_regression.csv`
- `Table_4_4_LP.csv`

### Main figures (PNG)
Produced under `outputs/figures/`:

- `Figure_1_Corr_Heatmap.png`
- `Figure_2_MS_Prob_Fragile_AI.png`
- `Figure_3_DCC_AI_QQQ.png`
- `Figure_4_IRF_MFI_to_AI.png`

### Appendix C (CSV)
Produced under `outputs/tables/`:

- `Table_C1_Extended_Descriptives_FullSample.csv`
- `Table_C2_Extended_Descriptives_BySubsample.csv`
- `Table_C3_DCC_Summary_BySubsample.csv`
- `Table_C4_Correlation_Matrix_Indices_2020_2022.csv`
- `Table_C4_Correlation_Matrix_Indices_2023.csv`
- `Table_C4_Correlation_Matrix_Indices_2024_2025.csv`

A provenance summary is written to:

- `outputs/README_pipeline.json`

---

## Quickstart

### 1) Set up a Python environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2) (Optional, recommended) Configure a FRED API key

FRED access works without a key in many environments, but a key is more reliable.

```bash
export FRED_API_KEY="YOUR_KEY_HERE"
```

Alternatively, create a local `.env` file:

```bash
FRED_API_KEY=YOUR_KEY_HERE
```

### 3) Run the full replication pipeline

```bash
python code/run_replication.py
```

That wrapper calls:

```bash
python code/ai_fragility_run_all.py
```

---

## Repository layout

```
code/
  run_replication.py        # entry-point wrapper
  ai_fragility_run_all.py   # end-to-end replication pipeline

data/                       # downloaded + constructed intermediate series
outputs/
  figures/                  # PNG figures
  tables/                   # CSV tables
  dcc_paths.csv             # full DCC time paths used for summaries/plots
  README_pipeline.json      # machine-readable list of artifacts

docs/
  replication_notes.md      # place to record environment + deviations
requirements.txt
```

---

## Data sources

All inputs are pulled from public sources at runtime:

- **Market prices & volumes:** Yahoo Finance via `yfinance`
- **Macro / risk series:** FRED via `fredapi` (preferred) or `pandas_datareader` (fallback)
- **Attention proxy (AAI):** Google Trends via `pytrends`

### Tickers used

**AI basket (equal weight):**  
`NVDA`, `MSFT`, `AMD`, `GOOGL`, `SMCI`, `SOXX`, `BOTZ`, `AIQ`

**Benchmarks:**  
`SPY`, `QQQ`, `FEZ`, `EWU`, `EWJ`

**GCC proxies:**  
`KSA`, `UAE`

### FRED series pulled

- `VIXCLS` — VIX
- `DAAA` — Aaa corporate yield
- `DBAA` — Baa corporate yield
- `DGS10` — 10Y Treasury yield
- `DTWEXBGS` — broad dollar index
- `DCOILWTICO` — WTI oil price

The pipeline also *attempts* to add a MOVE proxy via Yahoo Finance: `^MOVE`.

---

## Variable construction

All key construction choices live in `code/ai_fragility_run_all.py`.

- **Returns:** log-differences of adjusted prices, winsorized at the 1% tails.
- **AI factor (`AI_FACTOR`):** equal-weight average return across AI basket tickers.
- **Realized volatility:** 21-business-day rolling standard deviation of `AI_FACTOR` (saved as `data/ai_factor_rv21.csv`).
- **AI attention index (`AAI`):** Google Trends interest over time for:  
  `Artificial Intelligence`, `ChatGPT`, `Generative AI`, `Machine Learning`.  
  The pipeline averages the series (weekly) and interpolates to business days.
- **Macro fragility index (`MFI`):** average of z-scored components:
  - VIX (`VIXCLS`)
  - credit spread (`DBAA - DAAA`)
  - MOVE proxy (if available)

---

## Methods implemented

This replication pipeline implements a compact version of the paper’s empirical blocks:

- **Structural breaks (Bai–Perron style):** implemented with `ruptures` (`Binseg`) and BIC selection.
- **Markov-switching volatility:** `statsmodels` `MarkovRegression` with switching variance; “fragile” is the high-volatility regime.
- **DCC–GARCH(1,1):**
  1) fit univariate GARCH(1,1) per series using `arch`,  
  2) use standardized residuals,  
  3) estimate DCC parameters via constrained optimization, producing dynamic correlations.
- **Regression + local projections:**
  - HAC OLS regression of `MFI` on `AI_FACTOR`, `DCC(AI,QQQ)`, and `VIX`
  - Local projections IRF of `MFI` to an AI shock for 21 business days (HAC SEs)

---

## Reproducibility notes

A few practical considerations can affect byte-for-byte replication:

- **Remote data can change** (vendor revisions, symbol adjustments, API differences).
- **Google Trends is normalized and sampled**, so repeated pulls can differ slightly.  
  If you need strict reproducibility, keep a copy of the generated `data/aai_daily.csv`.
- **Numerical optimization** (Markov switching and DCC estimation) can be sensitive to starting values and convergence.

---

## Troubleshooting

- **FRED download errors**
  - Set `FRED_API_KEY` (env var or `.env` file)
  - Retry in case of transient rate limits
- **Google Trends returns empty / fails**
  - This is often temporary rate limiting by Google.
  - Re-run later, or use the included `data/aai_daily.csv` as a fixed input.
- **Markov switching returns NaNs for a series**
  - The pipeline catches some numerical failures and records NaNs.
  - If you need that series specifically, try adjusting the sample window or regime fit settings in `fit_ms_variance()`.

---

## Customizing the replication

Common modifications are near the top of `code/ai_fragility_run_all.py`:

- change the sample window: `START`, `END`
- change the Bai–Perron subsample start: `BP_START`
- edit tickers: `AI_SYMBOLS`, `BENCHMARKS`, `GCC`

Re-run the pipeline after editing.

---

## Citation

If you use or extend this code, please cite the associated paper and/or this repository.  
(Add a `CITATION.cff` or BibTeX entry here if you want standardized citation metadata.)

---

## License

No license file is included in this package by default. If you intend others to reuse this code, add a `LICENSE` file (e.g., MIT, BSD-3-Clause, Apache-2.0) and update this section.
