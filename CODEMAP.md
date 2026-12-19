# CODEMAP

Three standalone Python learning scripts with no shared code, tests or CI. Each folder runs on its own. Checked by `python check_codemap.py`.

## Layout

| Dir | Purpose |
| --- | --- |
| `black-scholes/` | Black-Scholes option pricer on Yahoo Finance data |
| `crypto-price-fetcher/` | Polls crypto prices from a public API |
| `momentum-backtest/` | QQQ momentum backtest plus a Streamlit dashboard |

## Features

| Feature | Code | Entry point | Tests | Verify |
| --- | --- | --- | --- | --- |
| Option pricing and sensitivity plots | `black-scholes/pricer.py` | `black-scholes/pricer.py` (script body; `fetch_options_data`, `plot_option_sensitivity`) | none | `python black-scholes/pricer.py` (needs network) |
| Crypto prices | `crypto-price-fetcher/crypto_prices.py` | `get_prices` in `crypto-price-fetcher/crypto_prices.py` | none | `python crypto-price-fetcher/crypto_prices.py` |
| Momentum backtest | `momentum-backtest/momentum_backtest.py` | `momentum-backtest/momentum_backtest.py` (`__main__`) | none | `python momentum-backtest/momentum_backtest.py` |
| Backtest dashboard | `momentum-backtest/dashboard.py` | `momentum-backtest/dashboard.py` | none | `streamlit run momentum-backtest/dashboard.py` |

## Where to fix X

| Bug class | Look here first |
| --- | --- |
| Yahoo data empty or ticker wrong | `black-scholes/pricer.py` (`fetch_options_data`), `momentum-backtest/momentum_backtest.py` |
| Volatility input off | `black-scholes/pricer.py` (`calculate_historical_volatility`) |
| Dashboard chart wrong | `momentum-backtest/dashboard.py` |

## Commands

| Task | Command |
| --- | --- |
| Install (backtest) | `pip install -r momentum-backtest/requirements.txt` |
| Codemap | `python check_codemap.py` |
