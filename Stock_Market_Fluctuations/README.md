# Stock Price Fluctuations: Stochastic Models

![Bates model paths](media/stock_paths.gif)

Monte Carlo simulation of four stochastic differential equation models of a stock price: **GBM**, **Heston** (stochastic volatility), **Merton** (jumps) and **Bates** (both). The simulations are checked against theory and compared with the stylised facts of real returns.

> A mathematical modelling exercise, not a forecast or investment advice.

## What the notebook does

* Vectorised simulation of 20,000 one-year daily paths per model: exact log-space updates, full-truncation Euler for the variance, and compensated compound-Poisson jumps.
* **Checks against theory:** $\mathbb E[S_T]=S_0e^{\mu T}$ for every model, GBM's log-normal distribution (mean, variance, KS test), the mean reversion of Heston variance, and the Poisson jump rate.
* Compares the **stylised facts** each model produces: fat tails (excess kurtosis, 4σ event frequency) and volatility clustering (autocorrelation of |returns|).
* Compares the distribution of the price after one year and its downside risk across models.

![Stylised facts](media/stylised_facts.png)

## Key results

| Model | Excess kurtosis | Volatility clustering | 5 % quantile of S_T | P(loss > 20 %) |
|---|---|---|---|---|
| GBM | 0.0 | none | 75.8 | 8.5 % |
| Heston | 2.0 | strong | 73.8 | 8.3 % |
| Merton | 34 | none | 69.7 | 13.3 % |
| Bates | 44 | yes | 68.6 | 12.3 % |

All four models have the same expected price, but the jump models put much more weight in the left tail.

## Corrections from the earlier version

* The jump was applied as $e^J - 1$ inside the exponent. In log-space it should be $J$.
* The jump intensity was 0.05 per year, although the comment said 5 per year.
* There was no drift compensator, so the jumps silently changed the expected return.

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Stock_Market_Fluctuations.ipynb
```
