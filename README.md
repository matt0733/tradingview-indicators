# TradingView Indicators

Pine Script v6 indicators for TradingView, built for intraday futures (index
futures such as MNQ/NQ first, plus metals, energy and Treasuries) and ICT-style
trading. All times are New York unless noted.

| Indicator | Version | What it does |
|---|---|---|
| [SMT Divergence](smt_divergence/) | 2.0.0 | Marks SMT divergence between the chart and one or two comparison markets (ES, YM by default) |
| [Key Levels](key_levels/) | 2.0.2 | Previous monthly, weekly and daily highs and lows, plus the eight Quarterly Theory true opens, with labels spaced together; built for live trading and Bar Replay |
| [Key Levels Old](key_levels_old/) | 1.16.1 | Previous monthly, weekly and daily highs and lows, monthly, weekly, daily and midnight opens, monthly and previous-day closes, and the 07:00-09:00 premarket high and low, labelled by period |
| [Core Levels](core_levels/) | 1.6.0 | A simplified, current-only set: previous month, week and day highs and lows (up to 3 days), previous day close, Asia, London, NY AM and NY PM highs and lows, midnight open, premarket high and low, the RTH opening range gap, and the current NWOG and NDOG; built for live trading and Bar Replay |
| [True Opens](true_opens/) | 0.3.2 | Quarterly Theory true opens: yearly, monthly, weekly, daily, and the Asia, London, NY AM and NY PM sessions, one line each |
| [Opening Gaps](opening_gaps/) | 1.9.1 | New Week, New Day and RTH opening gaps with mid and quarter levels; RTH per market (equities, Treasuries, energy, metals) |
| [Sessions](sessions/) | 1.10.0 | Asia, London, NY AM, Lunch and NY PM session boxes with high/low level lines |
| [Macros](macros/) | 1.2.0 | Boxes over the hourly :50–:10 macro windows with a line at each macro's open |
| [Matt Cloud](matt_cloud/) | 1.1.0 | A trend cloud from a 4 EMA, 20 EMA and 20 SMA, with alerts when the cloud flips |
| [Chart Label](chart_label/) | 1.5 | A small table showing ticker, timeframe and date, for screenshots |

Each folder has a README covering its settings and behaviour.

## Installing an indicator

1. Open the indicator's `.pine` file and copy its contents.
2. In TradingView, open the **Pine Editor** and choose **Open → New indicator**.
3. Select everything in the editor, paste, and **Save**.
4. Click **Add to chart**.

To update to a newer version, paste the new file over the saved script and save
again. Settings on a chart are kept by position, so if a new version adds or
reorders inputs, remove the indicator from the chart and add it again.

## Data

SMT Divergence reads other markets (ES and YM by default). If you don't have
real-time data for a comparison market, TradingView delays it, and live SMTs
against that market will be late or missing.

## License

[CC BY-NC 4.0](LICENSE): free to use, share and adapt for non-commercial
purposes, with credit to matt0733. Commercial use needs permission.
