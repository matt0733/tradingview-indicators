# True Opens

Marks the true open of each Quarterly Theory cycle: the opening price of the first
candle of the cycle's second quarter (Q2). There is never more than one line per
level, so at most eight on the chart. All times are New York.

## Levels

| Level | Short label | Candle whose open is used | Clears at |
|---|---|---|---|
| True Yearly Open | `TYO` | Weekly, first full week of April | Sunday 18:00, first full week of January |
| True Monthly Open | `TMO` | 4-hour, Sunday 18:00 of the second full week | Sunday 18:00, next month's first full week |
| True Weekly Open | `TWO` | 1-hour, Monday 18:00 | Sunday 18:00 |
| True Day Open | `TDO` | 15-minute, 00:00 | 18:00 |
| True Session Open - Asia | `TSO - Asia` | 5-minute, 19:30 | 18:00 |
| True Session Open - London | `TSO - London` | 5-minute, 01:30 | 18:00 |
| True Session Open - NY AM | `TSO - NY AM` | 5-minute, 07:30 | 18:00 |
| True Session Open - NY PM | `TSO - NY PM` | 5-minute, 13:30 | 18:00 |

A level appears as soon as its candle opens. Between clearing and the next true
open it has no line: no yearly line from January to early April, for example, and
no daily line from 18:00 to midnight.

**Distortion weeks.** A week that opens in one month and ends in the next is not
counted, even when Monday is the 1st. The month's first full week is the first one
whose Sunday open falls inside it. The old monthly and yearly levels stay up
through a distortion week.

**Sessions.** All four session lines belong to the trading day, which opens at
18:00. They clear together at 18:00, and each comes back at its own true open:
Asia at 19:30, London at 01:30, NY AM at 07:30 and NY PM at 13:30. Friday's lines
clear at Sunday's 18:00 open.

**Crypto and other 24/7 markets.** The week turns at Sunday 17:00, so the weekly
line clears at 17:00 instead of 18:00 (BTCUSDT.P, Dec 20, 2026). Crypto candles
start on UTC times, so the monthly level uses the 4-hour candle that opens at 19:00
New York time (20:00 in summer), and the yearly uses the weekly candle that opens
Sunday at 20:00.

**Late candles.** If nothing trades at the exact time, the first candle to print
within that Q2 is used. If none prints before Q2 ends, there is no level for that
cycle (for example NY PM on an early-close day).

**Source timeframes.** Each level is read from the timeframe in the table whatever
the chart's timeframe, so its price is the same on every chart. On a chart with
larger candles the line starts at the candle containing the open.

## Settings

| General | Default | |
|---|---|---|
| Session Lines | Whole trading day | Or **Current session only**: a session's line clears when the next session starts |
| Label Offset (bars) | 10 | How far past the current bar the labels sit |
| Show Price in Label | Off | |
| Spread Overlapping Labels | On | Spaces out labels that are too close, joined to their lines by leaders |
| Label Spacing (% of view) | 2.0 | Roughly one label's height |
| Max Label Move | 0 | In label heights; 0 = no limit |
| Skip Spread When Crowded | Off | Leaves labels on their lines when too many are in view |

Each level has its own Show switch, line color, type and width, text color, size,
placement (Top, Middle, Bottom) and bold, plus Date (adds the date of the open) and
Abbreviate (on by default). The day level also has **Add "Midnight Open" to Label**
(on by default): "TDO / Midnight Open", or "True Day Open / Midnight Open" when
Abbreviate is off.

## Notes

- The yearly open comes from the chart's own symbol. A single contract such as
  MNQH2027 uses that contract's price in April; a continuous chart such as MNQ1!
  uses the contract that was in front then, and back-adjustment changes the price.
- The NY PM open is not listed in the Quarterly Theory guide. It follows from
  splitting the 12:00-18:00 session into 90-minute quarters.
- **Bar Replay on 1-hour and higher charts:** when stepping, TradingView gives the
  script the newest bar as one merged candle, so a session's price can first show
  the chart bar's open and correct itself some bars later. Replay on 15-minute
  charts and lower gave the exact price at once. Starting replay partway
  through a 1-hour or 4-hour candle can also leave that candle's session blank, or
  still showing the previous day's line (gold, Nov 28, 2025 at 13:40).
- **A gap in trading** shows as a missing or late level. On Nov 28, 2025 MNQ has
  no candles from 21:40 the evening before until 08:30, so that day has no daily or
  London line, and the NY AM line uses the 08:30 candle, the first one in its
  07:30-09:00 window.
