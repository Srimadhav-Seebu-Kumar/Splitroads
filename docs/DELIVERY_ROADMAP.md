# Delivery roadmap — from prototype to evidence-backed product

All entries below are **proposed work and acceptance targets**, not shipped features or measured results. They refine the product direction in [PRODUCT_ROADMAP.md](PRODUCT_ROADMAP.md) using the gaps in [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md). Advance by evidence gates, not deadlines. Estimates are intentionally omitted until scope and capacity are established.

| Priority / stage | Deliverable | Exit and evidence gate |
|---|---|---|
| P0 — Reproducible local baseline | Document prerequisites/env, establish deterministic seed/import fixtures, pin dependency resolution, add API/DB integration and web smoke tests, automate clean build/test | A contributor runs documented startup on a disposable database; health, sign-in, CSV import, journal and alternative display pass from a clean checkout; publish logs and exact commit |
| P0 — Correctness and isolation | Validate ownership of account/trade/session on writes; strict row validation and normalized stable keys; transactional or retry-safe import; complete rejection report; validate R units/fees/rounding and filtered counts | Synthetic fixture with known totals round-trips; duplicate and concurrent import produce no duplicate transactions; invalid rows are reported; pagination remains stable; cross-account negative tests pass |
| P1 — Counterfactual provenance | Model assumptions/version, seed and date-window visible; deterministic replay harness; compare historical-data replay and stochastic fallback; review fill/fee/timestamp logic, missing data and risk-zero guard | Identical input/seed/version reproduces quantiles; quantiles monotonic; tests cover long/short, zero-risk and missing data; source license and data availability documented; display clearly distinguishes hypothetical from observed |
| P1 — Consent and capture | Explicit opt-in scopes and withdrawal, one independently authorized read-only integration and/or event capture, validated contracts, bounded queues, replay/idempotency and dead-letter recovery | Synthetic or sandbox event replay preserves logical count/order rules after reconnect and retry; revoked consent stops collection; no secrets in logs; inspect import history and trace IDs |
| P1 — Human correction loop | Sessionization, transparent scoring version and reason display; corrections auditable; handle insufficient evidence and invalidations visibly | Labeled synthetic/consented evaluation set with documented selection; report precision/recall, abstention, coverage and error cases by segment; do not claim performance until measured |
| P2 — Reliability and pilot readiness | Structured logs/metrics, migration/backup restore, rate/bounds controls, load and resilience tests, accessibility, privacy/export/delete acceptance | Versioned test report: dataset sizes (start with 100 and 10,000 synthetic rows), latency distribution and error counts, repeatability; documented restore and failure recovery; authorization/privacy and consent review |
| P3 — Optional product expansion | Human-reviewed summaries, analytics and a narrow pilot only after P0–P2 gates | Rights and data-policy approval; opt-in cohort and measurement plan with explicit limitations; no claims of financial improvement without appropriate independent validation |

## Definition of done

A milestone is delivered only when relevant code, tests, documented commands and observed results align. Publish unsuccessful as well as successful tests. Record limitations and avoid ambiguous status labels. No future feature graduates to "implemented" on mock screenshots or a README alone.

## Non-goals and governance

- This is reflective analytics, not advice or a trading-bot execution roadmap.
- Do not collect sensitive trade credentials or behavioral telemetry without explicit user consent; use scope-limited read-only integration and synthetic fixtures first.
- Establish independent ownership of code and lawful access to any market or broker data before publication or real-user testing.
- Current prototype source establishes no production scale or customer impact. Measure technical outcomes before calculating an ROI; never substitute backtested returns for observed results.
