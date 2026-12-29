# Arbiter’s Ledger: Confluence Signals

### A Multi-Factor, Regime-Aware Framework for Trade Discovery and Risk Structuring

![alt text](<Screenshot 2026-12-29 at 1.39.58 AM.png>)

_The market rarely announces its regime outright it leaves behind a residue of corroborating evidence for those patient enough to tally it.A methodology companion for the Arbiter's Ledger: Confluence Signals indicator — confluence design, risk architecture._

Arbiter’s Ledger: Confluence Signals is an overlay indicator built on the premise that no single oscillator, no lone moving-average crossover and no isolated candlestick ever carries enough evidentiary weight to justify a position on its own. Markets are noisy, reflexive, and regime-dependent a reading that is gospel in a trending tape is frequently a trap in a ranging one. Rather than chase the next clever single-input signal this engine assembles a weighted ensemble of up to thirteen independent analytical families — trend, momentum, rate of change, volume, market structure, volatility compression, VWAP positioning, candlestick morphology, mean reversion, opening-range behaviour, and three optional “strategy module” families covering pullbacks, intraday idiosyncrasies, and price-action nuance.

Its core mechanics is an arbiter that weighs bull and bear evidence against a dual gate before it will speak and a ledger that records exactly which evidence carried the ruling — and which did not.

The output is not a single trend line telling you to buy or sell. It is a decision-support cockpit a graduated state machine (No Trade → Watch → Setup → Active) a transparent evidence ledger that ranks exactly which signals are voting and which are dissenting a risk-and-target blueprint expressed in R-multiples a forward-looking projection cone that is explicitly labelled as extrapolation rather than prophecy, and a virtual trade tracker that keeps an honest in-sample scorecard of how similar historical setups have actually resolved.

## Mechanism of Indicator

- A regime-aware confluence engine spanning up to thirteen weighted analytical layers, each independently toggleable and independently weighted.

- Four stop-loss or near-future target methodologies and an R-multiple target ladder (T1 / T2 / T3), with a cost-adjusted risk estimate and a tick-size sanity check.

- A virtual trade tracker producing Wilson-bounded historical hit-rates benchmarked against the mathematically “fair” breakeven win-rate for the reward-to-risk ratio in play.

- A regression-based projection cone with volatility-scaled uncertainty bands rendered as translucent “ghost” candles.

- Four distinct dashboard presentations (Product UI, Dashboard, Card, Minimal) across five colour themes each built to foreground what the evidence says over what looks exciting.

- It's an indicator and not a strategy so for every “trade” discussed is a hypothetical virtual construct.

- The Indicator also have it's performs reading of known Boundaries for the specific chart, historical hit-rate over different periods or regimes also having own it's risk-management and position-sizing plan, independent of anything this tool displays.

### The Case for Confluence

Confluence trading formalises an old instinct that independent, lowly-correlated pieces of evidence pointing the same direction are collectively more informative than any one of them alone into something closer to an ensemble method, the same logic that underlies much of modern applied statistics individually noisy estimators combined with sensible weighting tend to produce a lower-variance more stable read than any single estimator in isolation. Arbiter’s Ledger operationalises that idea across thirteen genuinely distinct analytical families (trend-following, mean-reverting, volume-based, structural, pattern-based, and time-of-day) deliberately drawn from different schools of technical thought so that their errors are unlikely to be correlated.

In this indicator a 14-period ADX reading above 20 behaves as a literal on/off switch: the momentum layer (RSI and MACD) is only reachable meaning it is only counted toward the scoring denominator at all while the market is classified as trending the mean-reversion layer (Z-score, RSI(2), Bollinger and VWAP reversion) is only reachable while the market is classified as ranging. This is not cosmetic. It reflects a basic and well-worn truth of market microstructure momentum continuation signals are frequently false in a ranging tape and mean-reversion signals are frequently false often catastrophically so in a trending one.

When the indicator reports **“73% win rate”** after four trades is not displaying confidence — it is displaying a lack of statistical literacy. Arbiter’s Ledger refuses to publish a percentage until a minimum historical sample (thirty virtual trades by default) has accumulated and even then wraps its hit-rates in a Wilson score interval rather than a naive point.

### Modules and the Adaptive Denominator

Structurally the indicator is organised as a ten-member Backbone the always-available core layers — optionally extended by three Strategy Module families for a maximum ensemble width of thirteen. Each of the thirteen casts exactly one vote per bar :

- bullish (+1)
- bearish (−1)
- abstaining (0)

  Each also carries an importance dial running from 0 to 5 setting a dial to zero does not merely mute that layer’s opinion it surgically removes it from the vote tally entirely both the numerator and the denominator which is a materially different and more honest behaviour than simply ignoring a vote while still counting its absence.

The arithmetic that follows each bar is deceptively :

- Sum the weight of every layer currently voting bullish;call it the bull score. Do the same for bearish.

- Divide each by the total reachable weight — the sum of every layer whose dial is non-zero and whose regime gate is currently open and express the result as a percentage.

- Separately count the raw number of layers voting in each direction (unweighted) because magnitude and breadth are not the same thing and both matter.

That second step in the flow most distinctive piece of design : the denominator is not static. A momentum layer with its dial set to a healthy 2 contributes nothing to the denominator the moment the ADX gate closes (range-bound conditions) conversely,the mean-reversion layer’s weight only re-enters the denominator once that same gate reopens on the other side.

A qualifying signal must clear two independent bars simultaneously : a minimum score threshold (the magnitude gate 60% of reachable weight by default) and a minimum count of agreeing layers (the breadth gate five by default). A single thunderously-weighted layer cannot on its own manufacture a signal nor can five feebly-weighted layers that collectively amount to a rounding error.

Leaving a zero-weight layer’s weight sitting inside the denominator would silently shrink the maximum achievable score on every bar where that layer isn’t voting your way — effectively penalising you for disabling a layer you never wanted counted in the first place. Removing it from both the numerator and the denominator keeps the percentage honest: it always reflects agreement among only the layers you actually chose to run.

## 5. The Ten Backbone Layers

| Layer                  | What it is sensing                                                                                                 | Regime gating                           | Default weight |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------- | :------------: |
| Trend                  | 20/50/200 EMA stack in proper order; 200-EMA slope and an optional previous-completed higher-timeframe EMA filter  | Always reachable                        |       2        |
| Momentum               | RSI zone (≥ 55 bull / ≤ 45 bear) agreeing with MACD-vs-signal-line direction                                       | Reachable only when ADX ≥ 20 (trending) |       2        |
| Rate of Change         | Simple n-bar rate of change beyond a ± 0.5% threshold                                                              | Always reachable                        |       1        |
| Volume                 | A volume spike (≥ 2× its moving average) confirmed by relative volume ≥ 1.3×, directionalised against the fast EMA | Always reachable                        |       1        |
| Structure              | A confirmed break of the last swing high/low or a Fair Value Gap of meaningful size (≥ 0.3× ATR)                   | Always reachable                        |       1        |
| Volatility Squeeze     | A Bollinger-inside-Keltner “squeeze” releasing, directionalised against the Bollinger basis                        | Always reachable                        |       1        |
| VWAP Deviation         | Price closing beyond session VWAP by more than a standard-deviation threshold                                      | Always reachable                        |       1        |
| Candlestick            | A single unified vote drawn from the full Bollinger-band excursion and VWAP excursion combined                     | Always reachable                        |       1        |
| Mean Reversion         | Z-score extremity / RSI(2) extremity                                                                               | Reachable only when ADX < 20            |       1        |
| Opening-Range Breakout | A confirmed close beyond the completed opening range                                                               | Always reachable (toggle-controlled)    |       1        |

---

## 6. The Ten Layer Computations

**_Layer 1_** : Determining the Trend

- The classic 20/50/200 exponential moving-average stack remains one of the most durable heuristics in technical practice precisely because it encodes three different lookback horizons into a single ordinal relationship.

- The 200-EMA’s own slope is checked as well, so a stack that is merely stacked but flattening does not earn an uncontested trend vote. The optional higher-timeframe filter (15/30/60/240-minute options 60 minutes by default) adds a second independent vantage point using only the previous fully closed higher-timeframe bar — the textbook non-repainting pattern.

**_Layer 2_** : Understanding the Momentum

- RSI and MACD are each individually famous for producing false signals in congestion gating their combined vote behind an ADX ≥ 20 trend-strength filter is the only way of understanding momentum oscillators when there is actually a trend for them to measure the momentum of.

**_Layer 3_** : Rate of Change

- A blunt but useful velocity check — does price simply be moving fast enough, in absolute percentage terms, to matter — independent of whether RSI or MACD happen to agree.

**_Layer 4_** : Taking Volume under consideration

- Relative volume (current volume against its own 20-period average) is one of the few genuinely exogenous confirmations available to a price-based system it determines whether real participation underwrites the move or whether price is drifting on a thin order book.

**_Layer 5_** : Structure

- Break-of-structure and Fair Value Gap detection borrow directly from the “smart money” / liquidity-based school of market reading a confirmed swing break implies that one side of the order flow has decisively overwhelmed the other while a Fair Value Gap a pocket of untraded price left behind by an unusually forceful impulse is read as a magnet for future mean-reverting interest even within an otherwise directional move.

**_Layer 6_** : Volatility Squeeze

- The Bollinger-inside-Keltner squeeze is the volatility-compression analogue of a held breath it's release not its presence is what casts a vote directionalised by which side of the Bollinger basis price lands on upon release.

**_Layer 7_** : Applying VWAP Deviation

- The volume-weighted average price functions in institutional practice as a fair-value anchor for the session meaningful standard-deviation-scaled excursions away from it are read as a statement of conviction by one side of the market.

**_Layer 8_** : Instituting Mean Reversion

- A ranging-regime-only composite of Z-score extremity, RSI(2) extremity, Bollinger-band excursion, and VWAP excursion — four classically contrarian techniques bundled into a single layer active only when the Trend/Momentum machinery has conceded there is no trend to follow.

**_Layer 9_** : Opening-Range Breakout

- A confirmed close beyond the high or low established in the opening window (session-anchored when a session filter is active calendar-day-anchored otherwise) — one of the oldest intraday structural ideas in the business rephrased here as a single confluence vote rather than a standalone system.

**_Layer 10_** : Candlestick Analysis

- It's arguably the oldest sentiment sensor in trading predating the oscillator age by centuries and here it unusually thorough treatment. Beyond the familiar engulfing pattern, pin bar, and morning/evening star, an optional Expanded Pattern Library adds textbook OHLC-defined recognition of.

### The Complete Candlestick Recognition Architecture used here :

1. Marubozu (white and black) — _a candle with almost no wick signalling one-sided conviction for the entire bar._

2. Harami (bullish and bearish) — _a small body contained within the prior bar’s range read as a pause or early reversal of momentum._

3. Tweezer Top / Tweezer Bottom — _matching highs or lows across two candles a classic double-rejection signature._

4. Three White Soldiers / Three Black Crows — _three consecutive, same-direction, large-bodied candles a strong continuation or reversal cluster._

5. Three Inside Up / Down and Three Outside Up / Down — harami- _and engulfing-style three-bar confirmation sequences._

6. Piercing Line / Dark Cloud Cover — _a strong reversal candle closing meaningfully into the prior bar’s body._

7. Hammer, Hanging Man, Inverted Hammer, and Shooting Star — long-wick reversal or continuation signatures _disambiguated from one another by the prevailing EMA trend at the time they appear._

8. Rising / Falling Three Methods — _a brief contained consolidation bracketed by two strong impulse candles in the same direction a continuation signature._

## 7. Strategy Modules - Pullback, Intraday, and Price-Action Families

### Pullback Family -

**_Reads continuation opportunity within an already-established trend_**:

- Dip in Trend : An EMA-ordered trend with RSI pulling back into oversold/overbought territory (mirrored for shorts) followed by a turn candle.

- Fibonacci Zone : A retracement of the last confirmed swing leg landing between the 38.2% and 61.8% levels again with a turn candle.

- S/R Flip Retest : A retest of a recently broken structural level within a bounded recency window that holds and reverses in the trend’s favour.

### Intraday Family

**_Reads the day’s own idiosyncrasies_**

- Gap Go/Fade : A session-open gap of meaningful size (≥0.5× ATR) read either as a continuation (“Go”) or a fade.

- VWAP Trend : Price on one side of VWAP while VWAP’s own slope agrees — momentum of the institutional reference point itself not merely price’s position relative to it.

### Price-Action Family

**_Reads the “smart money”-adjacent vocabulary of liquidity and structure shifts_**

- Liquidity Sweep : A wick beyond the last confirmed swing extreme that closes back inside it the classic stop-hunt signature where a brief overshoot traps late breakout participants before reversing.

- CHoCH (Change of Character) : A first break of structure against the prevailing EMA trend, the earliest structural hint that a trend may be exhausting Because sweeps and character shifts are by nature single-bar events each is held active for a short configurable window (three bars by default) after it fires on the reasoning that a genuine liquidity event remains informative for a brief stretch even after the triggering bar has closed rather than vanishing from relevance the instant the next candle opens.

## 8. Descriptive Overlays

### The Breakout Highlighter and the V/U Shape Classifier

_Two further visual layers exist entirely outside the confluence — they carry zero weight feed no vote and exist purely to add situational context to the chart._

- The Breakout Highlighter marks the first bar of a Donchian-channel breakout an opening-range breakout or both in combination with an optional relative-volume confirmation gate. It is a cartographer’s marginal note not a ballot — a visual flag of “something structurally notable just happened here” independent of the main flow.

- The V/U Shape Classifier is a deliberately backward-looking morphological study. Once a swing pivot is confirmed — which by definition requires price action on both sides of the pivot and therefore cannot occur in real time — the classifier examines how tightly price hugged that extreme on approach and labels the base as a sharp “V” reversal or a more gradual “U” rounded base (and symmetrically a top as a “SPIKE” or a “ROUND” rounded top). This is historical pattern description, not prediction: the label appears several bars after the pivot it describes precisely because confirming a pivot’s shape requires the bars that came after it.

## 9. The States

### No Trade, Watch, Setup, Active

_Rather than a binary “signal or silence” this communicates through a graduated four-state vocabulary functioning as a small finite-state automaton layered over the raw confluence arithmetic_ :

- **NO TRADE** — _The evidence is either too thin or too narrowly distributed to warrant attention._

- **WATCH** — _It has crossed an early-warning threshold (by default, 75% of the score required for a full setup, with layer breadth within one of the required minimum) — conviction is building but not yet qualified._

- **SETUP** — _Both the magnitude and breadth gates have cleared a virtual entry has been queued for the next bar’s open._

- **ACTIVE** - _A virtual position is live and being followed bar-by-bar toward its stop or targets._

## 10. Risk Engineering — Stops, Targets and the R-Multiple Lexicon

Every plan is expressed in R-multiples — units of the initial risk assumed rather than absolute price values. This convention is widely adopted in professional risk-management literature because it enables consistent evaluation of outcomes across instruments, volatility regimes, and account sizes.

_Four stop methodologies are available each embodying a different philosophy of where risk should be defined:_

| Method              | Philosophy                                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Dynamic ATR         | A volatility-paced stop : Distance = ATR × Configurable multiple recalculated for every bar.                            |
| Static ATR          | A fixed ATR multiple applied without further adjustment - simpler less reactive.                                        |
| Swing Levels        | A structure-paced stop : The last confirmed swing low (longs) or swing high (shorts) defines invalidation directly.     |
| Volatility Adaptive | An ATR-based stop further tightened when relative volume confirms conviction and loosened outside a volatility squeeze. |

---

**_Targets (T1, T2, T3) are expressed purely as multiples of that same stop distance — 1R, 2R, and 3.5R under the default “Balanced” configuration meaning the entire target ladder automatically rescales with whatever the active stop methodology produces on a given bar rather than being pinned to fixed price distances that volatility can quickly render meaningless._**

Three further risk checks deserve particular attention because they are frequently the difference between a statistically sound idea and an economically unviable one :

1. Cost-adjusted R.

   A user-supplied estimate of round-trip transaction cost (as a percentage of price) is divided by the stop distance to produce “cost expressed in R.” When this exceeds a configurable threshold (0.25R by default) the panel flags it explicitly. On a tight volatility-paced stop — the kind common on fast intraday charts — even a modest cost assumption can consume a disproportionate share of the entire risk unit.

2. Tick-size sanity check.

   The stop distance is also expressed in ticks with a warning when it falls below a configurable floor (ten ticks by default) a reminder that a statistically elegant stop distance can still be operationally fragile if it sits only a few ticks from the entry.

3. A position-size illustration

   Units equal to account size times risk percentage divided by stop distance times point value is computed purely from user-supplied inputs and is labelled deliberately and repeatedly throughout the interface as an illustration not a sizing recommendation.

## 11. The Virtual Trade Tracker : Empirical Memory Not a Backtest

This is the whole intent of the indictor the single most statistically disciplined component of the entire toolkit and it merits unhurried treatment.

### Mechanics

_When a signal qualifies the tracker assumes a hypothetical fill at the next bar’s open never the signal bar’s own close which would smuggle in look-ahead optimism and then follows the position bar-by-bar against its stop and targets. If a single bar’s range would touch both the stop and a target simultaneously the stop is counted first a deliberately conservative tie-break that refuses to assume a favourable intrabar path the data cannot actually confirm. A virtual trade closes on a stop-out a T3 hit a timeout (sixty bars without resolution by default) or an end-of-session/day flatten._

**_Two confidence measures two different epistemics._**

The dashboard reports two numbers for every target and they are not the same kind of number:

- **_Confidence A_**

  Is a forward-looking relative heuristic : The current confluence strength decayed exponentially with distance (measured in ATRs — volatility’s own natural ruler) from the entry and further scaled by a regime-alignment factor that discounts counter-trend scenarios (0.75×) more than range-bound ones (0.90×) relative to a fully trend-aligned scenario (1.00×). It behaves rather like a half-life curve for conviction the farther a target sits the more the engine discounts its own enthusiasm for reaching it. It is explicitly not a probability it is a same-chart same-moment comparison tool for ranking scenarios against each other.

- **_Confidence B_**

  Is backward-looking and empirical: a nearest-neighbour-style retrieval of similar past virtual trades on this same chart - same direction same regime classification at entry and an entry strength within a configurable band (±15 points by default) of the current one and the raw frequency with which those analogous trades reached each target before stopping out.

---

The breakeven benchmark perhaps the most quietly sophisticated detail in the entire framework :

- **_Every target’s historical hit-rate tooltip is compared against the mathematically fair no-edge win-rate for that specific reward-to-risk ratio — the classic breakeven formula win-rate required = 1 ÷ (1 + reward-to-risk)._**

- **_A target offering 2R for instance needs to be hit only one time in three for a perfectly edgeless coin-flip to break even if the historical in-sample hit-rate sits meaningfully above that line the sample has shown a positive edge at that specific reward-to-risk setting._**

- **_Sitting at or below the line means the opposite — regardless of how large or small the raw percentage looks in isolation. This single comparison operationalises the entire expectancy framework (expected value equals win-rate times average win, minus loss-rate times average loss) that underlies all serious risk-of-ruin thinking and it is baked directly into the tooltip rather than left for the reader to calculate by hand._**

## 13. The Trade-Plan Visualization

1. Entry,stop, and the T1–T3 ladder are rendered directly on the chart as a green (reward) and red (risk) zone extending forward from the current bar accompanied by solid-background auto-contrasting labels carrying price, R-multiple, and percentage distance from entry.

2. The visualization behaves statefully: while a virtual trade is genuinely open, every level is drawn as **LIVE** absent that the same zone can still be shown as a **PREVIEW** derived from the prevailing bias clearly tilde-prefixed as hypothetical and by default fades toward near-invisibility while the state machine sits below **SETUP** sharpening into full opacity only once conviction has actually qualified.

The visual grammar in other words is built to mirror conviction rather than to present every passing lean with the same visual authority as a qualified setup.

## 14. Dashboard Architecture and Visual Language

Four distinct panel presentations are available each built for a different reading context :

- Product UI (default) — A calm SaaS-product-inspired two-block layout:
  - KPI-style tiles for State, Bias, and Strength a labelled **PLAN Section** _(regime, entry zone, stop, risk)_ a labelled **TARGETS** section with a genuine multi-column table _(price, distance, R-multiple, estimated bars, Confidence A, Confidence B)_ and tinted status pills rather than shouting solid-colour blocks.

- Dashboard — An earlier three-table layout _(Summary, Evidence Ledger, Scoreboard)_ in the same visual language, offering Compact, Standard, and Detailed density modes.

- Card — A tighter two-column table built around a monospace-aligned four-column level readout _(Level, Price, R, vs-entry)_ with Compact and Standard density options.

- Minimal — Three short lines no grid at all for the reader who wants the state and nothing more at a glance.

_Two companion panels round out the Product UI and Dashboard experiences:_

1. The Evidence Ledger ranks the top aligned signals by their actual point contribution to the score not merely by whether they are voting but by how much each one is currently worth — and then deliberately surfaces the top three signals currently voting against the prevailing bias. This is a built-in dissenting opinion placed in front of the reader automatically rather than left to be discovered only after the fact functioning as a steelman of the other side baked directly into the interface.

2. The Scoreboard condenses the ensemble into category (Trend, Momentum, Volume, Structure, Patterns, Strategy, Higher-Timeframe, plus a separate, non-directional Volatility-state tile) an optional multi-timeframe confirmation strip (5-minute, 15-minute, and daily bias each drawn from the previous completed bar of its own timeframe) a Flip Level — the nearest of the last swing,the slow EMA or VWAP sitting on the opposite side of price representing the nearest structural fault line whose breach would overturn the current bias — and a Trigger line naming precisely.

## 15. Calibration — Presets, Weights, and Operating Tempo

Three bundled presets — **Conservative, Balanced, Aggressive** — tune the gating thresholds, cooldown, daily signal cap, stop multiple, and final target together on the logic that these dials are not independent of one another and should not be tuned in isolation by a reader unfamiliar with their interactions.

A Custom mode exposes every underlying input individually for readers who do want that control.

| Parameter               | Conservative   | Balanced (default) | Aggressive     |
| ----------------------- | -------------- | ------------------ | -------------- |
| Minimum agreeing layers | 6              | 5                  | 4              |
| Minimum score           | 70%            | 60%                | 50%            |
| Cooldown after exit     | 10 bars        | 5 bars             | 3 bars         |
| Max signals / day       | 3              | 5                  | 8              |
| ATR stop multiple       | 2.5×           | 2.0×               | 1.5×           |
| T1 / T2 / T3            | 1R / 2R / 3.0R | 1R / 2R / 3.5R     | 1R / 2R / 3.0R |

_Beyond the presets every individual layer’s weight is a dial running 0–5 and setting any dial to zero fully excludes that layer from both vote and denominator a cleaner behaviour than a simple mute since it never leaves a `ghost` layer quietly working against the score from the sidelines._

## 19. Glossary of Working Terms

| Term                          | Definition                                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ADX                           | Average Directional Index measures trend strength not direction and is used here as the regime gate separating trending from ranging conditions.                                      |
| ATR                           | Average True Range the volatility “ruler” used throughout the engine to scale stops targets and projection bands.                                                                     |
| BOS                           | Break of Structure a confirmed close beyond the last swing high or low.                                                                                                               |
| CHoCH                         | Change of Character the first break of structure against the prevailing trend an early hint of possible exhaustion.                                                                   |
| Confluence                    | The condition of multiple independent analytical signals agreeing simultaneously.                                                                                                     |
| Expectancy                    | The statistically expected value of a trading approach : win-rate × average win minus loss-rate × average loss.                                                                       |
| FVG                           | Fair Value Gap an untraded price pocket left by an unusually forceful impulse move.                                                                                                   |
| No-edge / Break-Even          | The win-rate a strategy would need at a given reward-to-risk ratio to break exactly even with no statistical edge: 1 ÷ (1 + reward-to-risk). win-rate                                 |
| ORB                           | Opening-Range Breakout a close beyond the high or low of a defined opening window.                                                                                                    |
| Quorum (module single family) | The minimum net internal agreement a strategy-module family must reach before casting a combined vote.                                                                                |
| R-multiple                    | A unit of initial risk a 2R target is twice the distance of the initial stop.                                                                                                         |
| Regime                        | The prevailing character of the market — trending or ranging — as classified here by the ADX threshold.                                                                               |
| Repainting                    | A visual element recalculating and changing its historical appearance as new bars arrive.                                                                                             |
| RVOL                          | Relative Volume current volume measured against its own recent moving average.                                                                                                        |
| Virtual trade                 | A hypothetical simulated position used solely to build historical frequency statistics never a live order.                                                                            |
| VWAP                          | Volume-Weighted Average Price an intraday fair-value reference anchored to the session or a chosen point.                                                                             |
| Wilson score interval         | A small-sample-robust confidence interval for a proportion preferred here over the naive normal approximation precisely because it behaves sensibly at small n and extreme hit-rates. |
| Z-score                       | The number of standard deviations price sits from its own recent mean used here as ranging-regime mean-reversion trigger.                                                             |

---
