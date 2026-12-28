# 05 · Architecture Decision Records (ADRs)

> [← Back to Overview](../README.md)

Architecture Decision Records capture the **context, options evaluated, trade-offs, and production consequences** of the most critical engineering choices made across this platform.

---

## ADR-01 · Modular Monolith over Microservices

- **Context**: The platform spans 7+ business domains (CRM, Dispatch, Field Sync, Financials, Commissions, Periodic Maintenance, Store Sync) operated by a lean engineering team.
- **Decision**: Implement a **Cloud-First Modular Monolith** in `.NET 10` backed by a single **PostgreSQL 18** database with strict module boundaries and global tenant/branch query filters.
- **Trade-Offs Accepted**: Scaling individual domain modules independently requires extracting a module later if extreme load emerges.
- **Why It Won**: Guarantees **ACID consistency** when closing an order simultaneously updates financial settlement, accrues technician commissions, schedules 3-month maintenance, and writes an audit log—without distributed sagas, message-broker ops overhead, or network-hop latency.

---

## ADR-02 · Additive Advisory-Locked Migrations over Standard EF Auto-Migrations

- **Context**: Running standard destructive or unlocked ORM migrations during cloud container restarts risks race conditions, table locks, or breaking older mobile/web clients mid-rollout.
- **Decision**: Build a **57-phase additive migration pipeline** protected by a PostgreSQL session-level exclusive advisory lock and idempotent `IF NOT EXISTS` DDL statements.
- **Trade-Offs Accepted**: Slightly more discipline during schema authoring (deprecated columns are retired gracefully rather than immediately dropped).
- **Why It Won**: Delivered **57 consecutive production schema evolutions** with zero data loss, zero startup race conditions, and guaranteed backward compatibility during rolling deployments.

---

## ADR-03 · Offline-First SQLite + Sync Outbox + Client UUID Idempotency

- **Context**: Field technicians frequently lose cellular coverage inside basements and newly developed neighborhoods.
- **Decision**: Store active field state in local **SQLite (`v29`)**, enqueue every mutation in a durable **Outbox** with a client-generated **UUID `EventId`**, and reconcile idempotently against a server-side `ProcessedSyncEvents` ledger.
- **Trade-Offs Accepted**: Higher upfront mobile architecture complexity compared to simple REST calls.
- **Why It Won**: Eliminates dropped completion reports, prevents double-counted payments/commissions on flaky retries, and delivers instant zero-latency UI responsiveness in the field.

---

## ADR-04 · WinForms / WebView2 Dual-Mode Desktop Shell over Electron

- **Context**: Office receptionists and supervisors on Windows 11 workstations needed a dedicated desktop application with clean branding, fast startup, and reliable A4 printing.
- **Decision**: Build a lightweight native **WinForms + WebView2** shell that loads the live production SPA over HTTPS, packaged with an Inno Setup installer.
- **Trade-Offs Accepted**: Windows-only desktop shell (macOS/Linux users access the identical SPA directly in the browser).
- **Why It Won**: Installer footprint is a fraction of Electron, RAM usage is dramatically lower on office PCs, and **frontend updates deploy instantly to all workstations** without forcing manual `.exe` reinstalls.

---

## ADR-05 · Server-Enforced Segregation of Duties for BNPL & Electronic Payment Links

- **Context**: Closing a visit before confirming an external BNPL or electronic payment link creates direct financial leakage.
- **Decision**: Enforce link-settlement verification inside the **backend order-approval state machine**, blocking closure (`409 Conflict`) unless the link is confirmed by Reception, Executive Admin, or a supervisor explicitly granted the granular `payments.confirm_link` capability.
- **Trade-Offs Accepted**: Adds one mandatory verification step before approving BNPL orders.
- **Why It Won**: Closes a critical revenue-leakage vector while still preserving operational flexibility for regional managers who legitimately handle link verification in specific branches.

---

## ADR-06 · Atomic Per-City / Regional Order Numbering with Admin Continuation

- **Context**: Multi-region operations needed to preserve legacy regional numbering continuity (e.g., independent Riyadh vs. unified Eastern Province counters) without manual tracking spreadsheets.
- **Decision**: Implement a dedicated `CityOrderNumberSequences` table keyed by city or unified region, with serialized atomic increments and an **Admin-only custom starting number** input during order creation that automatically advances the sequence for all future orders.
- **Trade-Offs Accepted**: Slight additional lookup inside the order-creation transaction.
- **Why It Won**: Bridges legacy operational habits seamlessly into a strict ERP with zero duplicate numbers under concurrent load.
