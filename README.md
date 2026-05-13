# ORB + VWAP Trading Bot

An automated intraday algorithmic trading bot for the Indian equity market (NSE), built on Zerodha’s Kite Connect API. Runs end-to-end without intervention — auto-login, signal scanning, order placement, position management, and end-of-day exit — across a 19-stock universe of liquid mid-caps.

## The problem

Most retail algo trading content in India falls into two buckets: oversimplified scripts that break the moment markets behave non-trivially, or institutional-grade frameworks that aren’t realistic for retail capital. I wanted to build something in the middle — a strategy I actually understand, on a universe I can scan in real-time, with risk rules that respect actual retail risk tolerance.

## Strategy

The bot trades **Opening Range Breakout (ORB) confirmed by VWAP**.

For each stock in the universe, on every trading day:

1. The bot tracks the high and low of the first 15 minutes of trading (9:15–9:30 AM IST). This defines the *opening range*.
1. After 9:30, it watches for the price to break above the range high **AND** trade above session VWAP. VWAP acts as a directional filter — breakouts that aren’t supported by volume-weighted price action get rejected, which removes a meaningful chunk of false signals.
1. On a confirmed signal, the bot places a market order with a stop-loss below the opening range low and a target at 2× the stop distance — a fixed 1:2 risk-to-reward ratio.
1. The position is managed automatically: unrealized PnL tracked tick-by-tick, exit at stop or target, force-close any open position before 3:20 PM to avoid overnight risk.

Maximum loss per trade is hard-capped at ₹500. Position sizing is back-calculated from the stop-loss distance so that risk-per-trade stays constant regardless of the stock’s absolute price.

## Stock universe

19 stocks selected from the Nifty 200, filtered for last-traded price under ₹300. The filter does two things: keeps the universe affordable to trade with modest capital across all 19 names simultaneously, and skews the basket toward higher-volatility mid-caps where ORB strategies have historically had more edge than on mega-caps.

Current universe: `IDFCFIRSTB`, `DEVYANI`, `PNB`, `MOTHERSON`, `CANBK`, `GAIL`, `IOC`, `SAIL`, `KANSAINER`, `WIPRO`, `TATASTEEL`, `NYKAA`, `CROMPTON`, `ONGC`, `FEDERALBNK`, `BANKBARODA`, `BPCL`, `POWERGRID`, `ITC`.

## Architecture

The bot runs as two coordinated Python processes — a login module and the strategy engine — talking to Zerodha’s Kite Connect over REST and WebSocket.

**Login flow.** Zerodha enforces a fresh login every trading day for compliance reasons, which is the single biggest friction point for retail algo trading in India. The bot solves this with a Selenium-driven Chrome session: it opens the Kite login page, enters credentials, generates the 6-digit TOTP locally from the seed key via `pyotp`, submits, and extracts the access token from the post-login redirect URL. End-to-end the bot logs itself in in ~15 seconds with zero manual input. The access token stays valid until midnight, so the bot runs on a single auto-login per trading day.

**Trading flow.** Once authenticated, the strategy engine fetches instrument tokens for the 19 stocks, subscribes to live tick data over WebSocket, computes the opening range and VWAP from 1-minute historical candles, and runs the signal logic on every tick after 9:30 AM. Orders are placed via the REST endpoint with automatic stop-loss and target legs.

> *Architecture diagram to be added — draw.io export coming.*

## Live test

First end-to-end live test in real market conditions: **31 March 2026**, running all 19 stocks for the full trading session.

> **TODO — fill in real numbers from your logs:** trades taken, win/loss split, gross return %, biggest winner, biggest loser. Two or three lines is enough. Keep it specific.

## Tech

- **Language:** Python 3.13
- **Broker API:** Zerodha Kite Connect (REST + WebSocket)
- **Auth:** Selenium + pyotp for fully automated daily login
- **Data:** Real-time tick data via Kite WebSocket; 1-minute historical candles for ORB and VWAP calculation
- **Storage:** Local CSV/JSON logs for trades, signals, and PnL

## Roadmap

- **Expand to Nifty 100.** Move from 19 stocks to the full Nifty 100 universe with a volume-strength ranking system, so the bot allocates capital to higher-conviction signals first when multiple breakouts fire simultaneously.
- **Daily loss circuit-breaker.** A cumulative PnL ceiling that pauses fresh entries once breached — protects against a single bad day compounding.
- **Historical backfill.** Run the strategy on 6 months of historical 1-minute data to validate the live results and tune the VWAP filter threshold.

## A note on code visibility

The source code is intentionally not public. This is a live strategy running real capital — making it open-source would invite both unnecessary security risk and the “is this still your edge if it’s public” question that every serious algo trader eventually faces. Happy to walk through the architecture, the design decisions, or specific code in a conversation or interview.

-----

**Built by [Hriday Mehta](https://www.linkedin.com/in/hridaymehta56)** — Product Manager working on cross-border payments and US equity investments at Axis Bank. Reach out: mehtahriday5@gmail.com.
