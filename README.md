# Relative-Value Spread & Volatility-Regime Risk Framework

[![Spread Risk CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Vol-Adjusted-Spread-Trader/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A relative-value pairs spread and volatility-regime risk research framework in Python (`core/garch_engine.py`, `main.py`) that normalizes cointegrated spreads using GARCH(1,1) conditional volatility estimates to evaluate mean-reversion stability across volatility regimes.

---

## Core Research & Risk Modules

* **GARCH(1,1) Volatility Normalization:** Estimates conditional variance to rescale spread z-scores during clustered volatility regimes.
* **Cointegration & Spread Diagnostics:** Evaluates spread stationarity and rolling hedge ratios via Engle-Granger testing and total least squares (TLS) / OLS estimation.
* **Mean-Reversion & Regime Guardrails:** Estimates mean-reversion half-life and holding horizons to flag regime shifts and structural breaks.
* **Automated Validation Suite:** Runs `pytest` checks covering stationarity constraints, likelihood estimation, and z-score normalization.

---

## Mathematical Specifications

### 1. Spread & Hedge Ratio Formulation

$$S_t = Y_t - \gamma X_t$$

Where $\gamma$ denotes the spread hedge ratio estimated via total least squares.

### 2. GARCH(1,1) Conditional Variance & Spread Z-Score

$$\sigma_t^2 = \omega + \alpha \epsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

$$Z_t^{(s)} = \frac{S_t - \mu_s}{\sigma_t}$$

### 3. Research & Risk Thresholds

* **Wide Negative Z-Score Regime:** $Z_t^{(s)} < -2.0$ (with cointegration $p\text{-value} < 0.05$)
* **Wide Positive Z-Score Regime:** $Z_t^{(s)} > +2.0$ (with cointegration $p\text{-value} < 0.05$)
* **Normalization / Horizon Reference:** $Z_t^{(s)} \rightarrow 0$ or bounded holding period relative to mean-reversion half-life $\tau_{1/2}$

---

## Repository Structure

```text
Vol-Adjusted-Spread-Trader/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   └── garch_engine.py               # GARCH(1,1) likelihood and volatility engine
├── tests/
│   └── test_garch.py                 # Automated pytest suite
├── .gitignore
├── main.py                           # Main research pipeline script
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
