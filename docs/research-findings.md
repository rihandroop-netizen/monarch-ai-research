# Research Findings — An Honest Negative Result

The most valuable output of Monarch's research program is a well-measured
**no**. This document summarizes what was tested, how, and what was found.

## Question

Does the incumbent entry-signal family (momentum / persistence / volatility /
RSI / MACD / funding composite, analyst bar 0.78/0.70/0.88) carry pre-cost edge
on BTC/ETH/SOL history sufficient to pass a pre-registered acceptance gate?

## Method

- **Pre-registered gates.** Gate 1 criteria fixed before evaluation; graduation
  requires 5 gates, live trading 8. Criteria were never loosened after seeing
  results (one change in the program's history *tightened* a risk cap, 10% → 2%).
- **Holdout fencing.** Data past 2025-11-12 is fenced at every entry point;
  explicit opt-in is flagged. The registry honestly records
  `holdout_contact: true` for historical entries — fenced going forward, not
  claimed historically untouched.
- **Multiple-testing correction.** Bonferroni and Benjamini–Hochberg applied
  across the sweep (threshold ≈ 3.224 at 36 trials).
- **Walk-forward with purge/embargo** (20 windows; purge verified at exactly
  7 days), cost-stress arms, leakage property tests, provenance stamps.
- **Experiment registry** (schema v2): hashes, periods, costs, regimes, and
  failure reasons per entry; profitability-claim keys are rejected by schema.
  All four seeded entries are REJECTED.
- **INSUFFICIENT_SAMPLE discipline**: thin cells report insufficient sample,
  never a passing score. Unmeasured metrics are N/A, never zero-filled.

## Results

| Program | Result |
|---|---|
| Track A sweep (36 cells) | **0 passed Gate 1**; 27 cells zero out-of-sample trades |
| Algo Runner (pre-registered, 3 configs) | **0 of 3**; net expectancy ≈ −$0.02/trade, gross ≈ $0 |
| Incumbent strategies | Profit factors 0.29–0.59; 0 out-of-sample trades |
| Monte Carlo | N/A (not run to manufacture a number) |
| Graduation | **0 of 5 gates**; mode PAPER |

Known caveats, recorded rather than hidden: the data hash covers the manifest
file list, not candle contents; replay spread is unmeasured, so the cost model
is a lower bound; survivorship scope is limited to the traded universe; agent
attribution is absent and reported as absent.

## Interpretation

Across two independent programs, the search over this signal family is
exhausted: there is no measured pre-cost edge to harvest, and post-cost
expectancy is slightly negative. The open research question is whether *any*
entry signal in this family carries edge at all — a measurement question, not
a tuning exercise.

## Why publish a negative result?

Because the alternative — parameter-mining until a backtest curve looks
convincing — is how retail trading systems lie to their operators. Monarch's
contribution is the apparatus that makes the honest answer unavoidable:
fenced holdouts, pre-registered gates, corrected statistics, and a release
process that stays BLOCKED until evidence exists. That apparatus transfers
directly to evaluating any agentic system whose outputs are expensive to be
wrong about.
