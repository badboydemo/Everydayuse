# 01 — TTrades: ICT Daily Profile — New York Reversal

- **Creator:** TTrades
- **Link:** https://youtu.be/xdzyejskSKE
- **Length:** 13:03 (783 s). Published 2024-09-07. Part 2 of a daily-profile series (part 1 = London reversal, see note 02).
- **Reviewed:** audio (YouTube auto-captions, read in full) and visual (contact sheets plus full frames of the slides and chart examples). Captions are auto-generated, so small wording errors are possible.
- **Checked against:** `reference/Fractal_Model_Trading_Routine_Checklist.pdf` (the "PDF") and the open questions in `answer-sheet/index.html` (IDs A1 to A7, B1 to B10, C/I).
- **Not used:** anything outside this folder. No backtest was run, because the video gives only hand-picked examples and no results claim.

## What it is about

This is the "New York Reversal" daily profile. The idea: the daily candle's wick or reversal point is formed by **New York**, not by London. London drifts away from the eventual direction and never touches a relevant higher-timeframe (HTF) PD array or key level. New York then runs into that level, there is a **change in the state of delivery (CISD)**, and price expands the other way. It is the same thing as PDF "Setup 2: NY Reversal". The instructor works through 5 examples (4 on crude oil, 1 on ES / index) with entries, stops and targets.

## What it does / how it works

### The slides (PDF presentation shown at the start)
- **Killzones slide (EST):** Asia 20:00 to 00:00, London 02:00 to 05:00, **NY AM Indices 08:30 to 11:00**, NY AM Forex 07:00 to 10:00, London Close Forex 10:00 to 12:00, NY PM Indices 14:30 to 16:00. He says he filters it down to **London, then New York AM for indices**.
- **Candle profile:** a bearish version is open, high, low, close. A bullish version is open, low, high, close.
- **How it differs from the London reversal:** in a London reversal, London reaches the HTF PD array and forms the reversal. In a NY reversal, London never reached a relevant PD array, so price keeps going until New York reaches it and forms the reversal there.
- **Bullish NY reversal (slide):** London moves lower and never reaches an HTF key level. New York keeps retracing, reaches the HTF key level, gets the CISD, then moves higher.
- **Bearish NY reversal (slide):** the mirror image.

Frames: `assets/01-ny-reversal/killzones-slide.jpg`, `ny-reversal-candle-slide.jpg`, `bullish-ny-reversal-slide.jpg`, `bearish-ny-reversal-slide.jpg`.

### Example 1 — crude oil 15m, bullish (about 1:37 to 3:20)
- Marks **previous day low as sell-side liquidity** (the HTF level).
- London makes a low and moves higher but **never reaches a relevant HTF level**. New York then goes down and reaches the previous day low.
- Looks for the CISD by marking the **series of down-closing candles**. First attempt fails to close over it, which tells him price will go lower (new low or at least into the wick). A new low is made, and a **new series of down-close candles** lines up with the **New York open**. Price then closes over it.
- **Entry** after the close over. **Stop** could go at the low, but he places it at the **bottom of the order block**, because aiming at all the failure swings above makes the reward-to-risk pointless if the stop is wider. **Target:** the failure swings above ("a bunch of low-resistance liquidity to run through").
- Frame: `example1-oil-15m-trade.jpg` (green target box, grey stop box, "sellside liquidity" line).

### Example 2 — a fake London reversal (3:20 to 5:10)
- London forms a low, which looks like a London reversal. But looking left, no HTF level was reached, only more equal lows. So this is a **"fake change in the state of delivery"** meant to run the lows again, ideally around the New York opening times.
- After the lows are purged, he looks left and sees failure swing after failure swing above. M15 CISD would be one spot, but he drops to a lower timeframe. At first another run lower happens, so "no setup yet". Then a low is swept, price cannot close below it at the NY open, and the **NY open candle becomes the order block** if price closes over it.
- Entry after the close over, **stop on the low**. **Target:** London and Asia highs. He takes partials there and at midnight. He says that with a trade this high-R, **it doesn't matter where partials go as long as it is over 2R**.

### Example 3 — bearish, top-down (5:12 to 7:30)
- Daily: price respects the lower half of a wick and its **consequent encroachment**, then closes back inside the previous candle's high and forms a **bearish reversal candle**. So he expects a bearish next day.
- London (02:00 to 05:00) does not form a high; it just trades higher. So no London reversal. In New York price moves up, then displaces down through a **series of up-closing candles** (marked on the 30m because the 15m is messy). That is the CISD or intraday order block. Failure swings from Asia and London rest below.
- **Stop** above the high or above the order block. **Target:** the low, about **2.65R**. **Midnight** offers support, and **08:30** makes the opposing run that forms a new order block. A second order block built off the first is a **propulsion block**. Quite a few overlapping confluences: 08:30 + midnight + order block.
- On the daily, London forms the wick and the level reached "in this previous range" frames the NY reversal.

### Example 4 — external liquidity then continuation (7:30 to 10:45)
- Daily has a range. He sweeps one side. He uses the most current swing low as the range low and the range high on the other side.
- Next day, 15m: London sweeps a low, "likely to continue higher", the NY open makes the opposing run, and price takes the previous day high. Then an aggressive move back into the range = CISD. He frames the reversal day: entry, **stop above the order block**, **target 2R** into session lows and low-resistance liquidity.
- Then zooms out to the daily: previous day lows lined up, a bearish reversal candle that closes inside the previous day's high. He expects open-high-low-close. London swept London's high, not forming a significant high, so a **NY reversal**. He watches **08:30, 09:30, 10:00**. At 08:30: manipulation up, then displacement down, with a lower-timeframe entry (TradingView does not let him go lower on the replay). Previous day low and the other lows get taken. **08:30 gives the entry (manipulation), 09:30 gives the continuation**.

### Example 5 — ES hourly, SMT and imbalance (10:45 to end)
- Hourly ES: a reversal, **SMT** at the highs, low-resistance liquidity, an order block. A sweep of the lows into the gap, displacement, and a close over. Measuring from the high to the low creates a gap, which is an **HTF imbalance**.
- 15m: London takes out the previous high; an up-close candle, and a close below it is a CISD for London to trade off in New York. London continues lower into the HTF objective. 08:30 is manipulation up, then New York manipulates down (that is the wick), then price moves back up. So this is a **London reversal that can also be framed as a NY reversal**. New York makes the opposing run lower into the objective, closes over, and the order block entry targets **equal highs**.

## Rules extracted (checklist)

1. Mark the HTF key level (previous day high or low, equal highs or lows, range high or low, HTF imbalance). It must be a level **London did not reach**.
2. Read London 02:00 to 05:00. If London forms an extreme but never touches the HTF level, it is not a real London reversal; it is a fake CISD that can still run the lows or highs.
3. Wait for New York (08:30, 09:30, 10:00 are the key times) to reach the HTF level.
4. Look for the CISD: price closes through the **series of opposite-colour candles** (down-closes for a bullish setup). If the first attempt fails, expect a new extreme first and then re-mark the series.
5. Enter on the order block (or the order block that formed with the NY open / 08:30 / midnight). Overlaps of 08:30 open, midnight open and the order block are "confluence".
6. **Stop:** on the swept low or high, or at the far edge of the order block. **Target:** the failure swings and liquidity on the other side. Anything under 2R is not taken ("over 2R" is what he looks for).
7. Use a lower timeframe (5m from 15m, or 30m when the 15m is messy) to refine.

## Fit with the PDF

**Matches the PDF**
- Setup 2 "NY Reversal": London did not reach a key level, so New York runs into it and reverses on a CISD. Same.
- Sessions: London 02:00 to 05:00 for the read. NY AM for the trade. The key times 08:30, 09:30 and 10:00. 08:30 manipulation, then 09:30 or 10:00 drives price. Same.
- Entry at an order block. Stop beyond the sweep. Both match the PDF's Setup 3 wording, and here they are used for Setup 2 as well.

**Not in the PDF (added by this video)**
- **Targets and stops for Setup 2** (the PDF gives none): failure swings or liquidity on the other side, partials, at least about 2R, stop at the low or at the bottom of the order block. This answers question **B4.1**.
- The idea of a **fake CISD** or fake London reversal when no HTF level was touched.
- **Propulsion block** (an order block built off an order block), **mean threshold / consequent encroachment**, **midnight open** as support, and the **NY open candle** as the order block.
- Daily bias is read from a **bearish or bullish reversal candle that closes back inside the previous candle's range** (see example 3). He does not say "candle 2" or "C2" anywhere.

**In the PDF but not said in this video**
- The **hourly CISD that confirms the daily bias** (PDF step 2). Not mentioned.
- **4h to 15m and 1h to 5m pairs.** He uses 15m to read the day and 5m (or 30m) to enter. No 4h pairing is stated.
- **"Skip the day"** when London formed both the reversal and the expansion. Not mentioned (searched the whole transcript).
- "Protected swing" as a term. Not used. A stop on the low or the order block is what he says.

## Answers this video gives to the answer-sheet questions

| ID | Question | What this video shows |
|---|---|---|
| A1.1 | How far must C2 close back? | He only says "close back inside the previous candle's high / range" (example 3). He does not say past the middle. |
| A1.2 | Bias set at C2 or wait for C3? | The reversal candle is read and the **next day** is traded. No "C3" wording. |
| A2.1 | Where is the CISD line? | He marks the **series of opposite candles** and waits for a close over it. In the frames the line sits at the **top of the series** (the open of the first candle of the run), which fits line A, but he never says so out loud. **Low confidence.** |
| A2.3 | Body or wick? | He says "close over" and "closure over". Body close is implied, wick not discussed. |
| A3 | Hourly CISD confirms the daily bias | **Not in this video.** |
| A4.2 | "Skip the day" in a video? | **Not in this video.** |
| A4.3 | Extras the videos add | Yes: 2R minimum, partials, fake CISD, propulsion block, midnight open, mean threshold. |
| A5.1 | NY window end | Slide says NY AM Indices to 11:00. The Part 1 video (note 02) says he personally extends to 12:00. |
| A5.2 / A5.3 | Key times / London window | 08:30, 09:30, 10:00 and London 02:00 to 05:00. Both match. |
| A6.1 | OB or FVG | Order block in every example here. |
| A6.2 | Extras optional? | SMT shows up once (example 5) as extra confluence. Not required. |
| A7.1 | Pairs 4h to 15m / 1h to 5m | **Different.** 15m read, 5m or 30m entry. No 4h or 1h pairing stated. |
| A7.3 | Where the stop goes | On the swept low or high, or at the far edge of the order block. Not at the CISD level. |
| B1.2 | Day start | He uses the **midnight open** (00:00 New York) as a level. He does not say how the daily candle is cut. |
| B4.1 | Target for Setup 2 | Failure swings and liquidity on the other side, partials, over 2R. |
| B4.2 | Move the stop? | Not stated. Partials are taken instead. |
| B4.3 / B4.4 | Risk per trade / after stop-out | Not stated. Example 3 takes a **second trade after the first hit its target**. |
| B5 | Instrument | Crude oil (CL), ES / index. Not gold. |
| B6 | What counts as key level | Previous day high or low (called sell-side liquidity), equal lows or highs, range high or low, HTF imbalance / gap, consequent encroachment of a wick. |
| B7 | "Expansion" | Not defined in this video. |
| B9 | Summer / winter clock | Not discussed. The slide only says Eastern Standard Time. |
| B10 | Word definitions | Order block here means the **series of opposite-colour candles** being closed through (not only the last candle). Fair value gap and SMT are used but not defined. |

## Things to question
- Every example is hand-picked and was marked on a past chart with hindsight. The video shows no list of losing days or a count of how often the pattern fails.
- "Over 2R" targets are chosen after the fact in each example. The stop sometimes goes "on the low" and sometimes "at the bottom of the order block", which changes the reward-to-risk a lot.
- Fake CISDs are explained after they happen ("it looked like a London reversal but we never engaged an HTF PD array"). Telling a fake CISD from a real one in real time is not shown.
- The "HTF key level" is defined loosely. In example 4 he says "we can consider any of these for the range low".
- Instruments are oil and index futures. Nothing here is on gold.
