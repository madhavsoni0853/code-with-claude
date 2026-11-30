# Risk-Return Optimized Equity Portfolios using Modern Portfolio Theory

Markowitz mean-variance optimisation of 8 NSE large caps (2 each from IT, FMCG, Banking, Auto),
using a 15,000-iteration Monte Carlo simulation checked against an exact SciPy optimiser.

| Sector | Stocks |
|---|---|
| IT | Infosys, HCL Technologies |
| FMCG | Nestlé India, Britannia |
| Banking | HDFC Bank, Kotak Mahindra Bank |
| Auto | Tata Motors (TMPV, demerger-adjusted), TVS Motor |

**Setup:** daily adjusted closes (Yahoo Finance), estimation window 1 Oct 2022 – 30 Sep 2024,
risk-free rate 7%, long-only, fully invested, 252 trading days.

## Results (in-sample)

| Portfolio | Exp. Return | Volatility | Sharpe |
|---|---|---|---|
| **Max Sharpe (Monte Carlo, 15,000 runs)** | 42.18% | **13.52%** | **2.60** |
| Tangency (exact SciPy optimum) | 45.11% | 14.27% | 2.67 |
| Min Volatility (Monte Carlo) | 26.46% | 10.99% | 1.77 |
| Equal Weight (1/N) | 29.71% | 11.52% | 1.97 |

* Max-Sharpe weights: TVS Motor 31.5%, Britannia 22.8%, HCL Tech 19.9%, Tata Motors 14.8%, others < 6%
* Average cross-sector correlation 0.13 vs 0.44 within the same sector
* The Monte Carlo search reaches 97.4% of the exact optimum's Sharpe and improves on 1/N by 32%
* 1-day 95% historical VaR of the max-Sharpe portfolio: 1.23%

## Validation
* **Out-of-sample (Oct 2024 – Nov 2026, weights frozen):** max-Sharpe CAGR 0.09% vs NIFTY 50 −0.35%. The
  realised Sharpe was negative because the market was flat to down over this period.
* **5-year window (Dec 2021 – Nov 2026):** max Sharpe 1.04 at 17.51% volatility.
* A rolling 2-year window chart shows how strongly the ex-ante optimum depends on the estimation period.

## Run
```bash
pip install -r requirements.txt
jupyter notebook Portfolio_Optimization_MPT.ipynb
```
`USE_LOCAL_DATA = True` uses the snapshot in `data/prices.csv` (reproducible). Set it to `False` to re-download.
