# Vol-Adjusted-Spread-Trader

[![Vol-Adjusted Spread Trader CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Vol-Adjusted-Spread-Trader/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A relative-value pairs spread and volatility-regime risk framework that rescales cointegration spreads using GARCH(1,1) conditional volatility forecasts to filter noisy mean-reversion signals during volatility regime shifts[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).

---

## Key Features

* **GARCH(1,1) Volatility Filtering:** Estimates conditional variance to normalize spread z-scores during clustered volatility regimes[span_8](start_span)[span_8](end_span).
* **Cointegration & Spread Analytics:** Uses Engle-Granger cointegration testing and rolling hedge ratios (OLS/TLS) to evaluate spread stationarity[span_9](start_span)[span_9](end_span).
* **Risk & Mean-Reversion Guardrails:** Estimates mean-reversion half-life via Ornstein-Uhlenbeck dynamics to cap holding horizons and flag regime breaks[span_10](start_span)[span_10](end_span).
* **Automated CI/CD Test Suite:** Runs `pytest` checks covering stationarity constraints, likelihood estimation, and z-score scaling[span_11](start_span)[span_11](end_span).

---

## Mathematical Architecture

### 1. Spread Dynamics

$$S_t = Y_t - \gamma X_t$$

Where $\gamma$ is the cointegration hedge ratio estimated via total least squares[span_12](start_span)[span_12](end_span).

### 2. GARCH(1,1) Conditional Variance Normalization

$$\sigma_t^2 = \omega + \alpha \epsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

$$Z_t^{(s)} = \frac{S_t - \mu_s}{\sigma_s}$$

### 3. Execution Decision Rules

* **Long Entry:** $Z_t^{(s)} < -2.0$ (and $p\text{-value} < 0.05$)
* **Short Entry:** $Z_t^{(s)} > +2.0$ (and $p\text{-value} < 0.05$)
* **Exit Target:** $Z_t^{(s)} \to 0$ or maximum holding period threshold based on half-life $\tau_{1/2}$[span_13](start_span)[span_13](end_span)

---

## Repository Structure

```text
Vol-Adjusted-Spread-Trader/
├── .devcontainer/          # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions automated test workflow
├── core/
│   └── garch_engine.py     # GARCH(1,1) likelihood and volatility engine
├── tests/
│   └── test_garch.py       # Automated pytest suite
├── .gitignore
├── main.py                 # Main strategy pipeline execution script
├── README.md               # System documentation
├── repo_auditor.py         # Static AST analysis governance tool
└── requirements.txt        # Python dependencies
