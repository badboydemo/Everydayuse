# 03 — TTrades: ICT Daily Profile — New York Manipulation

- **Creator:** TTrades
- **Link:** https://youtu.be/IeXtmeKqjnQ
- **Length:** 9:07 (547 s). Published 2024-09-21. Part 3 of the daily-profile series.
- **Reviewed:** audio (transcribed locally, because YouTube captions were rate-limited; transcript read in full) and visual (contact sheets plus full frames of the slides and the last chart example). Local transcription is clean but may mishear a word or two (for example "fair value up" for "fair value gap").
- **Checked against:** `reference/Fractal_Model_Trading_Routine_Checklist.pdf` (the "PDF") and the open questions in `answer-sheet/index.html`.
- **Not used:** anything outside this folder. No backtest, because the video claims no results.

## What it is about

This is the "New York Manipulation" daily profile, the same as PDF **Setup 3: NY Manipulation**. London either **consolidates** or **fails to reach a higher-timeframe (HTF) PD array**. New York then **manipulates London's range** (sweeps one side, usually at 08:30 or 09:30), changes the state of delivery (CISD), and goes the other way. He calls it "a great depiction of a power of three, or accumulation, manipulation, distribution". Four examples (NQ index in the first and last, crude oil in the second; the third was not checked for instrument), each with entry, stop and target.

## What it does / how it works

### Slides at the start
- **Killzones slide (EST):** same as the other two videos. He focuses on **London and then the NY AM session**.
- **Candle profile:** open-high-low-close or open-low-high-close ("this drawing doesn't give a great depiction", so he goes to the lower timeframes).
- **Bullish NY manipulation:** London consolidates or fails to reach an HTF PD array. New York **manipulates the range**, then CISD, then continues higher. **Bearish:** the same, flipped.
- Frames: `assets/03-ny-manipulation/ny-manipulation-candle-slide.jpg`, `bullish-ny-manipulation-slide.jpg`, `bearish-ny-manipulation-slide.jpg`.

### Example 1 — NQ, bullish (about 1:30 to 3:25)
- Daily: three days of expansion, a swing below, a reversal, and a reach into a **fair value gap** that supports. Price **closes over the previous day high**, so he anticipates a reach for that previous day high.
- 15m: London "doesn't do a whole lot", just consolidates. He expects manipulation at **8:30 or 9:30**. At 8:30 there is a move up ("manipulation higher leads me to look lower"), then a move lower.
- 5m: the low is taken. A CISD would need a close over the high; it does not happen, price makes a **new low**. Then, at the **New York open**, price closes over a **down-close candle**. Entry from that, **stop on the low**, **target previous day high**. He gets tagged in and hits the target.
- Summary: London did not reach an important level, it consolidated into New York, New York manipulated that range, changed the state of delivery, and delivered to the target.

### Example 2 — oil, bullish, premium / discount entry (3:25 to 5:50)
- London makes a **high**, not a low. So his eyes go to the current trading range (range low and range high).
- New York reaches below the previous low. A series of down-close candles = CISD, and it also sits at the **midnight opening price**. First attempt fails, then a **close over**.
- New detail: he asks whether it makes more sense to enter at the opening price or **at a discount of the range**. He marks the **mean threshold of the order block**, which lines up with about a **discount of the range**, and enters there. **Stop on the low.** The failure swings on the other side of the range are the target. He extends the premium / discount range and price moves up.

### Example 3 — bearish range sweep, target the other side of the range (5:50 to 8:00)
- The whole day trades inside a high and a low. London **fails to take out either side** and makes a failure swing.
- At **8:30** price sweeps one side of the range and also sweeps a high. On the 15m the series of up-close candles is unclear (price made a higher high, then came back down and made a new high), so he drops to the **5m**, marks the new series of up-close candles as the CISD.
- Entry, **stop over (or at) the high**, **target the other side of the range at 1.75R**. He is tagged in and price reaches the other side. On the 15m, using the series of candles there also works: close below, retest, continue lower.

### Example 4 — NQ 5m, standard deviations and 4H power of three (8:00 to end)
- Daily order flow: he marks the **consequent encroachment of the week**, price closes over it, and each day closes over the previous day high. So the previous day high is the target.
- 15m: London takes out one side of the range, moves lower, comes back into the range, and makes a failure swing with equal highs next to the previous day high. Near New York, price **sweeps external liquidity opposite to the order flow**.
- 5m: the CISD is a **close over a series of down-close candles**, paired with a **fair value gap**. He can enter on the **order block**, or just on the **fair value gap**. **Both entries tag and both hit the take profit at the previous day high.**
- London did nothing. New York manipulates into the AM session, which forms the **4-hour power of three** (accumulation, manipulation, distribution) that takes out the previous day high.
- **Confluence if wanted: standard-deviation projections.** The **2 to 2.5** lines up with the previous day high, and the **4 to 4.5** lines up with the max expansion.
- Frame: `example4-nq-5m-trade-and-std-dev.jpg` (green long box, grey stop box, horizontal lines labelled 0:00, 8:30, NYO). The chart shows his open-time lines labelled **0:00 (midnight), 8:30 and NYO**.

## Rules extracted (checklist)

1. Mark the day's **range** (London's range, or the day's high and low), and the **HTF target** (usually previous day high or low).
2. London must be **consolidation, or must not reach an HTF level**. No significant high or low in London.
3. Expect the **manipulation at 08:30 or 09:30** (also 10:00 elsewhere in the series): a sweep of the range low (high) or of an external high or low.
4. Wait for the **CISD**: price closes through the **series of opposite-colour candles**. If it fails, price makes a new extreme and the series is re-marked. Drop to 5m if the 15m is unclear.
5. **Entry** at the order block (or at its **mean threshold in the discount** of the range) or at the **fair value gap** left by the CISD move.
6. **Stop** on the swept low or high.
7. **Target** previous day high or low, or the **other side of the range**, or a liquidity pool. The example R multiples are 1.75R (example 3), the previous day high (examples 1 and 4).
8. Optional: SMT, standard-deviation projections (2 to 2.5 near previous day high or low, 4 to 4.5 for max expansion), and the 4H power of three.

## Fit with the PDF

**Matches the PDF (almost word for word)**
- Setup 3: London consolidates with no clear high or low. NY sweeps the range low (high), usually at 08:30 or 09:30, CISD through the series of opposing candles, enter at the order block or fair value gap, stop beyond the sweep, target previous day high (low) or a liquidity pool.
- Optional confluence: standard deviations (2.0 to 2.5 near PDH / PDL, 4.0 to 4.5 for maximum expansion) and the 4H power of three. Both appear in example 4 of this video, as "if I wanted to add a few confluences". So they are **optional extras**, which answers **A6.2**.
- "A 09:30 manipulation points to the 10:00 4H PO3": the video links the 4H power of three to the AM manipulation.

**Not in the PDF (added by this video)**
- **Premium / discount entry**: enter at the mean threshold of the order block that lines up with a discount of the range.
- **Midnight open** as a level that can overlap with the series of candles.
- **Entry on the fair value gap alone** is valid when it comes with the CISD (example 4).
- **5m drop** when the 15m series of candles is unclear.
- Daily context: **consequent encroachment of the week**, closes over previous day high each day, fair value gap that supports on the daily.
- The chart shows his own **open lines (0:00, 8:30, NYO)**.

**In the PDF but not said in this video**
- Hourly CISD confirming the daily bias. Not mentioned.
- 4h to 15m and 1h to 5m pairs. He uses 15m to read, 5m to enter.
- "Skip the day". Not mentioned.
- "Protected swing". Not used.
- "Candle 2" wording. Not used.

## Answers this video gives to the answer-sheet questions

| ID | Question | What this video shows |
|---|---|---|
| A1.1 / A1.2 | Daily candle 2 depth, bias at C2 | Example 1: "close over previous day high" after a fair value gap supports; the next day is traded. No C1 / C2 / C3 words. |
| A2.1 | Where the CISD line is | "Close over a series of down-close candles". The frames show the line at the top of the series (open of the first candle), which fits line A. He does not say it. **Low confidence.** |
| A2.3 | Body or wick | "Close over". Body close implied. |
| A3 | Hourly CISD confirms daily | **Not in this video.** |
| A4.1 | Same London condition? | **Yes.** London consolidates or fails to reach an HTF level. Same as PDF Setup 3. |
| A4.2 | "Skip the day" in a video | **Not in this video.** |
| A5.1 | NY window end | Not stated here. Part 1 (note 02) says he extends to 12:00. |
| A5.2 / A5.3 | Key times / London window | 08:30 or 09:30 for the manipulation. London from the killzone slide. Match. |
| A6.1 | OB or FVG | **Either.** Example 4 says enter on the order block or just on the fair value gap, and both hit. Example 2 uses the order block at a discount. |
| A6.2 | Extras optional? | **Optional** ("if I wanted to add a few confluences"). |
| A7.3 | Stop | On the swept low or high (examples 1, 2, 3). |
| B1.2 | Day start | Midnight opening price is used as a level. The cut of the daily candle is not stated. |
| B4.1 | Target | Previous day high, the other side of the range, liquidity. Matches PDF Setup 3. |
| B4.2 / B4.3 / B4.4 | Move stop / risk % / after stop-out | Not stated. |
| B5 | Instrument | NQ and crude oil (example 3 not checked). Not gold. |
| B6 | Key level | Previous day high or low, fair value gap on the daily, consequent encroachment of the week, range high / low, equal highs. |
| B10 | Definitions | **Order block = the series of opposite-colour candles** closed through, with a **mean threshold** (50 % of it). **Fair value gap** is used but not defined. **Standard deviations**: 2 to 2.5 and 4 to 4.5 as in the PDF. |
| C (indicator) | Things the chart shows | The open lines **0:00 / 8:30 / NYO**, a range box, entry zone, long / short position box with R, and the previous day high as the target line. These match the I9 display list (entry zone, stop and target, reward vs risk). |

## Things to question
- All four examples were picked after the fact. There is no count of failed manipulation days or of days where London looked like consolidation but was something else.
- "Consolidation" and "fails to reach an HTF level" are not measured. It is by eye.
- Entry choice varies (order block, order block mean threshold at discount, or fair value gap). That changes the stop size and R from example to example.
- The 1.75R target in example 3 is under the "over 2R" level he cites in the NY reversal video (note 01). The two videos do not agree on a minimum R.
- Instruments are NQ and oil (plus one unchecked). Nothing on gold.
