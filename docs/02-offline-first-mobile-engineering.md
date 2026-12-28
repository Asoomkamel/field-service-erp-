# 02 · Offline-First Field Technician Mobile Engineering

> [← Back to Overview](../README.md)

---

## 1. The Field Connectivity Problem

Field technicians routinely install and service equipment inside **basements, pump rooms, newly constructed villas, and outer-district areas** where cellular connectivity drops to zero or fluctuates wildly.

A naive online-only mobile app fails catastrophically in this environment:
- Technicians cannot view customer addresses, required device colors, or remaining cash-on-delivery balances.
- Tapping "Complete Visit" on a flaky 3G connection causes either **lost completion reports** or **duplicate retries** that corrupt financial balances and double-credit commissions.

To solve this permanently, the Technician Mobile App (`React Native / Expo`) is engineered as a **true Offline-First distributed client**.

---

## 2. Local Persistence & Sync Outbox Architecture

The mobile client maintains a structured local **SQLite database (`v29` schema)** that acts as the single source of truth for the UI. Every screen reads instantaneously from SQLite, and every user mutation writes to SQLite first before touching the network.

```mermaid
sequenceDiagram
    autonumber
    participant Tech as Field Technician UI
    participant DB as Local SQLite (v29)
    participant Outbox as Sync Outbox Worker
    participant API as Backend API (.NET 10)
    participant Ledger as ProcessedSyncEvents Table

    Tech->>DB: Tap "Complete Visit" (Photos + TDS + Payment)
    DB->>DB: Save Local State + Enqueue Outbox Row (UUID EventId)
    DB-->>Tech: Instant Optimistic Confirmation (Works Offline)

    Note over Outbox,API: Network Reconnects (or Retries After Timeout)
    Outbox->>API: POST /sync/events { EventId: "uuid-v4", Payload }
    API->>Ledger: Check EventId Inside DB Transaction
    alt First Time Seen
        Ledger-->>API: Not Found — Proceed
        API->>API: Apply Workflow Transition + Financial Ledger + Insert EventId
        API-->>Outbox: 200 OK (Committed)
        Outbox->>DB: Mark Outbox Row Synced
    else Duplicate Retry (Network Dropped After Commit)
        Ledger-->>API: Already Processed
        API-->>Outbox: 200 OK (Idempotent Replay)
        Outbox->>DB: Mark Outbox Row Synced (Zero Duplication)
    end
```

---

## 3. Core Distributed-Mobile Engineering Guarantees

### 1. Client-Generated `EventId` Idempotency
Every state-mutating field action (accept task, decline task, mark en route, confirm arrival, add catalog item on site, record payment collection, complete visit) generates a deterministic **UUID v4 `EventId`** on the device at the moment of user intent. The server verifies `EventId` against `ProcessedSyncEvents` inside the same ACID database transaction as the domain mutation, guaranteeing **exactly-once operational effects** even across aggressive retries.

### 2. Incremental Delta Synchronization
Rather than downloading the technician's entire history on every foreground resume, the mobile sync engine exchanges a monotonic watermark/cursor with the backend, fetching only newly assigned tasks, updated dispatch notes, and catalog deltas—minimizing battery drain and cellular data consumption.

### 3. Structured Step-by-Step Field Execution & Proof-of-Presence
The app enforces a clean, low-friction field state sequence:
1. **Task Acceptance / Decline** (with mandatory decline reason fed back to the supervisor's Returned Tasks queue).
2. **En Route** notification.
3. **On-Site Arrival** with captured **GPS coordinates and accuracy metadata**.
4. **Work Execution**:
   - Displays exact device specifications, customer notes, **required appliance color**, and exact **remaining balance to collect on delivery**.
   - Supports **on-site catalog item additions** locked strictly to server-synced `CatalogUnitPrice` values and logged as audited `SiteChange` events.
   - Captures **Water Quality (`TDS`) readings**, **installation/completion photos**, and **payment/POS receipt photos** via a resilient background media upload queue.
5. **Visit Completion** routed directly into the Supervisor Completion Review queue.

### 4. Mobile Security & Operational Controls
- **Screen Capture Governance**: By default, sensitive customer data screens are protected against unauthorized screenshots. Supervisors and Admins can toggle a **temporary per-technician Screen Capture Support flag** from the office portal when remote technical troubleshooting is required, with full audit logging.
- **Shift & Telemetry Awareness**: Tracks on-shift availability, last known GPS telemetry, and automated end-of-shift policies to keep dispatch recommendations accurate.
