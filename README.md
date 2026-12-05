# Vol-Adjusted-Spread-Trader

![Vol-Adjusted Spread Trader CI](https://github.com/stefan931025-sys/Vol-Adjusted-Spread-Trader/actions/workflows/ci.yml/badge.svg)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)

A hybrid statistical arbitrage pairs trading architecture that dynamically rescales cointegration spreads using time-series GARCH(1,1) volatility forecasting to systematically filter false mean-reversion signals under volatility regime shifts.

---

## Key Features

* **GARCH(1,1) Volatility Filtering:** Dynamic conditional variance estimation to normalize statistical spread z-scores against cluster volatility.
* **Cointegration Analytics:** Engle-Granger two-step cointegration testing for stationary spread detection with rolling hedge ratio derivation via OLS/TLS.
* **Risk & Mean-Reversion Rules:** Half-life of mean-reversion estimation via Ornstein-Uhlenbeck processes to eliminate structural regime breaks.
* **Automated CI/CD Test Suite:** Production unit testing via `pytest` covering stationarity constraints, likelihood maximization, and z-score scaling.

---

## Mathematical Architecture

### 1. Spread Dynamics

$$S_t = Y_t - \gamma X_t$$

Where $\gamma$ is the cointegration hedge ratio derived from total least squares.

### 2. GARCH(1,1) Conditional Variance Normalization

$$\sigma_t^2 = \omega + \alpha \epsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

$$Z_t^{(s)} = \frac{S_t - \mu_s}{\sigma_t}$$

### 3. Execution Decision Rules

* **Long Entry:** $Z_t^{(s)} < -2.0$ (and $p\text{-value} < 0.05$)
* **Short Entry:** $Z_t^{(s)} > +2.0$ (and $p\text{-value} < 0.05$)
* **Exit Target:** $Z_t^{(s)} = 0$ or maximum holding period threshold based on half-life $\tau_{1/2}$.

---

## Repository Structure

```text
Vol-Adjusted-Spread-Trader/
├── .devcontainer/           # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions automated test workflow
├── core/
│   └── garch_engine.py      # GARCH(1,1) likelihood and volatility engine
├── tests/
│   └── test_garch.py        # Automated pytest suite
├── .gitignore
├── main.py                  # Main strategy pipeline execution script
├── README.md                # System documentation
├── repo_auditor.py          # Static AST analysis governance tool
└── requirements.txt         # Python dependencies
