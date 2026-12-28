# Implementation status and engineering evidence

**Scope:** documentation review of the `initial-build` development branch, 28 December 2026. Entries are based on source inspection, not a production audit. "Implemented" means there is an identifiable implementation in the reviewed source; no runtime pass is implied. "Partial" means a real component exists but its end-to-end behavior or hardening is incomplete. "Planned" is not a claim of delivered functionality.

## Problem and design boundaries

Import a person's own historical execution records and support reflective analysis without conflating events observed in the past, inferred intention, and outcomes calculated by a simulation. A counterfactual is a distribution generated under explicit assumptions—not a market prediction, an executed trade, or evidence of behavioral improvement. No automated execution is part of this reviewed implementation.

## Current system

| Area | State | Source evidence | Limit or next verification |
|---|---|---|---|
| API composition | Implemented | [Server](../apps/api/src/server.ts), [route registry](../apps/api/src/routes/index.ts) | Health, auth, trades, phantoms, dashboard routes under `/api/v1`; integration smoke test still needed |
| Authentication and schema | Implemented foundation | [Auth service](../apps/api/src/services/auth.service.ts), [trading migration](../packages/db/src/migrations/002_trading.sql) | Argon2id, JWT, database policies and permission checks exist; verify every access path under restricted roles before deployment |
| CSV imports | Implemented prototype | [CSV connector](../apps/api/src/services/connectors/csv.connector.ts), [trade route](../apps/api/src/routes/trades.routes.ts), [trade service](../apps/api/src/services/trade.service.ts) | Normalizes aliases, timestamps, direction and decimal-like fields; improve deterministic source IDs, invalid-row reporting, account binding, transactional imports and numeric validation |
| Journal / analytics | Implemented prototype | [Trade service](../apps/api/src/services/trade.service.ts) | Filtered listings, plans, R-multiples and aggregates; verify pagination counts, unit/currency conventions, and precision |
| Premature-exit alternatives | Implemented simulation baseline | [Phantom service](../apps/api/src/services/phantom.service.ts), [phantom migration](../packages/db/src/migrations/005_phantoms.sql) | Current modeled paths use a seeded stochastic approximation; does not establish full historical candle replay. Quantiles and seed are stored, but calibration and edge-case validation are not yet demonstrated |
| Intent and correction | Partial | [Intent scorer](../apps/api/src/workers/intent-scorer.ts), [phantom routes](../apps/api/src/routes/phantoms.routes.ts) | Weighted heuristics with named contributions, score bands and user corrections. Full consented capture → sessionization → scoring → resolution workflow needs end-to-end evidence |
| Database and event architecture | Partial | [DB migrations](../packages/db/src/migrations/), [local compose](../docker-compose.yml), [contracts](../packages/contracts/) | Schema/event and local Redis/Redpanda foundations exist; durable ingestion, replay, consumers, observability and fault tolerance need verification |
| Web surfaces | Partial | [Web app](../apps/web/src/app/), [components](../apps/web/src/components/) | Journal/timeline/ledger/dashboard are present; seed-driven and scaffolded states must not be reported as customer evidence |
| Direct broker imports / extension | Planned | [Historical roadmap](PRODUCT_ROADMAP.md) | No verified live third-party connection or capture pipeline in the reviewed source |
| Deployment, benchmarks, customers | Unverified | No independently observed deployment or runtime results in this review | Do not claim deployed use, real-user adoption, commercial returns, performance or production scale |

## Current request flow

1. A local user authenticates through the API and supplies a CSV for a known account. The connector normalizes supported columns and produces typed trade objects.
2. The trade service persists rows in PostgreSQL, skips matching source IDs and computes realized fields and plan-linked R values where inputs exist. The database schema has a uniqueness guard; concurrent-import and transaction semantics remain acceptance work.
3. A closed trade linked to a plan may meet the premature-exit guard. The prototype calculates an explicitly model-based, **hypothetical** outcome range using a stored random seed; it saves the origin and version/provenance metadata.
4. Read APIs expose the journal, aggregates and alternative records. The web application distinguishes display states; user corrections can invalidate a linked inferred alternative.
5. An intent-scoring module consumes session features and returns transparent score contributions; it is not an ML training or validated inference pipeline. The complete event collection and replay lifecycle is a later milestone.

### Repeatability and evidence

A useful future result should identify commit SHA, environment, synthetic fixture version, exact command, observed result, expected result, failure modes and limitations. For imports, report accepted/rejected/duplicate records separately. For simulations, preserve assumptions and seeds and compare results only against defined fixtures; never interpret a simulated return as realized P&L. For performance, publish actual measured latency and dataset cardinality, not architecture estimates.

The [workspace scripts](../package.json) expose typecheck/lint/build; [API scripts](../apps/api/package.json) expose migration and development seed. These were inspected but not run in this docs review. A substantive executable suite and evidence for current end-to-end or production behavior were not established.

## Not claimed

- No live broker connection, verified capture-extension rollout, or real users from the seed script.
- No predictive accuracy, investment returns, profitability, observed behavioral improvement, or customer/revenue numbers.
- No full event-sourced production system, immutable audit guarantee, or privacy/security certification merely because a schema or target architecture exists.
- No validated learned intent model; the current scorer is rule-weighted.
- No claim that private employer code, accounts, or data are used or available. Confirm independent ownership and rights before demonstrations, publication, or disclosure; use independently authored synthetic examples.
