# Portfolio Efficient Frontier

A Python toolkit for **portfolio optimization** and **quantitative finance** simulations: Markowitz efficient frontier, geometric Brownian motion (GBM) price paths, and a synthetic limit-order-book market with spectral analysis of mid prices.

**Author:** [alwaysprince05](https://github.com/alwaysprince05) · Prince Maurya

<p align="center">
  <img src="assets/efficient-frontier.png" alt="Efficient Frontier — volatility vs return scatter with Sharpe ratio color map and optimal frontier curve" width="720"/>
</p>

<p align="center"><em>Efficient frontier — run with <code>python orderbook.py</code></em></p>

---

## What you get

| Demo | Command | Output |
|------|---------|--------|
| **Efficient frontier** | `python orderbook.py` | 5,000 random portfolios; color = Sharpe ratio; green dashed line = frontier |
| **GBM paths** | `python gbm_demo.py` | Simulated paths + terminal histogram & lognormal PDF |
| **Order book + FFT** | `python main.py` | Synthetic market mid prices → rolling 3D FFT spectrum |

## Screenshots

### Efficient frontier

Monte Carlo portfolios for four assets. Each point is a random weight vector; the **green dashed curve** is the efficient frontier (best return at each volatility). Color shows the **Sharpe ratio** (purple = lower, yellow = higher).

<p align="center">
  <img src="assets/efficient-frontier.png" alt="Efficient Frontier plot" width="700"/>
</p>

```bash
python orderbook.py
```

### Geometric Brownian motion

Stochastic paths \(X_t\) with drift \(\mu\) and volatility \(\sigma\), plus the distribution of terminal values \(X_T\) vs the theoretical lognormal PDF.

<p align="center">
  <img src="assets/gbm-paths.png" alt="Geometric Brownian Motion simulated paths and terminal distribution" width="700"/>
</p>

```bash
python gbm_demo.py
```

Or from `orderbook.py`, call `plot_gbm_paths()` in the `if __name__ == "__main__":` block instead of `plot_efficient_frontier()`.

### Order book — FFT of mid price

A Poisson-driven limit/market order simulator records mid prices over time. Rolling windows are transformed with the FFT; amplitude is plotted in 3D over frequency and time.

<p align="center">
  <img src="assets/fft-mid-price.png" alt="3D FFT of simulated order book mid price over time" width="700"/>
</p>

```bash
python main.py
```

---

## Project structure

```
Portfolio-Efficient-Frontier/
├── assets/
│   ├── efficient-frontier.png
│   ├── gbm-paths.png
│   └── fft-mid-price.png
├── orderbook.py      # Frontier + GBM plots, OrderBook classes
├── gbm_demo.py       # Standalone GBM demo
├── main.py           # Order-book simulation + 3D FFT
├── simulator.py      # Market simulator
├── utils.py          # Poisson arrivals, random traders
├── requirements.txt
├── LICENSE
└── README.md
```

## Requirements

- Python 3.9+
- Dependencies: [requirements.txt](requirements.txt) — `numpy`, `matplotlib`, `seaborn`, `scipy`

## Setup

```bash
git clone https://github.com/alwaysprince05/Portfolio-Efficient-Frontier.git
cd Portfolio-Efficient-Frontier

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How it works

**Efficient frontier** — Random portfolio weights are normalized and scored for expected return and volatility using a sample mean vector and covariance matrix. The frontier is the upper envelope of maximum return at each volatility level (Markowitz).

**GBM** — Discrete-time update:

\[
X_{t+\Delta t} = X_t \exp\left(\left(\mu - \tfrac{1}{2}\sigma^2\right)\Delta t + \sigma\sqrt{\Delta t}\, Z\right), \quad Z \sim \mathcal{N}(0,1)
\]

**Order book** — Limit orders rest on the book; market orders match against the best bid/ask. `Simulator` logs spreads, mid prices, and trades for analysis.

## Customize

| Script | Parameters |
|--------|------------|
| `plot_efficient_frontier()` | `num_portfolios`, `mean_returns`, `cov_matrix`, `seed` |
| `plot_gbm_paths()` | `n_paths`, `mu`, `sigma`, `x0`, `T` |
| `main.py` / `Simulator` | `T`, `window_size`, `stride`, `seed` |

## Further reading

- [Efficient frontier](https://en.wikipedia.org/wiki/Efficient_frontier)
- [Modern portfolio theory](https://en.wikipedia.org/wiki/Modern_portfolio_theory)
- [Geometric Brownian motion](https://en.wikipedia.org/wiki/Geometric_Brownian_motion)

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Prince Maurya (alwaysprince05).
