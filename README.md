# Indian Equity Market Risk Analytics

Volatility forecasting, Value-at-Risk, Expected Shortfall and market regimes for NIFTY 50, BANKNIFTY, NIFTY IT, NIFTY Auto and NIFTY Pharma, January 2010 to November 2026.

The project measures how risky the Indian equity market is, forecasts that risk, estimates how large a bad day could be, and then checks whether those estimates held up on data the models never saw. The checking is the core of the project: a strict chronological split, simple benchmarks to beat, formal backtests, and statistical tests whenever two models are compared.

Everything is in one notebook, `Indian_Equity_Market_Risk_Analytics.ipynb`. Each step explains in plain language what it does and why, shows the formulas behind it, and ends with an interpretation of the result.

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, arch, hmmlearn, Matplotlib, yfinance

## Main results

| # | Question | Answer |
|---|---|---|
| 1 | Do big moves cluster? | **Yes.** ARCH-LM rejects "no clustering" at 5, 10 and 20 lags (p < 0.001), and Ljung-Box finds strong autocorrelation in squared returns. GARCH-type models are justified for NIFTY 50. |
| 2 | Does bad news raise volatility more? | **Yes, in sample.** GJR γ = 0.128 and EGARCH γ = -0.101, both with p < 0.001, and EGARCH-t has the lowest BIC. Out of sample the asymmetric models did not beat plain GARCH on 1-day forecasts. |
| 3 | Which model forecasts volatility best? | **No clear winner.** GJR-t won on validation but finished 5th of 7 on the test period. GARCH-n had the lowest test QLIKE, but no GARCH model beat EWMA by a statistically clear margin (p ≥ 0.17). Rolling-window benchmarks were significantly worse than EWMA. At 10 and 20 days, both GARCH models beat EWMA. |
| 4 | Do fat tails help? | **Yes, where it matters.** Student-t fits far better in sample (BIC 5,933 against 5,975). At 99% it produced 12 exceptions against 12.1 expected (Gaussian GARCH: 17), and its ES score is close to zero (0.05 against 0.60). At 95% it produced slightly too many exceptions. |
| 5 | Which VaR method held up? | Historical, Gaussian GARCH and FHS passed all three VaR tests at all three confidence levels; Student-t GARCH passed at 97.5% and 99% and narrowly failed Kupiec at 95% (p = 0.0497). Student-t GARCH was the most accurate at 97.5% and 99%. No ES estimate was rejected at 5%, but Gaussian GARCH ES at 99% was borderline (p = 0.059), with real tail losses 17% larger than forecast. |
| 6 | Can regimes be detected? | **Yes.** A 3-state HMM separates calm (0.64% daily volatility), normal (0.92%) and stormy (1.54%) markets. The stormy state covers 71% to 100% of three crisis windows, and India VIX averages 23.2 on stormy days against 14.1 on calm days. |
| 7 | How do the indices differ? | BANKNIFTY is the most volatile (22.7% a year) and most persistent; NIFTY 50 is the least volatile (16.4%); NIFTY Auto had the deepest drawdown (-62%). In crises the average correlation between the indices rises from 0.53 to as high as 0.89, so sector diversification largely disappears when it is needed most. |

### NIFTY 50 price and drawdown

![NIFTY 50 price and drawdown](images/price_drawdown.png)

The deepest drawdown was -38.4%, reached on 23 March 2020. Grey bands mark the four stress windows used later.

### Volatility is not constant

![Rolling volatility](images/rolling_volatility.png)

Volatility spends long stretches between about 8% and 20% a year and then jumps for weeks or months. This clustering is what GARCH models are built to capture.

### 99% VaR against actual losses, test period

![99% VaR backtest](images/var_backtest_99.png)

The Student-t GARCH 99% VaR rises after shocks and falls in calm spells. It was exceeded on 12 of 1,211 test days, against 12.1 expected.

### Market regimes from a Hidden Markov Model

![HMM regimes](images/hmm_regimes.png)

Each day is coloured by its most likely state using filtered probabilities, so no future data is used. The stormy state lines up with known crises.

### India VIX against realised volatility

![India VIX against realised volatility](images/vix_vs_realised.png)

India VIX averaged 17.6 against 14.7 for the volatility that followed, and was higher than the later outcome on 81% of days: the volatility risk premium.

## What the notebook covers

1. **Data and checks.** Daily closes from Yahoo Finance, cut at a fixed end date (30 November 2026) so a partly finished session can never enter the analysis. Checks for duplicates, bad prices, large jumps and gaps, plus a cross-index comparison that finds sessions missing from NIFTY 50 and NIFTY Auto. Missing days are never filled with zero returns. India VIX is used only as an outside reference.
2. **Chronological split, never shuffled.** Training 2010 to 2018, validation 2019 to 2021, test 2022 onwards.
3. **Statistical properties.** Skewness, kurtosis, Jarque-Bera, 3-sigma counts, ACF of returns, squared and absolute returns; ADF and KPSS stationarity tests; ARCH-LM and Ljung-Box tests for volatility clustering.
4. **Volatility models.** Hist-20, Hist-60 and EWMA benchmarks; GARCH(1,1), GJR-GARCH and EGARCH with Normal, Student-t and skewed Student-t errors, compared with log-likelihood, AIC, BIC, persistence and half-life, and checked with residual diagnostics.
5. **Walk-forward forecasting.** Parameters re-estimated every 20 trading days on an expanding window; each forecast uses only earlier data. The model is chosen on validation, then checked on test. Scored with QLIKE, MAE and RMSE, with a Diebold-Mariano style test (Newey-West standard errors) against EWMA, a high/low volatility split, an EWMA decay-factor check, and 5-, 10- and 20-day horizons on non-overlapping windows.
6. **VaR and Expected Shortfall** at 95%, 97.5% and 99% from historical simulation, Gaussian GARCH, Student-t GARCH and filtered historical simulation (FHS).
7. **Backtesting.** Kupiec, Christoffersen independence and conditional coverage tests for VaR; an Acerbi-Szekely style score for ES; an FHS window sensitivity table.
8. **Market regimes.** Gaussian HMM with 2 to 4 states compared by BIC, several random starts, filtered probabilities computed with the forward algorithm, state statistics, transition matrix, crisis coverage and India VIX by state.
9. **Stress testing.** Four historical crisis windows and four hypothetical beta-based shocks on an illustrative ₹1 crore portfolio (40% NIFTY 50, 20% BANKNIFTY, 15% NIFTY IT, 15% NIFTY Auto, 10% NIFTY Pharma), crisis correlations, and a volatility-doubling shock.
10. **Cross-index comparison.** Risk profile, GARCH persistence, leverage effect, clustering tests, HMM stormy share and the best volatility model for all five indices on the same dates.
11. **Sanity checks.** Automatic tests for look-ahead bias, ES ≥ VaR, the Student-t VaR and ES formulas, the backtest functions, HMM probabilities, forecast dates and portfolio weights.

## Repository contents

| File | Contents |
|---|---|
| `Indian_Equity_Market_Risk_Analytics.ipynb` | The full analysis, with all outputs saved. |
| `requirements.txt` | Library versions used for the saved run. |
| `images/` | Charts used in this README, exported from the notebook. |
| `data/`, `results/` | Created when the notebook runs (downloaded prices, data manifest, VaR and ES estimates). Not stored in the repository. |

## How to run

```
pip install -r requirements.txt
jupyter notebook Indian_Equity_Market_Risk_Analytics.ipynb
```

Run all cells from top to bottom. The first run downloads the data into `data/raw/`; later runs read those files. The walk-forward loops take a few minutes.

`END_DATE` fixes the last trading day used and `SEED = 100` fixes every random choice, so a rerun on the same data gives the same numbers. Yahoo Finance can revise its history, so a fresh download may differ slightly in later decimals.

## Limitations

- Free Yahoo Finance data, with a few missing sessions (15 for NIFTY 50 between 2011 and 2019, 15 for NIFTY Auto in 2021). Indices are not investable portfolios.
- Daily data only, so squared returns are a noisy stand-in for true variance.
- At 99%, only about a dozen exceptions are expected over the test period, so passing a backtest is weak evidence.
- One test period (2022 to 2026). Other years could rank the methods differently.
- The ES test is a simplified Acerbi-Szekely style score with approximate p-values.
- The multi-day forecast comparison is not tested for significance, and EGARCH is left out of it.
- The number of HMM states is a judgement call: BIC preferred four, and three were used because they are easier to interpret.
- Research project only. It is not a Basel-compliant or production risk system, and nothing here is investment advice.
