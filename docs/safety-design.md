# Safety Design

Monarch treats "the model is wrong, the feed is stale, and the operator is
tired" as the normal case. Safety mechanisms are structural, not procedural.

## Human kill authority

- Kill is reachable by any authorized operator and is **exempt from the
  mutation rate-limit bucket** — it can never be throttled away.
- The latch is persisted (checksummed, atomic replace) **before** flattening
  begins, so a crash mid-kill cannot resurrect a running desk.
- Acknowledgement is honest: `ACKNOWLEDGED` ≠ flat. Only durable latch +
  proven flatten + zero positions earns `CONFIRMED_FLAT`.
- Reset requires ADMIN + TOTP + fresh step-up. A restart never clears it.

## Circuit breaker

- −3% daily breaker; human resume is the cool-off: same-day resume re-bases
  at post-halt equity with the cap tightened 3% → 1.5% for the rest of the
  UTC day. A ≥10% global trip refuses resume until a separate ADMIN+TOTP
  reset, and reset alone does not resume.
- **Deferred protective exits** (owner decision, 2026-11-26): while halted,
  stop/trailing/take-profit exits are planned and recorded, never
  veto-cancelled or dropped. They settle only after the halt clears and a
  human restarts, with recovered-price revalidation; invalid plans are
  cancelled and protection restored. Kill-flatten overrides deferral.
- Breaker state is checkpointed and strictly validated — restart is never a
  quiet reset.

## Authorization

- Roles enforced server-side: VIEWER read-only; OPERATOR paper orders + kill,
  no latch reset; ADMIN reset/sign-off needs TOTP at login **plus** fresh
  step-up, replay-guarded by single-use counters per purpose.
- Loopback grants nothing. Unauthenticated API calls get 401 with nothing
  forwarded. Legacy host key is CLI/host-only, OPERATOR-capped, rejected on
  the UI path, env-only (argv path deleted), ≥32-char floor, fail-closed.
- Passwords are hash-only (scrypt); a plaintext password variable anywhere in
  the environment refuses startup. Accepted documented limits (one user per
  role, 1-hour JWT without revocation, unkeyed latch checksum) are recorded
  with explicit revisit triggers: second user, leaving loopback, or past paper.

## Risk authority

The engine is the sole authority for equity, marks, spread, and exposure.
Eight client-supplied financial fields are rejected on both submit and
preview. Sizing is Decimal-exact; NaN/Infinity fail closed; dust floor applies
at acceptance. Caps cannot be re-loosened by configuration above owner-set
ceilings.

## Agent oversight

- Night Desk: 32 advisory agents behind an import guard — no submit, modify,
  reset, or risk-change path exists in agent code. Market data cannot execute
  orders.
- AI Automation: Oversight Council, five voters, 4/5 quorum, hard
  RISK/COMPLIANCE vetoes, paper router only. Research agent proposes, never
  executes; SAFE_MODE on stale feed.

## Compliance

Default-deny for offshore spot forex and non-compliant instruments;
SEBI-permitted pairs and routes only. Personal accounts/venues are kept out
of the desk entirely by owner decision. Paper-only is mandatory until all
8 go-live gates pass — currently 0 of 5 graduation gates, so live is not
close, and the system says so.

## Honesty as a safety property

Statuses are exactly PASS / FAIL / BLOCKED / NOT TESTED / NOT APPLICABLE.
Unmeasured data stays N/A. PROXY and SIMULATED are labelled. Socket-open is
CONNECTED, not LIVE. Sandbox success is never host proof. The final release
verdict — **RELEASE BLOCKED** pending host evidence — is published in the
project record, not buried.
