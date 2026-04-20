# 📈 Stock Price Forecasting — Reliance Industries

## Overview
An automated Stock Price Forecasting system that fetches 
real-time data from Yahoo Finance, analyzes historical trends 
using Moving Averages, forecasts next 30 days price and 
generates automatic BUY/WAIT signals daily at 9:15 AM.

## Author
**Abdul Rehan** | Data Analytics & Automation Specialist
- Email: abdulrehan867@gmail.com
- Location: Amravati, Maharashtra, India
- LinkedIn: [www.linkedin.com/in/
abdul-rehan-928b80394]

## Today's Signal (2026-04-20)
- Current Price   : Rs.1365.00
- Predicted Price : Rs.1359.43
- Expected Change : -0.41%
- Final Signal    : STRONG WAIT

## Key Features
- Real data from Yahoo Finance — no fake data!
- 1055+ days of historical price data (2022-2026)
- Moving Average analysis — 30 day and 90 day
- 30 Day price forecast using historical patterns
- Automated BUY/WAIT/STRONG signal generation
- Daily automation at 9:15 AM (Market opening time)

## Signal Logic
| Condition | Signal |
|-----------|--------|
| MA30 > MA90 + Forecast Up | STRONG BUY |
| MA30 > MA90 + Forecast Down | NEUTRAL |
| MA30 < MA90 + Forecast Down | STRONG WAIT |
| MA30 < MA90 + Forecast Up | NEUTRAL |

## Tech Stack
- Python 3.10
- yfinance — Real stock data from Yahoo Finance
- Pandas — Data manipulation
- NumPy — Mathematical calculations
- Matplotlib — Professional visualizations
- Schedule — Daily automation

## Project Structure
- Heading 1 — Libraries Import
- Heading 2 — Data Fetch from Yahoo Finance
- Heading 3 — Data Cleaning
- Heading 4 — Price History Graph
- Heading 5 — Moving Average Analysis
- Heading 6 — 30 Day Forecasting
- Heading 7 — Forecast Graph
- Heading 8 — BUY/SELL Signal + Automation

## Files
- Stock_Price_Forecasting_Final.ipynb — Main notebook
- graph1_price_history.png — Price history (2022-2026)
- graph2_moving_avg.png — Moving average analysis
- graph3_forecast.png — 30 day forecast chart

## Industry Use Cases
- Stock broking firms — Daily market analysis
- Mutual fund companies — Portfolio monitoring
- Individual investors — Buy/Sell decisions
- Fintech startups — Automated trading signals
