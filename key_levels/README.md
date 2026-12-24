# Key Levels

Two separate sets of levels in one indicator, with their labels spaced together:

- **Key Levels:** previous monthly, weekly and daily highs and lows.
- **True Opens:** the eight Quarterly Theory true opens. Their rules are in the
  [True Opens README](../true_opens/README.md) and are unchanged.

Built for live trading and Bar Replay. All times are New York. It replaces
[Key Levels Old](../key_levels_old/); the high and low code is new.

## Previous highs and lows

| Level | Label | Abbreviated | How many | Shown on |
|---|---|---|---|---|
| Month | `Jul 2026 Previous Monthly High` | `Jul 2026 PMH` / `PML` | 3 (1-6) | Monthly and lower |
| Week | `Previous Weekly High` | `PWH` / `PWL` | 1 | Weekly and lower, and monthly with Show on Monthly Chart |
| Day | `Thu 12/10 Previous Daily High` | `Thu 12/10 PDH` / `PDL` | 3 (1-6) | Daily and lower |

- **When they change:** at the next open. A finished day becomes the previous day at
  18:00, a week at Sunday 18:00, and a month when the next month's first session
  opens. Over a weekend the previous day is still Thursday until Sunday 18:00.
- **Day names:** the trading day. For futures, the session that opens Sunday 18:00
  is Monday's.
- **Price:** the high or low of the monthly, weekly or daily candle.
- **Where lines start:** on the chart's own candle that made the price, so a
  15-second chart marks the exact 15-second candle. If that candle is older than the
  chart's loaded history, the line starts at the period's open, off the left edge.

**When Taken** (a wick touch counts), set separately for months, week and days:

| Setting | Result |
|---|---|
| Keep (default) | The line runs on to its label |
| Stop at take | The line ends at the candle that took it, with the label at its middle, above a high and below a low |
| Remove | The line and label are deleted |

## Settings

| Section | Settings (default) |
|---|---|
| General | Label Offset (10 bars), Show Price in Label (off), Spread Overlapping Labels (on), Label Spacing (2% of view), Max Label Move (0 = no limit), Skip Spread When Crowded (off). These apply to every level |
| Previous Monthly High / Low | Show (on), Months (3), High and Low each with line color, type, width and text color, size, Bold (blue `#2962FF` / dark red `#801922`, Solid, 2, Small, Bold), When Taken (Keep), Abbreviate (off) |
| Previous Weekly High / Low | Same, Dotted; Show on Monthly Chart (on) |
| Previous Daily High / Low | Same as monthly, width 1; Days (3) |
| True Opens | Session Lines, then all eight true opens, each with its own switch, line, text, Date and Abbreviate |

## Changes

| Version | Change |
|---|---|
| 2.0.2 | True Monthly Open on daily and higher charts reads 4-hour candles again; 2.0.1 gave a different price on 24-hour markets such as BTC |
| 2.0.1 | True opens read their price from the candles inside each chart bar on charts above 15 minutes, to correct them in Bar Replay on 1-hour, 4-hour and daily |
| 2.0.0 | New indicator, built from True Opens 0.3.2 with previous monthly, weekly and daily highs and lows |
