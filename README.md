# Monarch — AI Research & Safety-Critical Systems Engineering

**Author:** Rihan Shaikh (rehan) — AI/ML engineer, Pune, India
**Status:** Active research project, paper/simulated scope only. No live trading. No profitability claims.

Monarch is a pair of independently built systems exploring one question from two
directions: *how do you build AI-assisted decision systems that are safe to operate
when the model is wrong?*

1. **Monarch Night Desk** — a paper-only algorithmic trading research workstation:
   a Python risk/execution engine with a Next.js operator console, built to
   institutional safety standards (backend-authoritative risk, durable kill latch,
   circuit breakers, role-based auth with TOTP step-up, full audit ledger).
2. **Monarch AI Automation** — a Go + TimescaleDB building-automation platform with
   an "Oversight Council" of five voter agents (4/5 quorum, hard RISK/COMPLIANCE
   vetoes) gating every action through a paper router.

This repository is a **showcase**: architecture, research findings, and safety
design. The production codebases are private; nothing here contains credentials,
keys, or deployable trading logic.

## Why this project exists

Most retail "AI trading" projects optimize for a backtest screenshot. Monarch was
built the other way around: safety and measurement first, strategy last. The
result is a system that can *prove* its own negative results — and does.

## Headline research result (honest negative)

The strategy research program concluded that the incumbent signal family has
**no measured edge**:

- Track A parameter sweep: **0 of 36 cells** passed the pre-registered Gate 1
  (27 cells produced zero out-of-sample trades).
- Pre-registered Algo Runner evaluation: **0 of 3** configurations passed;
  net expectancy ≈ **−$0.02/trade**, gross ≈ $0.
- Incumbent profit factors 0.29–0.59; zero out-of-sample trades.
- Graduation status: **0 of 5 gates**; mode remains PAPER. Live trading is
  locked behind 8 go-live gates, none waived.

Reporting this plainly — instead of tuning until a backtest looked good — is the
point of the project. See [docs/research-findings.md](docs/research-findings.md).

## Engineering highlights

- **Backend-authoritative risk.** The client cannot supply equity, mark price,
  spread, exposure, or leverage; any such field is rejected (HTTP 400,
  "server-derived"). Order preview is computed server-side with Decimal sizing
  and full provenance (source + timestamp for every input).
- **Kill switch that cannot be locked out.** Durable, checksummed latch persisted
  *before* flattening; acknowledgement distinguishes `ACKNOWLEDGED` from
  `CONFIRMED_FLAT` — a bare ack never claims the book is flat.
- **Circuit breaker with deferred protective exits.** During a breaker halt,
  stop/trailing/take-profit exits are planned and recorded but settle only after
  the halt clears and a human restarts, with recovered-price revalidation.
  A restart is never a quiet reset.
- **Auth that fails closed.** JWT httpOnly sessions, VIEWER/OPERATOR/ADMIN roles
  enforced server-side, TOTP + fresh step-up for ADMIN operations, replay-guarded
  TOTP counters, hash-only passwords (scrypt), loopback grants nothing.
- **Research integrity.** Holdout data fenced at every entry point past a fixed
  cutoff, experiment registry with profitability-claim keys rejected,
  Bonferroni/Benjamini–Hochberg multiple-testing correction, purge/embargo
  walk-forward, leakage property tests, INSUFFICIENT_SAMPLE discipline.
- **Honest telemetry.** Unmeasured values are `N/A`, never zero-filled.
  Candle-derived order-book imbalance / cumulative volume delta are labelled
  PROXY; simulated funding is labelled SIMULATED; socket-open is CONNECTED,
  not LIVE. Stale is never presented as live.

## Test evidence

- Backend (Python): **1,483 passed / 21 skipped / 0 failed** (full suite,
  reproduced at final acceptance).
- Frontend (Next.js/React): **238/238 tests passing**, production build clean.
- Scenario gates: kill-latch, breaker-deferral, idempotency, and
  duplicate-fill-after-restart exercised end-to-end in sandbox.
- Release verdict, stated plainly: **RELEASE BLOCKED** until host-environment
  evidence (Windows/Docker/PostgreSQL/Redis runtime) is collected. Sandbox
  success is never presented as host proof.

## Architecture at a glance

```
Operator console (Next.js 16, React 19, Tailwind)
  9 destinations: Desk · Trade · Liquidity · Positioning · Portfolio
                  Algo Lab · Agents · Library · Risk & Audit
        │  JWT session cookie only; proxy strips client credentials
        ▼
Python engine (FastAPI)
  risk firewall · breaker/kill state machines · order lifecycle
  authoritative preview · Decimal sizing · advisory-only agents (32)
        │
        ├── File-authoritative state: JSONL ledger + checkpoint + kill latch
        ├── PostgreSQL / Redis: best-effort mirrors, never read-authoritative
        └── Market data: Binance public WS + REST depth (20 levels, diff sync)
```

Details: [docs/architecture.md](docs/architecture.md) ·
[docs/safety-design.md](docs/safety-design.md)

## What I'm interested in

AI safety engineering for agentic systems: oversight councils with hard vetoes,
advisory-only agents that cannot execute, evaluation harnesses that report
negative results honestly, and human kill authority that survives restarts,
crashes, and operator error. Monarch is my working laboratory for those ideas.

## Scope & disclaimer

Research and education only. Paper/simulated trading exclusively; no live
broker routing exists in the deployed configuration, and no returns are claimed
or implied. Nothing here is financial advice.
