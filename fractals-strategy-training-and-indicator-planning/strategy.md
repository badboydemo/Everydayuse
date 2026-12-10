# Fractal Model: the strategy on one page

**Source of truth: the PDF** (TTrades "Keep It Simple" guide, checklist version). Three TTrades videos fill the gaps (notes 01, 02, 03 in `video-notes/`). Where they disagree, the PDF rule comes first, then a one-line **Video variant**, then the sheet id that is still open.

How to read the tags:
- `[A2.1]` etc. = an id in `answer-sheet/index.html`.
- "Using X until A2.1 is answered" = a provisional default, not a decision.
- "Note 02 ex 1" = video note 02, example 1.

**Two honest lines.** Every video example was hand-picked and marked with hindsight, and nothing here is backtested yet. Every example is crude oil, ES or NQ. None is gold, and the gold window is still open `[B5.2]`.

---

## 1. The rule in one line

Trade the **New York session only**, and only when the **daily bias**, the **1h confirmation** and a **protected swing on the entry chart** all point the same way. Otherwise stand aside. (PDF p.1)

Five steps, every session, in order. Skip none, add nothing. (PDF p.1)
1. Mark the daily bias. 2. Confirm on the 1h with a CISD. 3. Pick the timeframe pair. 4. Let the wick form, then wait for continuation. 5. Enter from a protected swing.

---

## 2. Daily bias

**Rule (PDF p.1 step 1).** Look for a **candle 2 (C2) closure** on the daily chart: price sweeps a previous high or low, then closes back through that level.
- Sweeps a low, closes back above it: **bullish**.
- Sweeps a high, closes back below it: **bearish**.

What the notes settle:
- Close back just through the level is enough. No "past the middle" rule `[A1.1, settled]`.
- The bias is set at C2 and you trade the **next** day. C3 is not required `[A1.2, B1.1, settled]`. The videos say "reversal candle" and "next day" (note 01 ex 3, note 02 ex 5), never "C1/C2/C3".
- Open: which candle is C1 when several came before `[A1.3]`. Using "the candle right before C2" until A1.3 is answered.
- Open: when a "day" starts `[B1.2]`. Using the chart's own daily candle until B1.2 is answered. The videos use the **00:00 New York open** as a level, not as the day cut (notes 01, 02, 03).

---

## 3. 1h confirmation

**Rule (PDF p.1 step 2, p.6).** On the **1h**, find the swing high or low and the series of candles that made it. Wait for price to **close through that series** (a CISD). A bullish daily C2 needs a **bullish** 1h CISD. A bearish one needs a **bearish** 1h CISD.
- Must be in **before 08:30** `[A3.3, settled]`.
- If the 1h disagrees with the daily: **no trade** `[A3.2, settled]`.
- The body must close through. A wick alone does not count `[A2.3, settled, reasonable]`.
- Open: which swing to measure from `[B2.1]`. Using "the swing at the daily sweep" until B2.1 is answered.
- Open: where the CISD line sits `[A2.1]`. Using "open of the first candle of the series" (the top of the run, for a bullish CISD) until A2.1 is answered. The video frames fit this, with low confidence (notes 01, 03).

**Video variant:** the videos never mention the hourly CISD (notes 01, 02, 03). Rule stays as the PDF says. No open id: the sheet settles it from the PDF `[A3.1]`.

Also on the PDF checklist (p.6): the 4h or 1h chart shows a C2 closure or a **C3 continuation** in the bias direction, and the wick has already formed. Do not enter ahead of the wick.

---

## 4. London read (02:00 to 05:00 New York)

London is for reading only. No trades. Before 08:30, label what it did (PDF p.3-4, p.6):

| London did | Label |
|---|---|
| Swept a high or low, made the daily wick, then a CISD confirmed it | Reversal |
| Never reached a significant PD array or higher-timeframe key level | No key level reached |
| Consolidated, no clear high or low | Consolidation |
| Formed **both** the reversal and the expansion | Skip |

A PD array is a price area where traders expect a reaction. The videos' key levels: previous day high/low, equal highs/lows, a daily or hourly fair value gap, Asia highs and lows, range high/low `[B6.1, settled, reasonable]`. London's own high/low do not count for the Setup 2 test (London always reaches its own range); they stay as targets and as Setup 3 sweep levels.

---

## 5. Setup picker

Pick **exactly one** setup (PDF p.6). Trade one setup in the NY AM window (PDF p.2).

| What London did | Setup | What New York does |
|---|---|---|
| Swept a high/low, made the wick, CISD confirmed | **1. NY Continuation** | Continues London's move: out of FVGs, out of an order block from London's shift, or after a sweep of lows (highs) |
| Did not reach a key level | **2. NY Reversal** | Runs into that level, then reverses on a CISD |
| Consolidated, no clear high/low | **3. NY Manipulation** | Sweeps London's range high or low, CISD, then expands the other way |
| Formed both reversal and expansion | **Skip the day** | The average daily range is likely done |

Doubts, stated plainly:
- **Skip the day** is in the PDF only. No video mentions it `[A4.2, settled]`. Open: what counts as "expansion" `[B7.1, B7.2]`. Until answered, the skip is a manual judgement.
- **Overlap.** The PDF says Setup 3 = London consolidated. Note 03 says London "consolidates **or** fails to reach an HTF level", which is also the Setup 2 condition. The PDF gives no tie-breaker. **Proposal:** a flat range with no clear high or low = Setup 3, otherwise Setup 2. If still unclear, show "unclear" and do not guess `[I4]`.

The same trigger runs through all three: **a sweep, then a CISD, then an entry from a protected swing** (PDF p.4).

---

## 6. The three setup cards

Cards are written **bullish**. Flip every word for bearish (high for low, above for below, up-close for down-close). Mirrors are not repeated below.

### Setup 1: NY Continuation (London reversal)

| | |
|---|---|
| **Trigger** | London sweeps lower after the daily open and makes the low of the day. A CISD confirms bullish delivery. London forms the daily **wick**, New York forms the **body** (PDF p.4). In NY, price makes an opposing run (often at 08:30), then closes through the series of down-close candles. |
| **Entry** | PDF: a continuation from an FVG, an order block formed by London's shift, or after a sweep of lows. **Video variant:** the order block made by that close-through (a propulsion block also works), entered on the 5m (note 02). |
| **Stop** | PDF: beyond the protected swing `[A7.2, open]`. **Video variant:** on the low of the move or on the opposing run (note 02). Using the video stop until A7.2 is answered. |
| **Target** | PDF: none given. **Video variant:** 2R in every example. Bigger options: internal liquidity, the equilibrium of the range (note 02) `[B4.1, settled, reasonable]`. |

**Worked example: note 02, example 1 (crude oil, bullish). Picture: `video-notes/assets/02-london-reversal/example1-oil-5m-trade.jpg`.**
1. Daily: a bullish reversal candle, then continuation up. A daily FVG is marked. Internal liquidity is the first target.
2. 15m, London: price drops into the previous range, prints a down-close candle, then **closes over it**. London reverses. This forms the daily wick.
3. Drop to the 5m. Around **08:30** price sits in a small range, then manipulates (accumulate, manipulate, distribute).
4. Price **closes over the series of down-close candles**. That series is the order block.
5. **Enter** on the order block. **Stop** on the low of the manipulation. **Target 2R**.
6. The order block is retested (a propulsion block forms) and 2R is hit.
7. Back on the 15m: London made the wick, New York made the body.

On the chart: a green target box above the entry line and a grey stop box below it, both starting at the entry candle, with an "8:30" label to the left. Read off the screenshot, roughly: entry 73.68, stop 73.35, target 74.38. That is about 2R.

Video-only extra: if 08:30 manipulates the "wrong" way, a retracement back into the previous range can be the entry (note 02 ex 4). Easy to fit to any day, so treat with care.

### Setup 2: NY Reversal

| | |
|---|---|
| **Trigger** | London did **not** reach a significant PD array or HTF key level, so price keeps going until New York reaches it. NY sweeps that level, then a CISD closes through the series of opposing candles. The CISD filters false moves (PDF p.4-5). |
| **Entry** | PDF: from a protected swing (FVG, point of interest, continuation swing point). **Video variant:** the order block made by the close-through, often one that lines up with the NY open, 08:30 or the midnight open (note 01). |
| **Stop** | PDF: beyond the protected swing `[A7.2, open]`. **Video variant:** on the swept low, or the far edge of the order block (note 01 ex 1-2) `[A7.3, settled]`. |
| **Target** | PDF: none given. **Video variant:** the failure swings and liquidity on the other side, with partials, and "over 2R" (note 01) `[B4.1, settled, reasonable]`. |

Video-only warning: a London low that did not touch an HTF level is a "fake CISD". It can run the lows again. Note 01 only explains this after it happened. Telling real from fake live is not shown.

**Worked example: note 01, example 1 (crude oil 15m, bullish). Picture: `video-notes/assets/01-ny-reversal/example1-oil-15m-trade.jpg`.**
1. Mark the **previous day low** as sell-side liquidity (the red line on the picture). This is the HTF level.
2. London makes a low and moves up, but **never reaches** the line.
3. New York drops, reaches the previous day low and trades below it.
4. Mark the series of down-close candles. The first attempt to close over it **fails**. That tells you price goes lower.
5. A new low is made. A new series of down-close candles lines up with the **NY open**. Price **closes over** it. That is the CISD.
6. **Enter** after the close-over. **Stop** at the bottom of the order block (he could have used the low, but a wider stop ruins the reward to risk). **Target** the failure swings above.

On the chart: green box above the entry, grey box below. Read off the screenshot, roughly: entry 78.21, stop 77.74, target 79.10. That is about 1.9R by my reading, so close to but under his "over 2R". Reading error is possible.

### Setup 3: NY Manipulation

| | |
|---|---|
| **Trigger** | London consolidates with no clear high or low. NY sweeps London's range low, usually at **08:30 or 09:30**. A CISD closes through the series of opposing candles (above down-close candles for bullish) (PDF p.5). |
| **Entry** | **Order block or FVG** (PDF p.5) `[A6.1, settled: either]`. **Video variant:** the order block's mean threshold when it sits in the discount of the range (note 03 ex 2). |
| **Stop** | Beyond the swept low (PDF p.5; note 03 ex 1-3) `[A7.3, settled]`. |
| **Target** | The previous day's high, or a liquidity pool (PDF p.5). **Video variant:** also the other side of the range, 1.75R in note 03 ex 3 `[B4.5, open]`. |

Optional extras, never required `[A6.2, settled]`: SMT, standard-deviation projections (2.0-2.5 near PDH/PDL, 4.0-4.5 for maximum expansion), and the 4H power of three (a 09:30 manipulation points to the 10:00 4H PO3).

**Worked example: note 03, example 4 (NQ 5m, bullish). Picture: `video-notes/assets/03-ny-manipulation/example4-nq-5m-trade-and-std-dev.jpg`.**
1. Daily: price closed over the consequent encroachment of the week, and each day closes over the previous day high. So the **previous day high is the target**.
2. 15m: London takes out one side of its range, trades lower, comes back in, and leaves a failure swing with equal highs next to the previous day high. Nothing significant.
3. Near New York, price **sweeps a low** (external liquidity against the daily flow).
4. 5m: price **closes over the series of down-close candles**. That is the CISD. It leaves an **FVG**.
5. **Enter** on the order block, or on the FVG alone. Both entries hit the target. **Stop** below the swept low.
6. **Target** the previous day high. He adds: the 2.0-2.5 projection lines up with it, 4.0-4.5 with the maximum expansion, and the AM manipulation forms the 4H power of three.

On the chart: green long box (entry to previous day high), grey stop box under the swept low, a line across at the previous day high. Open lines labelled **0:00** (midnight), **8:30** and **NYO**. Read off the screenshot, roughly: entry 18163, stop 18151, target 18204. That is about 3R. The notes do not say when "NYO" is.

---

## 7. Timing

All trade times are New York clock times. The slides say EST. The example screenshots show **UTC-4**, so the instructor's charts were on summer time. His clock times are New York times, not fixed UTC `[B9.1, open]`. Using "always New York clock time" until B9.1 is answered.

Your local time is UTC+2. **Today is US standard time (EST = UTC-5): New York + 7 h.** After the US change in March (EDT = UTC-4), New York + 6 h **if your clock stays at UTC+2**. Your own clock may change on a different day, so check the weeks in between.

| What | New York | Local now (EST) | Local after March (EDT, your clock unchanged) |
|---|---|---|---|
| Midnight open (level) | 00:00 | 07:00 | 06:00 |
| London (read only) | 02:00 to 05:00 | 09:00 to 12:00 | 08:00 to 11:00 |
| News release | **08:30** | **15:30** | **14:30** |
| NYSE open | **09:30** | **16:30** | **15:30** |
| Second key time (4H candle open, note 02 ex 4) | **10:00** | **17:00** | **16:00** |
| NY AM window ends (PDF, instructor) | 12:00 | 19:00 | 18:00 |
| NY AM Indices on his killzone slide | to 11:00 | 18:00 | 17:00 |
| Asia (note the range) | 20:00 to 00:00 | 03:00 to 07:00 | 02:00 to 06:00 |

- Trade window: **08:30 to 12:00** `[A5.1, open: PDF and videos do not match, 12:00 used until answered]`. The PDF text says 12:00. His slide says 11:00, but he says he extends it to 12 (note 02). Open for gold: `[B5.2]`. The slide also shows a separate NY forex window, 07:00 to 10:00.
- Key times `[A5.2, settled]`: **08:30** news, **09:30** NYSE open, **10:00**. If 08:30 forms the manipulation, wait for 09:30 or 10:00 to drive price (PDF p.2). 10:00 matters because of the 4H open-high-low-close (note 02 ex 4).

---

## 8. Short definitions

- **Sweep.** Price trades past a prior high or low, then comes back. The swept side is the "wick".
- **CISD (change in the state of delivery).** Price closes through a **series of opposite-colour candles**. Bullish: a close above a run of down-close candles. Body close, not wick `[A2.3]`. Line position is open `[A2.1]`.
- **Order block.** In the videos, the **same series of opposite-colour candles** that price closed through (notes 01, 03). The textbook version is only the last opposite candle. Open `[B10.2]`.
- **Mean threshold / consequent encroachment.** The 50% level of a candle, wick, order block or gap. An entry at the order block's mean threshold sits deeper in the discount (note 03 ex 2).
- **Fair value gap (FVG).** A hole between candle 1's high and candle 3's low, left by a big middle candle. Used in the videos but never defined there `[B10.1]`.
- **Propulsion block.** An order block built off another order block (note 01 ex 3, note 02 ex 1).
- **Protected swing.** PDF-only term. Never defined in the PDF or the videos `[A7.2]`.

---

## 9. PDF versus videos: every conflict

| Topic | PDF rule | Video variant | Open |
|---|---|---|---|
| Timeframe pairs | 4h to 15m, or 1h to 5m (p.1, p.7-8) | Read on 15m (30m if messy), enter on 5m. No 4h or 1h pairing stated | `A7.1` and `A7.4` both open (PDF pairs used until answered) |
| Minimum reward | None given | "Over 2R" (note 01). 2R in every example (note 02). 1.75R taken (note 03 ex 3) | `B4.5` |
| Hourly CISD | Required before 08:30 | Never mentioned | Settled from the PDF `A3.x` |
| Skip the day | Yes, if London did both (p.4, p.9) | Never mentioned | `B7.1`, `B7.2` (what is "expansion") |
| Protected swing | Entry from one, stop beyond it | Not used. Stop on the sweep or the order block edge | `A7.2` |
| NY window end | 12:00 in the text, 11:00 on the killzone chart | Slide 11:00, instructor extends to 12:00 | `A5.1` open. Gold window `B5.2` |
| Setup 3 London condition | Consolidated | Consolidated **or** no HTF level reached | `I4` (and the proposal in section 5) |
| Order block | Not defined | A series of candles | `B10.2` |

Everything the videos add that the PDF lacks (2R, partials, propulsion block, midnight open, premium/discount entry, 30m fallback, retracement variant) is **extra detail, not a new setup or filter** `[A4.3, settled]`.

---

## 10. Discipline (PDF p.6, p.9)

Use only these concepts. No extra indicators, no new setups. A loss is a normal loss. Do not change the system after one. Risk per trade, moving the stop and what to do after a stop-out are not in the PDF or the videos `[B4.2, B4.3, B4.4, open]`. The PDF does say "trade one setup" in the NY AM window.
