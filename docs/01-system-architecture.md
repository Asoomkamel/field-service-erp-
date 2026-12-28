# 01 · System Architecture & Modular Monolith Design

> [← Back to Overview](../README.md)

---

## 1. Architectural Philosophy: Cloud-First Modular Monolith

Enterprise field-service ERPs require **strict transactional integrity** across orders, financial settlements, technician commissions, inventory/catalog pricing, and recurring maintenance schedules. Splitting those tightly coupled invariants across distributed microservices prematurely introduces eventual-consistency bugs, distributed-transaction complexity, and unnecessary DevOps overhead.

Instead, the platform is architected as a **Cloud-First Modular Monolith** built on **.NET 10** and **PostgreSQL 18**, cleanly partitioned into bounded domain modules:

- **Identity, Multi-Branch & RBAC Module**: Authentication, JWT rotation, branch isolation, and granular per-supervisor permission overrides.
- **CRM & Order Intake Module**: Lead management, customer intelligence, district coverage, catalog snapshots, and atomic order numbering.
- **Dispatch & Fleet Operations Module**: Multi-city scheduling, technician skill/zone matching, load balancing, returned tasks, and governed manual close.
- **Field Execution & Sync Module**: Idempotent event ingestion (`ProcessedSyncEvents`), delta-sync payloads, GPS telemetry, and field photo/receipt validation.
- **Financial & Commissions Module**: Split payments, BNPL/electronic payment link verification, Segregation of Duties (SoD) enforcement, and automated technician commission settlement.
- **Periodic Maintenance & Complaints Module**: Device-family maintenance schedules, 45-day pre-call audit guard, corrective visits, and warranty tracking.
- **External Integration & Reporting Module**: 15-minute live e-commerce catalog sync worker, unified A4 PDF/XLSX reporting, and real-time SignalR hubs.

---

## 2. Multi-Branch & Multi-City Isolation Model

Data isolation is enforced at **two complementary layers** so that no single missed `WHERE` clause can leak data across operational boundaries:

1. **Branch-Level Global Query Filters**: Every branch-scoped entity carries a mandatory `BranchId` foreign key with an explicit B-tree index. ORM-level global query filters automatically scope all read and write queries to the authenticated user's branch context, bypassed only during initial authentication or cross-branch Executive Admin views.
2. **Regional / Multi-City Supervisor Scoping**: Operations supervisors often manage a regional cluster of cities (e.g., an entire Eastern Province cluster of 7 cities) rather than a single city. The authorization layer resolves a supervisor's exact permitted city set and enforces it uniformly across:
   - Order intake and order listings
   - Dispatch queues and technician pools (with an optional adjacent-city fallback strictly within the supervisor's own permitted region)
   - Team schedules, activity logs, follow-ups, and city dropdown filters

---

## 3. Zero-Downtime 57-Phase Additive Migration Pipeline

Traditional auto-migrations can corrupt live production databases if two application instances boot concurrently or if a destructive migration drops columns still referenced by an active client version.

To eliminate schema-evolution risk, the platform uses a **deterministic 57-phase additive migration pipeline**:

```mermaid
sequenceDiagram
    participant App1 as API Instance A (Boot)
    participant App2 as API Instance B (Boot)
    participant PG as PostgreSQL 18

    App1->>PG: Acquire Exclusive Session Advisory Lock
    App2->>PG: Request Exclusive Session Advisory Lock (Blocks Safely)
    PG-->>App1: Lock Granted
    App1->>PG: Run Phase 01..57 Idempotent DDL (IF NOT EXISTS)
    App1->>PG: Create Explicit B-Tree Indexes on Foreign Keys
    App1->>PG: Release Advisory Lock
    PG-->>App2: Lock Granted
    App2->>PG: Verify Schema Ready (No-Op)
    App2->>PG: Release Advisory Lock
```

### Key Guarantees
- **Additive-Only Discipline**: Production migrations never drop columns or tables; schema changes are backward-compatible to allow rolling deployments without breaking active mobile or web sessions.
- **Exclusive Advisory Locking**: A PostgreSQL session-level exclusive advisory lock serializes startup schema checks across concurrent containers or restarts.
- **Explicit Indexing**: Every foreign key and high-cardinality filter column (branch, city, order status, scheduled date) is paired with an explicit B-tree index to prevent sequential-scan degradation at scale.

---

## 4. Real-Time Synchronization & Client Delivery

### SignalR Live Operations Hub
All office web and desktop clients maintain an authenticated WebSocket connection via **SignalR**. Whenever a technician accepts a task, arrives on site, submits a completion report, or a receptionist logs an urgent order, targeted hub events push incremental updates to relevant branch/city subscribers—eliminating manual refresh polling and keeping dispatch boards live.

### Dual-Mode Windows Desktop Shell (`WinForms + WebView2`)
Rather than shipping a heavyweight Electron runtime (~180 MB per workstation), office staff run a lightweight native **WinForms / WebView2** desktop shell distributed via an automated Inno Setup installer:
- **Zero-Touch UI Updates**: The desktop shell loads the live production SPA directly from the cloud gateway, meaning frontend features and security patches reach every workstation immediately without reinstalling `.exe` binaries.
- **Stale-Chunk Auto-Recovery**: The React SPA includes a hardened `ErrorBoundary` that detects Vite dynamic-import chunk mismatches right after a deployment and triggers a safe, single-shot cache-busted reload.
- **Native Desktop Ergonomics**: Provides native window chrome, persistent local preferences, and reliable A4 print/PDF preview handoff.
