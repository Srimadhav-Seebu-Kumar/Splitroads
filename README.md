# Split-Roads

**A decision-intelligence prototype that turns a trader's own history into an auditable journal and explicitly hypothetical alternatives.**

Split-Roads explores a practical engineering problem: historical records can show what someone did, but not necessarily the alternatives that were under consideration. The project separates observed execution data from inferred intent and simulated counterfactuals, then exposes those distinctions through a journal and dashboard. It does not place trades or recommend trades.

> **Status: early implementation / local prototype.** The source contains CSV import, normalized trade persistence, an authenticated API, journal and dashboard surfaces, an interpretable intent scorer and a seeded counterfactual simulation. Live broker connectivity, continuous event capture, market-data replay, commercial deployment and validated outcomes remain roadmap work. Nothing here establishes investment performance. No customer, revenue, throughput or adoption metrics are asserted.

## Engineering highlights

| Capability | What is in the repository | Audit / status |
|---|---|---|
| Trade import | CSV column normalization and parsing, persisted trades, deduplication against source/external ID | Implemented prototype; malformed-row reporting, cross-account validation and retry/concurrency behavior require tests |
| Journal | User-scoped trade listing, filtering, pagination, plans, tags, return-in-risk-units aggregates | Implemented routes and service logic; correctness across instruments/currencies not yet benchmarked |
| Counterfactuals ("phantoms") | Trade-origin premature-exit guard, seeded scenario simulation, stored percentile outcomes and provenance; session-origin infrastructure | Implemented simulation path; historical replay and full session capture pipeline are not established |
| Intent | Named feature weights, explainable contribution scores, review/ignore/spawn bands, correction endpoint | Heuristic baseline, **not** a trained ML model; ingestion and inference validation remain future work |
| Data and API | Fastify, Zod, TypeScript, PostgreSQL schemas/migrations, row-level policies, JWT and Argon2 password hashing | Implemented foundations; production authorization, access isolation, recovery and performance unverified |
| Experience | Next.js journal, "River" decision timeline, dashboard and phantom ledger | Prototype UI; some surfaces are scaffolded or seeded |
| Deployment | Docker Compose infrastructure for PostgreSQL/Timescale, Redis and Redpanda | Local configuration; existence of containers does not mean all integrations are live |

## Repository map

```mermaid
flowchart LR
    UI[Next.js journal and dashboard] --> API[Fastify API]
    CSV[User-provided trade CSV] --> API
    API --> T[Trade normalization and journal service]
    T --> DB[(PostgreSQL)]
    T --> P[Seeded counterfactual service]
    P --> DB
    H[Heuristic intent scorer] --> DB
    F[Future consented events and broker imports] -.-> H
```

- [apps/api](apps/api/) — HTTP entry point, services, connector and intent scoring.
- [apps/web](apps/web/) — journal and decision-review experience.
- [packages/contracts](packages/contracts/) — shared types and validation contracts.
- [packages/db](packages/db/) — schema migrations for core, trading, events, intent, phantoms and profile.
- [docker-compose.yml](docker-compose.yml) — local infrastructure dependencies.

## Run locally

Use Node 20+, pnpm 9+, and Docker Compose. The workspace pins pnpm in [package.json](package.json).

```bash
pnpm install
docker compose up -d
cp apps/api/.env.example apps/api/.env
# Review DATABASE_URL, JWT_SECRET and local service ports before continuing.
pnpm db:migrate
pnpm --filter @splitroads/api db:seed:dev
pnpm dev
```

The web app defaults to port 3000 and the API to port 3001; its health endpoint is `/api/v1/health`. The [API environment template](apps/api/.env.example) lists configuration names. Use only the **local development** database and synthetic examples. Review port/secret settings before startup. Do not use production credentials, live broker accounts or personal account exports in a public demo. The seed task is for disposable development databases only.

To check the workspace:

```bash
pnpm typecheck
pnpm lint
pnpm build
```

These commands are defined in the workspace; no execution, test pass, load result, or deployment is claimed in this documentation update.

## Read the docs

- [Implementation status and engineering evidence](docs/IMPLEMENTATION_STATUS.md) — current code, limitations and explicit non-claims.
- [Delivery roadmap](docs/DELIVERY_ROADMAP.md) — staged, measurable engineering acceptance criteria; proposed, not achieved.
- [System architecture](docs/SYSTEM_ARCHITECTURE.md) — target architecture and deeper design.
- [Product roadmap](docs/PRODUCT_ROADMAP.md) — longer-term product direction.
- [Current working direction](CURRENT_WORKING_DIRECTION.md) — earlier milestone decisions and build notes.
- [Product design](PRODUCT.md) and [design system](DESIGN.md) — UX concepts.

## Responsible use

This is a software-engineering research prototype, not financial or investment advice. Actual historical records, inferred intent and hypothetical results must remain distinguishable. Counterfactual estimates are sensitive to assumptions; they are not promises of profit or a basis for execution. Any external integration, research involving real users, publication of data or commercialization requires appropriate rights, privacy/security review and clear consent.
