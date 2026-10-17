# APAC Quant Trading Hackathon: BNB/USD Algorithmic Bot

## Overview
This repository contains the deployment codebase for an automated quantitative trading bot competing in the APAC Quant Trading Hackathon. It executes a dynamically sized, mean-reversion strategy on the BNB/USD pair via the Roostoo mock exchange backend.

## Strategy Architecture
* **Baseline:** 60-period Simple Moving Average (SMA) calculated on a rolling 1-minute timeframe.
* **Execution Thresholds:** 
  * **Buy:** Price drops $\ge$ 1% below the 60-period SMA.
  * **Sell:** Price rises $\ge$ 1% above the 60-period SMA.
* **Risk & Sizing Logic:** 
  * Deploys exactly 50% of available USD liquidity per buy signal.
  * **Exposure Lock:** Hard limit of < 1.0 BNB inventory to prevent capital bleed and over-accumulation during sustained macro downtrends.

## Infrastructure & Deployment
* **Environment:** AWS EC2 instance running in a detached `tmux` session for 24/7 high-availability.
* **Fault Tolerance:** Built-in exception handling for API connection resets (e.g., `ConnectionResetError(104)`) and defensive dictionary extraction for empty wallet states.
* **Dependencies:** `pandas`, `requests`, `numpy`.

## Execution
```bash
python3 Trading_Bot.py
