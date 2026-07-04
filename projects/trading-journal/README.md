# Edge Ledger — Trading Journal Analyzer

A single-file, TradeZella-style trading journal that runs entirely in the browser.
Open `index.html` — no build step, no server, no dependencies. All data stays in
your browser's `localStorage`.

## Features

- **Performance dashboard** — net P&L, win rate, profit factor, expectancy ($ and R),
  max drawdown, daily P&L calendar (monthly, with weekly totals), equity curve,
  R-multiple distribution, P&L by setup / weekday / month, and a setup scorecard.
- **Trade log** — add trades manually (P&L, P&L% and R-multiple are derived from
  entry/exit/stop/size when left blank), sort, filter, expand post-trade notes,
  export CSV/JSON.
- **Import** — drag-and-drop CSV or JSON with automatic column detection
  (`date, ticker, side, entry, exit, stop, target, size, pnl, r, setup, notes`
  plus dozens of synonyms). Dedicated adapters for:
  - TradingView Strategy Tester "List of Trades" export (paired entry/exit rows)
  - Tradovate / Topstep performance CSV (`buyPrice`/`sellPrice` + timestamps)
  - FTMO / MT4 / MT5-style exports via the generic header mapper
  - Re-importing the same file is safe — duplicates are skipped.
- **Auto-sync** — point the app at any URL that serves trades as CSV/JSON
  (published Google Sheet, prop-firm export link, webhook relay) and it polls on
  an interval and merges new trades. Includes a step-by-step guide for relaying
  **TradingView alert webhooks** through a Google Sheet, with a copy-paste alert
  payload template.
- **Analyst report** — auto-generated quant + psychology review: executive summary
  (strengths / fatal flaws), statistical edge analysis, risk management,
  psychology profile mined from your post-trade notes (FOMO, revenge, hesitation,
  discipline…), and a concrete action plan. Downloadable as Markdown or printable.
- **Backtest lab**
  - *What-if replay*: re-run your own journal under different rules — filter
    setups/weekdays/direction, fixed %-of-equity risk, hard −1R stop, fixed-R
    take profit, daily loss limit, skip tilt-flagged trades — and compare the
    simulated equity curve against what actually happened.
  - *Strategy backtester*: upload OHLC candles (or generate a synthetic series)
    and test SMA crossover, RSI mean-reversion, or Donchian breakout rules with
    costs, versus buy & hold.
- **Sample data** — one click loads a realistic 88-trade demo journal so every
  feature can be explored immediately.

## Data format

Minimal CSV the importer accepts (see `sample-trades.csv`):

```csv
date,ticker,side,entry,exit,stop,size,pnl,setup,notes
2026-06-01,NQ,long,18250,18310,18225,2,240,ORB,Clean execution
```

Only `date` plus either `pnl` or `entry`+`exit` are required; everything else is
derived or optional. JSON arrays with the same field names also work.

## Privacy

There is no backend. Trades never leave the browser except when *you* configure
a sync URL, which the app only ever reads from.
