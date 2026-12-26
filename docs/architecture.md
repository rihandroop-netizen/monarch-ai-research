# Monarch Architecture

Two systems, one design philosophy: **the AI advises, deterministic code decides,
the human can always stop it.**

## 1. Monarch Night Desk (paper trading research workstation)

### Operator console — Next.js 16 / React 19 / Tailwind v4
Nine destinations in one application: Desk, Trade, Liquidity, Positioning,
Portfolio (journal + execution-quality panel), Algo Lab, Agents, Library,
Risk & Audit. Accessibility work includes focus-trap dialogs, keyboard chart
control, AA contrast, resizable rails, and deep-linkable workspaces.

The browser never holds an API key. The frontend proxy forwards only the
session JWT and strips browser-supplied key/host-ops/Authorization headers.

### Engine — Python / FastAPI
- **Risk firewall**: per-trade cap 2% of equity (config cannot re-loosen above
  the ceiling), 50% total exposure cap, −3% daily circuit breaker,
  Quarter-Kelly sizing with a 30-closed-trade floor, dust and spread gates.
- **Order lifecycle**: MARKET/LIMIT/STOP, bracket entries arming reduce-only
  stop/trailing + take-profit (first trigger wins, sibling cancelled),
  partial-close shrink, settle-time reduce-only guard so the book never flips,
  durable idempotency with payload-fingerprint conflict detection.
- **Authoritative preview**: `POST /orders/preview` returns provenance,
  equity/mark source + timestamp, raw and final quantity, applied cap, fees,
  slippage, exposure-after, reward:risk, and rejection reasons. It reserves
  no capital.
- **Agents**: 32 advisory agents with contracts and a disagreement engine.
  An import guard makes it structurally impossible for agent code to submit,
  modify, reset, or change risk. No falsely precise probabilities.

### State & persistence — file-authoritative by decision
JSONL ledger + checkpoint + kill latch are the sole authority.
PostgreSQL 16 and Redis 7 are best-effort mirrors with **no read path** —
a deliberate gate decision to avoid a second source of truth without a dedupe
schema. Docker hardening: non-root API user, read-only rootfs, `cap_drop: ALL`,
loopback-only ports, log rotation, resource limits, named state volume.

### Market data
Binance public WebSocket (`kline_1m`, `aggTrade`, `bookTicker`) plus REST
depth snapshots with diff sync (20 levels). Health registry states:
LIVE / DELAYED / STALE / UNAVAILABLE / RECOVERING / ERROR / SIMULATED, with
gap/invalid/error counters and bounded buffers (overflow invalidates the book).
Futures positioning returns per-metric UNAVAILABLE where the source is
unreachable — never simulated substitution.

## 2. Monarch AI Automation (building automation)

Go 1.25 + TimescaleDB: worker pool, rule engine, immutable hypertable ledger,
and an **Oversight Council** — five voters, 4/5 quorum, hard RISK and
COMPLIANCE vetoes, paper router only. A mock-ticker simulator (250 ms ticks,
1 s evaluator — simulation cadence, explicitly not HFT) never writes simulated
fills into compliance/sensor/trading ledgers and never auto-starts. The
research agent proposes only; it cannot execute, and enters SAFE_MODE on a
stale feed. 179 tests green under `go test -race` at last count.

## Cross-cutting engineering constitution

Adopted as a standing standard during the build:

- Preserve approved behavior; no TODO/FIXME placeholders, fake APIs/prices,
  mock values in production paths, swallowed exceptions, silent fallbacks,
  client-authoritative risk, or unverified production claims.
- Inspect before editing; after editing: targeted + integration + full suite,
  frontend build, security scans, exact results reported.
- Measured performance only — never invented numbers.
- Backend-authoritative risk; market data cannot execute orders; agents
  advisory-only; human kill authority; breaker policy immutable without
  explicit owner approval; paper mandatory.
- Every stage ends with an acceptance-gate status. No stage proceeds
  automatically without explicit approval.
