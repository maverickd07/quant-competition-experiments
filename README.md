# Quant competition experiments

Early market-data experiments for algorithmic trading research.

`Algo_Test_1.ipynb` downloads daily NVDA prices using yfinance and writes a local CSV. It is a data-acquisition prototype, not a trading strategy or backtest.

## Setup

Create a Python environment, then install the dependencies and start Jupyter from this directory.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

Network access is required. If the provider returns no rows, the notebook raises an error before writing the CSV. Data availability and provider conventions must be checked before analysis. Downloaded market data is not distributed in this repository.
