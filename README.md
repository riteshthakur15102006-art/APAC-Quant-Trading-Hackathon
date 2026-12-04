# HK vs. Australia vs. India Quant Trading Hackathon: BNB/USD Bot

**Result:** team *Rhaegar* placed in the **top 40% of participating teams** on composite return metrics ([certificate](certificate.png)).
Organised by Roostoo and the HKU Quantitative Research Society, sponsored by Susquehanna.

## Overview

A mean-reversion bot that traded BNB/USD live on the Roostoo mock exchange for the length of the competition, running 24/7 on AWS EC2.

## Strategy

- **Baseline:** 60-period simple moving average of 1-minute prices, built in memory by polling the ticker every 60 seconds.
- **Buy:** price at least 1% below the SMA → spend 50% of free USD.
- **Sell:** price at least 1% above the SMA → sell all free BNB.
- Trades are counted per day, with the day rolling over at midnight Hong Kong time to match the exchange.

## Infrastructure

- **Deployment:** AWS EC2, detached `tmux` session for 24/7 uptime.
- **Fault tolerance:** every loop iteration is wrapped in exception handling, so API errors such as `ConnectionResetError(104)` are logged and the bot retries after 10 seconds instead of crashing.
- **Timeouts:** every API call has a 10-second timeout so a hung connection cannot freeze the loop.
- **Secrets:** API key and secret are read from environment variables, never stored in code.

## Run

```bash
pip install -r requirements.txt
export API_KEY=...  SECRET=...
python3 Trading_Bot.py
```

## Limitations and what I'd change

- **Inventory cap:** never holds more than 1.0 BNB (`MAX_BNB_INVENTORY`), so a long downtrend cannot drain all the cash.
- No stop loss yet: a position bought before a crash is held until price returns above the band.
- The price history lives in memory, so a restart needs 60 minutes of warm-up before trading again.
- Fixed 1% bands: a volatility-scaled band (e.g. a z-score on rolling std) would adapt better across calm and volatile hours.
- Next step: replay recorded ticks in a backtest to tune the band width and position sizing.
