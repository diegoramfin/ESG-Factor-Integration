# ESG Factor Test

Does an ESG score help predict returns across 29 US large caps? Monthly Fama-MacBeth regressions, high and low ESG portfolios, and a check against other factors.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/ESG-Factor-Integration/blob/main/esg_factor_integration.ipynb)

## Data

Daily adjusted prices from Yahoo Finance, 2018 to 2024. The ESG scores are synthetic: hand-set priors plus noise.

## What is inside

- Monthly cross-sectional regressions of returns on standardised ESG
- High and low ESG portfolios (80% rank tilt) and their spread
- The spread regressed on SPY, MTUM and USMV

## Results from the saved run

The ESG slope has a t-stat of 1.60 over 84 months. The high-minus-low spread has 5.0% annual alpha after market, momentum and low-volatility exposure. Because the scores were chosen with hindsight (clean energy and big tech score high), this shows the method, not an ESG premium.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, statsmodels). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- Synthetic, static scores; real ESG data needs a paid provider and changes over time.
- 29 stocks.

## License

MIT
