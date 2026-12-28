# 03 · Financial Governance & Security Hardening

> [← Back to Overview](../README.md)

---

## 1. Security-by-Design Posture

Because a Field Service ERP directly governs **revenue collection, BNPL financing links, technician commissions, and customer PII**, security controls are embedded directly inside the domain and persistence layers—never left as UI-only conveniences.

---

## 2. Segregation of Duties (SoD) & Electronic Payment Guards

One of the highest-risk failure modes in field service operations is **premature order closure** on orders paid via electronic payment links or Buy-Now-Pay-Later (BNPL) providers (such as Tabby, Tamara, Madfu, or Emkan). If an operations supervisor approves and closes a visit before the electronic link is verified as paid, the company risks shipping and installing high-value equipment without confirmed settlement.

To eliminate this risk, the system enforces a **server-side Segregation of Duties state guard** mirrored consistently across both the API and UI:

```mermaid
flowchart TD
    A["Technician Completes Field Visit"] --> B{"Payment Method<br/>Requires Electronic Link?"}
    B -- "No (Cash / POS / Verified Split)" --> C["Supervisor Reviews Report & Media"]
    B -- "Yes (BNPL / Payment Link)" --> D{"Link Settlement<br/>Confirmed?"}
    D -- "No (Pending)" --> E["Server BLOCKS Approval & Closure<br/>(409 Conflict + Visual Guard Banner)"]
    E --> F{"Authorized Role Confirms Link<br/>(Reception / Admin /<br/>Permitted Supervisor)"}
    F --> D
    D -- "Yes (Confirmed Paid)" --> C
    C --> G["Order Approved & Closed<br/>(Immutable Audit Log + Commission Accrual)"]
```

### Supported Payment Flows
- **Cash & Mobile POS (Network/Card)**: Technician records collection and uploads POS receipt photo for supervisor verification.
- **Split Payment (Deposit + On-Delivery Balance)**: Reception records a verified upfront deposit; the system automatically calculates the exact remaining balance and surfaces it prominently to both the technician in the mobile app and the supervisor during closure.
- **BNPL & Electronic Links**: Strictly gated by link-confirmation state. Confirmation authority belongs to Reception and Executive Admins by default, with an optional **granular per-supervisor permission (`payments.confirm_link`)** that can be enabled selectively for specific regional managers without granting blanket access.

---

## 3. Catalog Pricing Integrity

- **Single Source of Truth**: Every line item's unit price originates from the server-side catalog (`CatalogUnitPrice`), continuously synchronized with the e-commerce storefront.
- **No Arbitrary Client Overrides**: Mobile clients cannot submit arbitrary discounted prices. Any additional parts or filters installed on site must be selected from the synced catalog and are recorded as explicitly audited `SiteChange` events.
- **Governed Price Adjustments & Returns**: Post-intake price edits, returns, and replacements require explicit office authority and produce immutable before/after audit records.

---

## 4. Dynamic Granular RBAC & Permission Matrix

Rather than hardcoding coarse roles that force over-privileging, the system combines **role-based access control** with **fine-grained per-supervisor capability flags** persisted on the user record:

| Capability | Executive Admin | Operations Supervisor | Order Receiver (Reception) | Field Technician |
| :--- | :---: | :---: | :---: | :---: |
| Create Service Orders | All Cities | Optional (`orders.create`, Scoped to Assigned Cities Only) | Branch Cities | — |
| Custom Order Start Number | Yes (Admin-Only) | — | — | — |
| Multi-City Dispatch & Reassignment | All Cities | Assigned Cities Only | — | — |
| Governed Manual Close (On Behalf of Tech) | All Cities | Assigned Cities Only | — | — |
| Confirm BNPL / Electronic Link Settlement | All Cities | Optional (`payments.confirm_link`, Scoped) | Branch Cities | — |
| Execute Field Visit & Upload Proof | — | — | — | Assigned Tasks Only |
| System Settings & Numbering Sequences | Yes | — | — | — |

---

## 5. Auditability, Network Hardening & Automated Backups

- **Immutable Audit Trails**: Every critical mutation—order creation, price adjustment, link payment confirmation, manual supervisor closure, technician reassignment, permission change, and numbering sequence update—is written to a structured `AuditLogs` ledger with actor identity, timestamp, entity target, and structured metadata.
- **Zero-Trust Reverse Proxy & Relay Isolation**: Production endpoints sit behind a TLS-terminating reverse proxy with strict header sanitization. Where third-party financial gateways enforce IP whitelisting, locked internal relay paths validate both **source IP** and a **cryptographic shared secret header** (stripped before upstream forwarding), returning `403 Forbidden` to all unauthorized traffic.
- **Automated Daily Encrypted Cloud Backups**: Scheduled daily logical database dumps (`pg_dump`) are compressed, validated, retained on a rolling schedule locally, and replicated to off-server cloud storage—ensuring rapid disaster recovery without manual intervention.
