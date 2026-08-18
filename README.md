# Option Pricing Methods under Black-Scholes: Accuracy & Speed Compared

A comparative study of the numerical methods used to price options under the Black-Scholes model:
**closed-form formulas**, the **Cox-Ross-Rubinstein binomial tree**, **Monte Carlo simulation** (with
antithetic and control-variate variance reduction), and **finite differences** (Crank-Nicolson), with
American early exercise handled via **Howard's policy-iteration algorithm** on the resulting obstacle
problem.

Every method is benchmarked against a closed-form price (or, where none exists, a high-precision
reference) on:

- **European call/put** - all four methods compared directly against the Black-Scholes formula
- **American put** - binomial tree vs. finite differences + Howard's algorithm, benchmarked against a
  high-resolution tree (no closed form exists for American options)
- **Up-and-out barrier call** - closed form (Reiner-Rubinstein), tree, Monte Carlo, and finite
  differences all compared; the notebook reproduces and discusses the binomial tree's well-known
  non-monotonic convergence on barrier options (Boyle & Lau, 1994)
- **Floating-strike lookback call** - closed form (Goldman-Sosin-Gatto / Conze-Viswanathan) vs. Monte
  Carlo
- **Arithmetic-average Asian call** - no closed form exists; Monte Carlo with a geometric-Asian control
  variate is shown to cut variance by ~500x over naive Monte Carlo at the same path count

Each option section opens with a short explanation of what the contract is and how it is exercised,
alongside a payoff or path diagram illustrating the mechanism, before getting into the accuracy/runtime
comparison.

## Contents

- `option_pricing_comparison.ipynb` - the full notebook, pre-executed with all outputs and plots
- `requirements.txt` - Python dependencies

## Running it

```bash
pip install -r requirements.txt
jupyter notebook option_pricing_comparison.ipynb
```

Runs end-to-end in about 2-3 minutes on a modest machine (2 CPU cores); all Monte Carlo simulation uses
chunked, memory-safe float32 path generation.

## Author

[Nasser Fendri](https://nfendri.github.io) - M.Sc. Mathematics (Actuarial & Financial Mathematics), UQAM
