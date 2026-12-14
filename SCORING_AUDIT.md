# Dynamic Support / Resistance scoring update — CVD excluded

## Scope

This update removes Delta/CVD from the unified S/R strength score because a dependable, directly accessible CVD feed is not available for this scoring decision. The S/R score uses only existing project inputs: structural zones, option-chain OI/premium calculations, current quote depth and verified price reactions. It adds no Futures OI feed/engine, no new indicators and no provider requests. CVD-related functionality elsewhere in the application is not removed; it simply has **zero weight in this unified S/R score**.

## Configured 100-point model

| Input | Weight | Rationale |
|---|---:|---|
| Options total OI concentration | 5% | Existing position concentration; not directional by itself |
| 2-minute OI + premium posture | 16% | Rapid positioning signal for scalping |
| 5-minute OI + premium posture | 19% | Highest individual weight; confirms short-term positioning persistence |
| 15-minute OI + premium posture | 8% | Broader context and noise filtering |
| Session cumulative OI, with fast writer confirmation | 5% | Counts session build only when 2m/5m premium posture confirms writing |
| Strike migration | 5% | Contextual movement of premium-confirmed writing concentration |
| Live market depth | 14% | Fresh two-sided bid/ask quantities; only used for a level within max(1 ATR, 0.1% of spot) |
| Structural / profile context | 10% | Existing swings, previous-session levels, VWAP and approximate profile confluence |
| Verified price reactions | 18% | Actual historical bounce/rejection at the zone |
| **Total** | **100%** | |

Options-related inputs total 58%. CVD/Delta contributes 0%; its former 10% has been redistributed to 2m OI+premium (+1), 5m OI+premium (+1), 15m OI+premium (+1), market depth (+2), structural/profile context (+2), and verified price reactions (+3).

Premium is already embedded in each OI+premium posture classification and is not awarded a second independent bonus.

## Calculation and display

Each available factor is normalized to 0–100. Its configured weight is applied against the fixed 100-point allocation. Missing components are not redistributed to the remaining factors:

`final score = sum((component_score / 100) × configured_weight)`

`coverage = sum(available configured weights)`

Unavailable components contribute no points and their configured weight remains uncovered; it is not redistributed. The final score therefore remains on the fixed 100-point scale and is not inflated by normalizing over the available subset. The UI exposes each factor's component score, configured weight, applied weight, points contributed to the final score, raw evidence, and total data coverage. CVD/flow is not a scoring component. The displayed contribution points add up to the final score, subject to rounding. Option evidence is mapped from up to three nearest same-side strikes within a bounded local strike radius, using distance-weighted aggregation rather than requiring an exact strike-price match.

## Strength and behaviour are separate

Strength label:
- STRONG: price-confirmed, coverage >=80, score >=80
- MODERATE: price-confirmed, coverage >=80, score >=60
- WEAK: price-confirmed, coverage >=80, score >=40
- VERY_WEAK: price-confirmed, coverage >=80, score <40
- LOW_COVERAGE: price-confirmed but coverage <80
- UNCONFIRMED: no qualifying price confirmation

The state badge separately reports STRENGTHENING, WEAKENING, breakout risk or breakdown risk. Thus a strong level can simultaneously be strengthening or weakening. An OI-only candidate is never labelled STRONG before price confirmation.

## Data limitations

- Top-of-book depth is displayed liquidity, not executed buying/selling; it can change quickly and may be unavailable for index instruments.
- OI/premium positioning labels are candidates, not proof of trader identity or intent.
- CVD is excluded from this score; any CVD shown elsewhere remains an estimated proxy unless a trade-level aggressor-side feed is available.
- The current unified pipeline does not consume Futures OI or option Greeks as separate scoring inputs. No new Futures implementation was added, per request.
- Scores are confluence measures, not calibrated probabilities. The weights and thresholds require historical out-of-sample validation before being treated as production-grade.

## UI level selection correction

The prominent S/R scoring cards now render `chart.unifiedSR` levels—the exact merged levels also drawn by the chart. The standalone option-chain strike cards are no longer presented as a second independent S/R map. Option-chain migration and rapid OI alerts remain diagnostics; option-chain OI/premium evidence contributes only when the unified engine maps it to an existing merged chart level. If the same exact level is selected as both immediate and primary on one side, the UI renders it once with both role labels rather than duplicating the card.

## Score refresh cadence

The S/R Map now calls the lightweight `/api/sr/levels` endpoint every 10 seconds. That endpoint re-runs `getUnifiedSR()` against the existing cached structural analysis, latest quote/depth snapshot, and latest cached OI/premium windows, then updates only the score payload in the UI. It does not refetch candles and does not make an additional Upstox request. The full chart/candle payload continues on its existing 20-second refresh. Option-chain diagnostics are refreshed every 10 seconds from cached chain observations.

A 10-second score recomputation is not a guarantee that every source has new data every 10 seconds: quote and option-chain ingestion remain governed by the existing rate-limited scheduler. Each component's freshness/availability gates still apply; stale or unavailable inputs must not be presented as fresh evidence. The displayed `updatedAt` is the score computation time, not proof that every input was newly received at that instant.


## Data acquisition and coverage interpretation

- Unified S/R consumes the existing shared Upstox quote cache, timestamped option-chain history, premium deltas, OI windows, structural zones, and profile/reaction evidence. It does not make duplicate provider calls from the scoring endpoint.
- The option-chain S/R builder retains every listed strike in the analytical ladder (it no longer drops strikes below an arbitrary 18% OI concentration cutoff). Option evidence is now mapped to up to three nearest same-side option strikes inside a bounded local radius around each existing structural level. Their component values are distance-weighted; exact equality between a chart price and an option strike is not required.
- A missing 2m/5m/15m window is a history-collection issue until enough genuine timestamped snapshots exist; the engine must not fabricate a delta by scaling another window.
- Market depth is only applicable to a level close to spot and only with fresh, two-sided live depth. It is intentionally unavailable for distant levels; it must not be copied from spot to a far-away support/resistance.
- Structural/profile context and verified price reactions require an existing structural zone. An OI-only candidate cannot be given fabricated price-reaction evidence.
- Quote snapshots are batched on the 10-second quote scheduler. Option-chain snapshots prioritize indices and the focused underlying, while the remaining option-enabled F&O equities rotate (currently two equities per chain cycle). Therefore it is not accurate to claim every F&O option chain is refreshed every 10 seconds; inspect the per-underlying chain timestamp/status for the selected instrument.
- Coverage is evidence availability for that specific level, not overall Upstox connectivity and not accuracy probability. The score is calculated against fixed configured weights; unavailable factors are not redistributed.
- A minimum 80% coverage is required for confirmed absolute strength labels. Below 80%, the raw fixed-weight score remains visible but is labelled LOW_COVERAGE (or UNCONFIRMED if price has not confirmed the level).

## OI + premium evidence calibration

The 2m, 5m and 15m OI+premium components use directional evidence tiers. Only confirmed WRITE posture earns positive defence points. BUY, UNWIND and valid neutral observations count as observed data but earn zero positive defence points:

| OI + premium posture | Fraction of component maximum | Interpretation |
|---|---:|---|
| WRITE (OI rising, premium falling) | 100% | Positive writer-defence evidence for the relevant side |
| BUY (OI rising, premium rising) | 0% | Opposing positioning; no positive writer-defence points |
| UNWIND (OI falling with non-zero premium change) | 0% | Position is reducing; no positive writer-defence points |
| Valid neutral / no clear directional signal | 0% | Valid observation counts toward coverage, but has no directional defence evidence |
| Missing OI window or premium observation | Missing (no contribution; reduces coverage) | Data is unavailable, not a neutral market signal |

These are transparent heuristic evidence tiers, not empirically calibrated probabilities. Premium and persistence diagnostics are not scored a second time. The session OI component continues to earn points only when positive session OI is corroborated by a fast 2m/5m WRITE posture. Validate these tiers against historical outcomes before treating them as optimal.


## Follow-up scoring and scheduler corrections

- Focus changes now trigger an immediate option-chain scheduling pass instead of waiting for the next 10-second scan tick. If a chain pass is already in flight, the engine records one follow-up pass and re-reads the latest focus after the active pass completes. This prevents a newly selected chart instrument from being omitted by a target list built before the focus change.
- Non-LIVE option-chain snapshots remain excluded from positive scoring. The unified score breakdown now records whether option data was LIVE, STALE or UNAVAILABLE (and its age when known), instead of presenting all withheld option evidence as an unexplained empty list.
- Option-chain strike scores now use the fixed configured raw maximum of 75 points when scaling to 0–100. Missing windows no longer shrink the denominator and inflate a partial snapshot into an apparently strong score.
- Option-chain `dataCoverage` now reports the mean percentage of configured component weight actually observed across strikes, rather than the percentage of strikes whose coarse confidence label was non-INSUFFICIENT.
- Strict TypeScript check passed for `optionChainSR.ts`, `unifiedSR.ts`, `oiIntelligence.ts`, and `types.ts`. Full Vitest and Next.js production build could not be run in this environment because project dependencies were not installed and the package does not include a lockfile.
