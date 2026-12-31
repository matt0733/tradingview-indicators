# Key Levels

Four separate sets of levels in one indicator:

- **Key Levels:** previous monthly, weekly and daily highs and lows, the premarket high
  and low, and monthly, weekly and daily opens and closes.
- **True Opens:** the eight Quarterly Theory true opens.
- **Sessions:** the high and low of the Asia, London, NY AM, Lunch and NY PM sessions, with
  optional boxes and midpoints.
- **Gaps:** weekly (NWOG), daily (NDOG) and regular session (RTH) opening gaps, with their
  50% and quarter levels.

All labels at the right edge are spaced together. Turn **Space Labels with Key Levels** off (in
Session High / Low Lines) to place session labels on their own; they can then overlap the others.

Built for live trading and Bar Replay. All times are New York; Sessions has its own
Timezone setting.

It replaces three earlier indicators, kept as Git tags: Key Levels Old 1.16.1
(`key-levels-old-1.16.1`), True Opens 0.3.2 (`true-opens-0.3.2`) and Sessions 1.10.0
(`sessions-1.10.0`).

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

## Premarket high and low

`Premarket High` and `Premarket Low`, or `PMKT-H` / `PMKT-L` abbreviated: the high and
low between 07:00 and 09:00 New York.

- They appear at 07:00, follow new highs and lows until 09:00, then hold until the new
  trading day opens at 18:00. From 18:00 to 07:00 there are none.
- Each line starts on the chart's candle that set the price (the first one, if the
  price was reached more than once).
- Takes count from 09:00. **When Taken** works as above.
- Shown on 4-hour and lower charts, not on range or tick charts. On charts above 15
  minutes the prices come from the smaller candles inside each bar, so a 4-hour bar
  that doesn't line up with 07:00 and 09:00 still gives the right prices.

## Opens and closes

| Level | Label | Abbreviated | How many | Shown on |
|---|---|---|---|---|
| Previous Monthly Open | `Nov 2026 Previous Monthly Open` | `Nov 2026 PMO` | 1 (1-6) | Monthly and lower |
| Current Month's Open | `Dec 2026 Monthly Open` | `Dec 2026 MO` | 1 | Monthly and lower |
| Previous Monthly Close | `Nov 2026 Previous Monthly Close` | `Nov 2026 PMC` | 1 (1-6) | Monthly and lower |
| Weekly Open | `Weekly Open` | `WO` | 1 | Weekly and lower, and monthly with Show Weekly Open on Monthly Chart |
| Previous Day Close | `Previous Day Close` | `PDC` | 1 | Daily and lower |
| Daily Open | `Daily Open` | `DO` | 1 | Daily and lower |

- **When they change:** at the next open, like the highs and lows. The weekly and daily
  opens are the current week's and trading day's.
- **Price:** the open or close of the monthly, weekly or daily candle.
- **They always run to their labels**, even after price trades through them.
- **Opens** start on the period's first candle.
- **Close Price** applies to both closes:

| Close Price | Price | Line starts on |
|---|---|---|
| Settlement (default) | The monthly or daily candle's close. For CME futures that is the settlement price, so it can differ from the last trade | The last candle of the day that traded at that price, or the closest one if none did |
| Last Trade | The close of the period's last candle on the chart | That candle |

On daily and higher charts, and for closes older than the loaded history, both options
use the monthly or daily candle's close.

There is no separate Midnight Open: it is the True Day Open, whose label can include
"Midnight Open".

## True opens

The true open of each Quarterly Theory cycle: the opening price of the first candle of
the cycle's second quarter (Q2). There is never more than one line per level, so at
most eight.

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

**Source timeframes.** Each level's price is the open of the candle in the table
whatever the chart's timeframe, so it is the same on every chart. On a chart with
larger candles the line starts at the candle containing the open, and the price is
read from the list of smaller candles inside it, which is also right in Bar Replay.

**Contract or continuous.** The yearly open comes from the chart's own symbol. A
single contract such as MNQH2027 uses that contract's price in April; a continuous
chart such as MNQ1! uses the contract that was in front then, and back-adjustment
changes the price.

**NY PM** is not listed in the Quarterly Theory guide. It follows from splitting the
12:00-18:00 session into 90-minute quarters.

**A gap in trading** shows as a missing or late level. On Nov 28, 2025 MNQ has no
candles from 21:40 the evening before until 08:30, so that day has no day or London
line, and the NY AM line uses the 08:30 candle, the first one in its 07:30-09:00
window.

## Sessions

Shown on 1-hour and lower charts.

| Session | Default time (New York) | Color |
|---|---|---|
| Asia | 18:00-01:00 | Orange |
| London | 01:00-07:00 | Blue |
| NY AM | 07:00-11:30 | Green |
| Lunch | 11:30-13:30 | Grey |
| NY PM | 13:30-16:00 | Purple |

- **High and low lines** appear when the session ends, starting on the candle that made the
  price, and run a few bars past the current candle until price takes them. A taken line
  stops at that candle, with its label at the middle.
- **Remove after taken** (off) deletes a line and its label once price takes it. **Extend
  after taken** runs it on for that many more candles first.
- **Show Session Boxes** (off) adds a colored box over each session.
- **Show Previous Sessions** keeps up to 20 previous trading days.
- **In Bar Replay** a session's box and midpoint can take a second or two to catch up after a step.

## Gaps

Shown on intraday charts. Each type shows the current gap and up to 5 previous ones.

| Gap | From | To | Opens on |
|---|---|---|---|
| NWOG | The last trade before 17:00 on Friday | Sunday's 18:00 open | Sunday |
| NDOG | The last trade before 17:00 | The 18:00 open | Monday to Thursday |
| RTH | The regular session's close | The next regular session's open | Monday to Friday |

- **Levels:** high, low, 50%, and 25% / 75% (Quarters). The percentages run from the open
  toward the prior close, so 25% means the gap is a quarter filled.
- **Where lines start:** the high and low on the candle that set each price, the rest on the
  candle that opened the gap.
- **No gap:** when the open equals the prior close, nothing is drawn.
- **Holidays** without a regular session are skipped, so the next RTH gap runs from the last
  real session's close.
- **Bar Replay on charts above 15 minutes:** a new RTH gap uses the session's true open for
  about the last 60 days (5 days for Silver). Further back, it can show the chart candle's
  own open at first.

RTH hours follow **Market** (New York time). Auto picks it from the chart's symbol:

| Market | Hours | Close Price on Auto |
|---|---|---|
| Equity Index, and anything not listed | 09:30-16:15 | Last Trade |
| Treasuries | 08:20-15:00 | Settlement |
| Crude Oil, Natural Gas | 09:00-14:30 | Settlement |
| Gold | 08:20-13:30 | Settlement |
| Silver | 08:25-13:25 | Settlement |
| Copper | 08:10-13:00 | Settlement |
| Custom | Custom Hours | Last Trade |

## Line limit

TradingView allows 500 lines per script. When everything turned on needs more, the oldest
session days are removed first, so Key Levels, True Opens and gaps stay complete.

## Settings

| Section | Settings (default) |
|---|---|
| General (Sessions uses only the label placement settings, and not Show Price in Label) | Label Offset (10 bars), Show Price in Label (off), Spread Overlapping Labels (on), Label Spacing (2% of view), Max Label Move (0 = no limit), Skip Spread When Crowded (off). |
| Previous Monthly High / Low | Show (on), Months (3), High and Low each with line color, type, width and text color, size, Bold (blue `#2962FF` / dark red `#801922`, Solid, 2, Small, Bold), When Taken (Keep), Abbreviate (on) |
| Previous Weekly High / Low | Same, Dotted; Show on Monthly Chart (on) |
| Previous Daily High / Low | Same as monthly, width 1; Days (3) |
| Premarket High / Low | Show (on), High and Low each with line color, type, width and text color, size, Bold (red `#F23645`, Solid, 1, Small, Bold), When Taken (Keep), Abbreviate (off) |
| Opens / Closes | One switch for each level above, each with line color, type and width, text color, size and Bold (black, Dashed, 1, Small, Bold) and Abbreviate (on). Months (1) for the previous monthly opens and closes, Close Price (Settlement) |
| True Opens | Session Lines (Whole trading day, or Current session only: a session's line clears when the next one starts), then all eight true opens, each with its own switch, line, text, placement, Date (off) and Abbreviate (on). The day also has Add "Midnight Open" to Day Label (on) |
| Sessions | Timezone (New York), Show Previous Sessions (20), Box Border Style (None) and Width (1), H-Line Extension (5 bars), Show Session Midpoint (off), Midpoint Style (Dashed) and Thickness (1), Show Session Boxes (off) |
| Session Times | Each session's switch, color, start and end time, box label, and High and Low tags |
| Session Box Labels | Show Box Labels (on), Position (Top Left), Color (black), Size (small) |
| Session High / Low Lines | Show H/L Lines (on), each session's switch, label position (Right) and color, Extend after taken (0 candles), Remove after taken (off), Show Price in Label (on), Show Date in Label (on), Line Style (Solid), Thickness (1), Label Size (small), Labels past line end (on), Space Labels with Key Levels (on). With it on, untaken highs and lows run to the Label Offset instead of the H-Line Extension |
| NWOG, NDOG, RTH Gap | Current (on) and Previous (NWOG on, NDOG and RTH off), each with line color, type and width, text color, size, placement, Date (on) and Bold (on), Mid Line and Quarters with type, width, Bold and Label. Show Last (NWOG and NDOG 5, RTH 2). Quarters are on for RTH only. RTH also has Market (Auto), Custom Hours and Close Price (Auto) |

## Changes

| Version | Change |
|---|---|
| 2.4.1 | Untaken session highs and lows are spaced with the other labels, so labels at the same price no longer overlap. Space Labels with Key Levels turns it off |
| 2.4.0 | Gaps: NWOG, NDOG and RTH, the current one and up to 5 previous. The oldest session days make room when a chart needs more than 500 lines |
| 2.3.1 | Sessions defaults: boxes off, taken lines kept, labels past the line end |
| 2.3.0 | Sessions: high and low lines for five sessions, with optional boxes and midpoints, up to 20 previous days |
| 2.2.0 | Previous monthly opens and closes (1-6 months), the current month's open, Weekly Open, Previous Day Close and Daily Open, with Close Price (Settlement or Last Trade) |
| 2.1.2 | Abbreviate is on by default for the previous monthly, weekly and daily highs and lows |
| 2.1.1 | Premarket abbreviations are `PMKT-H` / `PMKT-L`, so they can't be confused with the previous month's `PMH` / `PML` |
| 2.1.0 | Premarket High / Low (07:00-09:00 New York), cleared when the new trading day opens at 18:00, with When Taken and Abbreviate |
| 2.0.2 | True Monthly Open on daily and higher charts reads 4-hour candles again; 2.0.1 gave a different price on 24-hour markets such as BTC |
| 2.0.1 | True opens read their price from the candles inside each chart bar on charts above 15 minutes, to correct them in Bar Replay on 1-hour, 4-hour and daily |
| 2.0.0 | New indicator, built from True Opens 0.3.2 with previous monthly, weekly and daily highs and lows |
