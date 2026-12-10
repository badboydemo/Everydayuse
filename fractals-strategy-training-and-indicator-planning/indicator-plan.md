# Fractal Model indicator: the plan

**Plan only. No code is written. Nothing is built yet.** It will be built later, while connected to TradingView.

Read with: `strategy.md` (the rules), `answer-sheet/index.html` (the questions). Tags like `[A2.1]` are sheet ids. "Proposal" means my suggestion, not a decision. "Default" means what the indicator does **until you answer that id**.

---

## 1. Purpose, and what it will not do

It watches the New York session for you and tells you, step by step, whether the Fractal Model checklist is passing. It is a **helper for your eyes**, not a robot.

It will:
- read the daily, 1h and 4h charts and show the bias,
- label what London did and pick one of the three setups (or skip the day),
- mark the sweep, the CISD, the entry zone, the stop and the target,
- show reward vs risk,
- send **alerts** when something happens.

It will not:
- **place, change or close orders. Never.** Alerts only `[I14]`.
- manage your risk, your lot size or your stop `[B4.2, B4.3]`,
- claim to be tested. Nothing is backtested yet,
- trade anything outside the PDF's concepts. SMT, standard deviations and the 4H power of three stay optional and manual at first `[A6.2, I3]`.

---

## 2. The timeframe cascade: who owns what

Each timeframe answers **one** question. A lower one never overrules a higher one.

| Level | Owns | Reads | Source |
|---|---|---|---|
| **Daily** | The **bias**: up, down, or none | The **last closed** daily candle. A C2 closure: sweep a previous high/low, close back through it | PDF p.1 step 1 `[B1.1, A1.2, settled]` |
| **1h** | The **confirmation**: a CISD in the same direction, in before 08:30 | Closed 1h candles | PDF p.1 step 2, p.6 `[A3.x, settled]` |
| **4h / 1h** | The **alignment**: a candle 2 closure or candle 3 continuation in the bias direction, and the wick already formed | Closed 4h or 1h candles | PDF p.6 |
| **15m** | **Reading the day**: London box, which setup, where the series of candles is | Closed 15m candles (30m if messy) | Notes 01 to 03 |
| **5m** | **The trigger and the entry**: sweep, CISD, entry zone, stop, target | Closed 5m candles | Notes 01 to 03 |

Which chart pairs with which is **not decided**. The PDF says 4h to 15m or 1h to 5m. The videos read 15m and enter 5m `[A7.1 and A7.4 open]`. Default until A7.4 is answered: the **entry chart is whichever of 5m or 15m you open**. The alignment check uses the 4h when you are on 15m, and the 1h when you are on 5m (the PDF pairs).

The cascade runs top-down and **stops at the first fail**. If the daily has no C2, nothing below it runs.

---

## 3. Behaviour rules

These are mostly the safety proposals P1 to P7 in the sheet. They stay proposals until you tap Approve.

1. **Closed candles only for higher timeframes** `[P1]`. The daily, 4h and 1h data come from candles that have finished. No peeking at a candle still forming.
2. **No repainting** `[P2]`. A signal printed on a closed candle never moves or disappears.
3. **Works once per finished candle** `[P5]`. Not on every tick.
4. **Resets every day** `[P4]`. Yesterday's setup cannot leak into today. The reset happens when the chart's own daily candle changes (default until `[B1.2]`). This is safe either way: at 08:30 New York, the last closed daily candle is yesterday's under both a 17:00 cut and a 00:00 cut. Only its exact high, low and close can differ.
5. **Wrong chart timeframe.** If the chart is higher than the entry timeframe (for example 1h or 4h), the dashboard shows **"switch to 5m/15m"** and nothing else runs.
6. **Fixed drawing budget** `[P3]`. Only today and yesterday are drawn. Older boxes and lines are deleted. About a dozen objects a day.
7. **Bad data shows NO SIGNAL** `[P6]`. Holiday, gap, missing daily candle: it says so. It never guesses.
8. **Every signal explains itself** `[P7]`. Each row shows pass or fail, and the failing row says why ("sweep not seen").
9. **One setup a day.** The PDF says "trade one setup" in the NY AM window (p.2). After the first signal finishes (target, stop, or window end) the day is locked. A second attempt or re-entry is not decided `[B4.4]`. Default: locked.
10. **Times use the New York clock**, so winter and summer time follow automatically `[B9.1, default]`. Local time (UTC+2): today (EST) 08:30 NY = 15:30; after the US change in March (EDT) = 14:30 if your clock stays at UTC+2.

---

## 4. The per-day state machine

One state at a time. The state shows in the last dashboard row.

| # | State | Enters when | Leaves to |
|---|---|---|---|
| 0 | **RESET** | New daily candle | 1 |
| 1 | **READING BIAS** | Always at start | 2 if the last closed daily candle is a C2. **NO BIAS** (day over) if not |
| 2 | **WAITING 1h** | Bias set | 3 if a same-direction 1h CISD closes. **STAND ASIDE** (day over) if the 1h disagrees, or has no CISD when 08:30 arrives |
| 3 | **LONDON READ** | 1h confirmed, at the 05:00 close | 4 with a label. **SKIP** (day over) if London formed both reversal and expansion. **UNCLEAR** if unsure `[I4]` |
| 4 | **WATCHING** | Setup 1, 2 or 3 picked. Window opens 08:30 | 5 when the sweep is seen |
| 5 | **SWEPT: waiting for CISD** | Sweep seen | 6 on a body close through the series. Stays in 5 if the first try fails and price makes a new extreme (the series is re-marked, notes 01, 03). **EXPIRED** at 12:00 |
| 6 | **CISD CONFIRMED** | Entry-timeframe body close through the series | 7 when a zone, stop and target exist |
| 7 | **ARMED: wait for pullback** | Zone, stop, target drawn. R shown | 8 when price enters the zone. **INVALID** if price closes beyond the stop first. **EXPIRED** at 12:00 |
| 8 | **IN ZONE** | Price enters the zone | 9. (It cannot know if you took the trade, so it does not say "in trade") |
| 9 | **DONE** | Target hit, or stop hit | Locked until the next RESET |

Day-over states: NO BIAS, STAND ASIDE, SKIP, EXPIRED, INVALID, DONE.

What "sweep" means per setup (PDF p.3-5, strategy.md section 6):
- **Setup 1:** London's sweep and CISD are already done before NY. NY's trigger is the opposing run then the close-through.
- **Setup 2:** NY sweeps the HTF key level London did not reach.
- **Setup 3:** NY sweeps London's range high or low, usually at 08:30 or 09:30.

Proposal for the Setup 2 / Setup 3 overlap (strategy.md section 5): flat range with no clear high or low = Setup 3, otherwise Setup 2, else UNCLEAR `[I4]`.

---

## 5. The dashboard

A small table at the top of the chart. **8 rows at most**. These are the rows of the sheet's C0 mock-up. Each row shows a tick or "waiting", plus a few words.

| Row | Shows | Example text |
|---|---|---|
| **Bias** | Daily C2 direction | `Bullish (yesterday C2)` |
| **1h confirm** | 1h CISD match, plus the 4h/1h alignment | `Bullish CISD, 4h C3 ok` |
| **London read** | The label | `Consolidation` |
| **Setup** | 1, 2, 3, Skip or Unclear | `3 Manipulation` |
| **Sweep** | What was swept | `London low taken` |
| **CISD** | Body close through the series | `Body closed above` |
| **Entry zone** | The zone, plus reward vs risk | `FVG 99.8-100.6, 2.3R` |
| **State** | The state machine state | `ARMED: wait for pullback` |

### The PDF checklist mapped onto the rows

Auto = the indicator checks it. Manual = you tick it yourself. You can add rows later, but the plan starts at 8.

| PDF box (p.6-7) | Row | Auto or manual |
|---|---|---|
| Daily bias from a C2 closure | Bias | Auto. C1 choice `[A1.3]` default: the candle right before C2 |
| Hourly CISD, same direction as the daily | 1h confirm | Auto. Needs `[A2.1]`, `[B2.1]` (defaults in section 8) |
| 4h or 1h shows a C2 or C3 in the bias direction | 1h confirm | Auto |
| The wick has formed, I am not entering ahead of it | Sweep | Auto (no zone before the sweep) |
| Daily, 4h/1h and entry chart all point the same way | Bias + 1h confirm + CISD | Auto |
| Entry timeframe paired correctly | (message) | Auto: "switch to 5m/15m" `[A7.4]` |
| A protected swing exists, entry at an FVG, POI or continuation swing point | Entry zone | **Manual until `[A7.2]`.** The zone itself (OB or FVG) is auto |
| Invalidation beyond the protected swing, I know the loss | Entry zone | Stop and R are auto. "I know the loss" is manual `[B4.3]` |
| Only these concepts, no extras. A loss is a normal loss | none | Manual |
| Before 08:30: London looked at and labelled | London read | Auto |
| London did not form both reversal and expansion | London read | **Manual until `[B7.1, B7.2]`** (what is "expansion"). The row only flags a suspicious day |
| Exactly one setup picked | Setup | Auto, using the tie-break proposal |
| Setup 1: London swept and a CISD confirmed. Entry from FVG, London-shift OB, or after a sweep | Sweep, CISD, Entry zone | Auto |
| Setup 2: no key level reached. NY swept it. CISD | London read, Sweep, CISD | Auto. Key levels: previous day high/low, equal highs/lows, daily/4h FVG, Asia high/low, range high/low `[B6.1, settled]`. London's own high/low do not count here (London always reaches its own range) |
| Setup 3: London consolidated. NY swept the range low (high) at 08:30 or 09:30. CISD. OB or FVG. Stop beyond the sweep. Target previous day high (low) | Setup, Sweep, CISD, Entry zone | Auto. "Consolidated" is by eye in the videos, so it needs a measure `[I4]` |
| Trading 08:30 to 12:00. If 08:30 formed the manipulation, wait for 09:30 or 10:00 | State | Auto (window). The 09:30 / 10:00 hint is text only |
| Optional extras: SMT, standard deviations, 4H power of three | none | Manual. Shown as info later `[I3]` |

---

## 6. What it draws

Numbers match the sheet's list `[I9]`. You choose which to keep. Default: all 8 on.

| # | Drawing | Notes |
|---|---|---|
| 1 | **London box** (02:00 to 05:00, high to low) | Setup 3 sweeps its edges |
| 2 | **NY window shade** (08:30 to 12:00) | Light shade |
| 3 | **Sweep marker** | A small label on the sweep candle |
| 4 | **CISD line** | At the series line `[A2.1]`, from the series to the confirming candle |
| 5 | **Entry zone** | A box on the OB or FVG |
| 6 | **Stop and target** | Two lines. Stop beyond the sweep. Target per setup |
| 7 | **Status table** | The dashboard |
| 8 | **Reward vs risk** | One number, for example `2.3R` |

Also drawn, thin lines (proposal, from the videos' own charts, note 03 ex 4): **0:00** (midnight open), **8:30 open** and **NYO** (the notes do not say when NYO is). Off by default until you ask.

Every drawing is removed after the next day's reset (the drawing budget).

---

## 7. Mock-up (not to scale, not real data)

**Bullish Setup 3, at the moment the entry zone is armed.** Example prices only.

```
+------------------------------------+
| FRACTAL MODEL        NQ  5m        |
|------------------------------------|
| Bias        OK  Bullish (yday C2)  |
| 1h confirm  OK  Bullish CISD       |
| London read OK  Consolidation      |
| Setup       OK  3 Manipulation     |
| Sweep       OK  London low taken   |
| CISD        OK  Body closed above  |
| Entry zone  OK  FVG 99.8-100.6 2.3R|
| State       ARMED: wait pullback   |
+------------------------------------+

 109 - - - - - - - - - - - - - - - - - TARGET
                                       (prev-day high)
 105                              _/
 104                            _/        2.3R
 103 +-- 1 London box --+       /
 102 | _  _/\_   _      |      /
 101 |/ \/    \_/ \_    |- - 4 CISD line - -
 100 +------------------+  ,-'  [5 entry zone]
  99                    \ /  _/
  98                     \  /
  97 - - - - - - - - - - -\/ - - - - - STOP
                          ^ 3 sweep
     02:00        05:00 08:30 09:30  10:00
     |-- London ---|    |-- 2 NY window -->
```

**The same chart earlier, waiting for the sweep** (state WATCHING, 08:15 New York):

```
+------------------------------------+
| FRACTAL MODEL        NQ  5m        |
|------------------------------------|
| Bias        OK  Bullish (yday C2)  |
| 1h confirm  OK  Bullish CISD       |
| London read OK  Consolidation      |
| Setup       OK  3 Manipulation     |
| Sweep       ..  waiting            |
| CISD        ..  waiting            |
| Entry zone  ..  -                  |
| State       WATCHING (opens 08:30) |
+------------------------------------+
```

**Wrong timeframe, and bad data:**

```
+------------------------------------+
| FRACTAL MODEL   chart is 1h        |
| Switch to 5m or 15m                |
+------------------------------------+

+------------------------------------+
| FRACTAL MODEL        NQ  5m        |
| NO SIGNAL: daily data missing      |
+------------------------------------+
```

The sheet's step-through mock-up (item C0) shows the same flow with a slider.

---

## 8. Settings, and what decides each one

"Default" is what is used until the id is answered. "Settled" means answered from the PDF and the notes. Nothing here is proven.

| Setting | Default | Decided by |
|---|---|---|
| Bias source | Last closed daily candle | `B1.1` settled, reasonable |
| C2 close-back depth | Just back through the level | `A1.1` settled, reasonable |
| Which candle is C1 | The candle right before C2 | `A1.3` **open** |
| Day cut / reset | The chart's own daily candle | `B1.2` **open** |
| Hourly confirm chart | Always the 1h | `A3.1` settled, clear |
| Mismatch | No trade for the day | `A3.2` settled, clear |
| 1h CISD deadline | Before 08:30 | `A3.3` settled, clear |
| CISD line position | First candle's open (top of the run for bullish) | `A2.1` **open** |
| Which numbered candles count | Only a body that closes past the line | `A2.2` **open** (wick excluded by `A2.3` settled, reasonable) |
| Swing for the hourly CISD | The swing at the daily sweep | `B2.1` **open** |
| Body or wick | Body must close | `A2.3` settled, reasonable |
| Timeframe pair | Chart 5m or 15m. Alignment from the 4h (on 15m) or 1h (on 5m) | `A7.4` **open**. Also `I2` |
| London window | 02:00 to 05:00 New York | `A5.3` settled |
| NY window | 08:30 to 12:00 | `A5.1` **open** (12:00 used). Gold: `B5.2` **open** |
| Key times | 08:30, 09:30, 10:00 | `A5.2` settled |
| Clock | New York time zone, follows summer time | `B9.1` **open** |
| Key levels list | Previous day H/L, equal H/L, daily/4h FVG, Asia H/L, range H/L. London's own H/L are not key levels for the Setup 2 test; they stay targets and Setup 3 sweep levels | `B6.1` settled, reasonable |
| Skip the day | Manual. Row flags a suspicious day only | `B7.1`, `B7.2` **open** |
| London unclear | Show UNCLEAR | `I4` **open** |
| Entry zone | OB or FVG made by the CISD move | `A6.1` settled. Overlaps: `I7` **open** |
| Stop | Beyond the sweep: past the swept extreme, or the far edge of the OB | `A7.3` settled. Protected swing: `A7.2` **open** |
| Target, Setup 1 | 2R | `B4.1` settled, reasonable |
| Target, Setup 2 | The nearest unswept failure swing on the other side | `B4.1` settled, reasonable |
| Target, Setup 3 | Previous day high (low) | PDF p.5 |
| Minimum reward | Show R. Flag "under 2R" but do not block | `B4.5` **open** |
| Stop moving | Never. The indicator does not trail | `B4.2` **open** |
| Risk per trade | Not used | `B4.3` **open** |
| After a stop-out | Day locked | `B4.4` **open** |
| Optional extras | Off. Manual | `A6.2` settled. `I3` **open** |
| Strictness | All boxes, extras as info | `I3` **open** |
| Swing size | 2 candles each side (no source, a guess) | `I5` **open** |
| Tiny FVGs | Take every gap | `I6` **open** |
| Preview while forming | Confirmed only | `I1` **open** |
| Alerts | CISD confirmed, price in zone, stop or target hit | `I8` **open** |
| Drawings | All 8 | `I9` **open** |
| Table size | Compact, 8 rows | `I10` **open** |
| Quiet days | Never filter, you decide | `I13` **open** |
| Orders | Never. Alerts only until you answer | `I14` **open** |
| Safety rules | Applied as written | `P1` to `P7`, **open** until approved |
| Test | You mark about 10 past days | `I15` **open** |
| Backtest version | Not planned | `I16` **open** |
| TradingView plan, gold feed | Unknown | `I11`, `I12` **open**. They limit history and daily cut |

---

## 9. Build order and test plan

**Phases.** Each ends with something you can look at on the chart.

| Phase | Builds | Done when |
|---|---|---|
| 1 | Clock and sessions: London box, NY shade, key times, day reset | The boxes sit on the right hours in winter and summer |
| 2 | Daily bias and 1h confirm | Bias matches your marks on past days |
| 3 | London read and setup picker | The label matches yours |
| 4 | Sweep and CISD on 5m / 15m | Markers appear only after the close |
| 5 | Entry zone, stop, target, R | Boxes match your hand-drawn ones |
| 6 | Dashboard and the state machine | Every state in section 4 can be reached on a replay |
| 7 | Alerts | One alert per event, no duplicates |
| 8 | Test against your answer key | Section below |
| 9 | Optional extras (SMT, standard deviations, 4H power of three) | Only if you still want them |

**Test plan (needs `I15`).**
1. You mark about **10 past days** by hand as the answer key: bias, 1h yes/no, London label, setup or skip, sweep and CISD time, zone, outcome.
2. The indicator runs on the same days. We compare each row. Every mismatch is one of: your rule was unclear (fix the rule), the indicator was wrong (fix the build), or you changed your mind (note it).
3. Replay check for repainting: step through a day bar by bar. Signals must not move.
4. Run it across the March clock change and a holiday.
5. Proposal for "good enough": same setup choice and same bias on at least 9 of 10 days. That number is only a suggestion.

---

## 10. Verify at build

Pine-specific points I have not checked and must not assume:
- Reading daily, 4h and 1h closed candles without peeking: the exact higher-timeframe call settings that avoid repainting, and how the lookahead setting behaves on historical versus live bars.
- Session and time handling in the New York time zone, including the two DST weeks where New York and your clock disagree.
- The daily candle's start time for your symbol and feed (differs by feed `[I12]`).
- Object limits per script (boxes, lines, labels, tables) and how deleting old drawings works.
- Alerts: how to fire once per closed bar and how that behaves in the mobile app.
- Intraday history length for your plan `[I11]`.
- How to detect the 1h and 4h series of candles cheaply while the chart is on 5m.
- Whether a table can sit at the top on the phone app at 8 rows.

---

## 11. Open questions that block the build

Cannot start the matching part without these:
1. **`A2.1`, `A2.2`**: where the CISD line sits, which candles count. Needed for phases 2 and 4.
2. **`A7.2`**: what the protected swing is. Needed for the entry zone and stop, phase 5.
3. **`B2.1`**: which swing the hourly CISD measures from. Needed for phase 2.
4. **`A7.4`**: which timeframe pair. Needed for phase 2 and the wrong-timeframe message.
5. **`B7.1`, `B7.2`**: what "expansion" means. Needed to automate the skip rule. Until answered it stays manual.
6. **`I15`**: you marking about 10 days. Needed for phase 8.

Can start with the default: `A1.3`, `B1.2`, `B4.2` to `B4.5`, `B5.2`, `B9.1`, `I1` to `I13`, and approval of `P1` to `P7`. Please still answer them. A wrong default can look right until it costs you.
