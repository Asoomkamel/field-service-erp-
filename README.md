<div align="center">

# Field Service & Multi-Branch Operations ERP — Architecture & Engineering Case Study

**An End-to-End Enterprise Ecosystem: Cloud-First Modular Monolith, Multi-Role Operations Web Portal, Windows Desktop Shell, and Offline-First Field Technician Mobile App**

[English](README.md) · [العربية](README.ar.md)

[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet&logoColor=white)](#architecture-overview)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-336791?style=flat-square&logo=postgresql&logoColor=white)](#architecture-overview)
[![React 18](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](#architecture-overview)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](#architecture-overview)
[![React Native / Expo](https://img.shields.io/badge/React_Native-Offline--First-000020?style=flat-square&logo=expo&logoColor=white)](docs/02-offline-first-mobile-engineering.md)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-0F2147?style=flat-square)](#architecture-overview)
[![Architecture](https://img.shields.io/badge/Status-Production_Deployed-059669?style=flat-square)](#engineering-impact--scale)

</div>

---

> **Confidentiality & Portfolio Notice**  
> This public repository is an **architectural and engineering case study** documenting the design, distributed systems patterns, financial governance, and domain engineering behind a production enterprise Field Service ERP platform. To protect proprietary intellectual property and client confidentiality, **no source code, internal infrastructure endpoints, credentials, or production UI screenshots are included.**

---

## Executive Summary

Enterprise field-service organizations—such as water purification, home appliance installation, and recurring technical maintenance providers—frequently outgrow spreadsheets and fragmented messaging tools. Operational breakdowns occur at the exact boundaries between **sales intake**, **multi-city dispatch**, **low-connectivity field execution**, **electronic/split payment verification**, and **recurring maintenance follow-up**.

I architected and delivered a **unified four-application enterprise ecosystem** designed from the ground up for high-volume, multi-branch operations across multiple cities and regions. The platform enforces **strict financial governance**, **real-time dispatch intelligence**, and **true offline-first mobile resilience**, transforming chaotic manual workflows into an auditable, deterministic operational pipeline.

---

## Engineering Impact & Scale

| Engineering Dimension | Production Implementation & Scope |
| :--- | :--- |
| **Unified Multi-Platform Ecosystem** | **4 coordinated applications** sharing a strict typed contract: `.NET 10` Backend API, `React 18` Operations Web Portal, `WinForms / WebView2` Windows Desktop Shell, and `React Native / Expo` Offline-First Technician Mobile App. |
| **Zero-Downtime Schema Evolution** | **57 additive migration phases** coordinated by PostgreSQL exclusive advisory locks and idempotent DDL guards—ensuring safe horizontal restarts and zero destructive schema drops in production. |
| **Offline-First Field Resilience** | Local `SQLite` persistence (**v29 schema**) with a deterministic **Sync Outbox** and client-generated `UUID` idempotency keys (`EventId`), guaranteeing zero lost updates or duplicate financial entries in zero-signal environments. |
| **Multi-Branch & Multi-City Isolation** | Strict tenant/branch scoping via ORM Global Query Filters, combined with **multi-city regional supervisor scoping** and **atomic per-city/region customizable order numbering**. |
| **Financial & Security Governance** | Enforced **Segregation of Duties (SoD)** across cash, card/POS, split deposit + on-delivery collection, and BNPL electronic payment links—backed by immutable audit logs and catalog-enforced pricing integrity. |
| **Automated Verification & Reliability** | **140+ automated backend unit & integration tests**, strict TypeScript & ESLint zero-warning gates across Web and Mobile, and automated daily encrypted cloud backups with verification. |

---

## Architecture Overview

The system follows a **Cloud-First Modular Monolith** architecture backed by PostgreSQL, delivering low-latency real-time synchronization via SignalR while keeping deployment topology lean, predictable, and cost-efficient.

```mermaid
flowchart TB
    subgraph Clients["Multi-Platform Client Layer"]
        Web["Office Web SPA<br/>(React 18 + TypeScript + RTL)"]
        Desktop["Windows Desktop Shell<br/>(WinForms + WebView2 Dual-Mode)"]
        Mobile["Field Technician Mobile App<br/>(React Native + Expo + SQLite v29)"]
    end

    subgraph Gateway["Edge & Reverse Proxy Layer"]
        Proxy["TLS Termination & Reverse Proxy<br/>(HTTP/2, WebSockets, Rate & IP Controls)"]
    end

    subgraph Core["Enterprise Backend (.NET 10 Modular Monolith)"]
        API["REST API & Auth Layer<br/>(JWT + Dynamic RBAC + SoD Guards)"]
        Hub["SignalR Real-Time Hub<br/>(Live Dispatch, Alerts & Status Sync)"]
        Workers["Background Workers<br/>(Store Sync, Hold Expiry, Maintenance, Alerts)"]
        Domain["Domain Engines<br/>(Workflow State Machine, Pricing, Commissions)"]
    end

    subgraph Data["Persistence & External Integrations"]
        DB[("PostgreSQL 18<br/>(57 Additive Phases + Advisory Locks)")]
        Store["E-Commerce Storefront API<br/>(15-Min Live Catalog & Stock Sync)"]
        Storage["Encrypted Media & Automated Backups"]
    end

    Web <-->|HTTPS / WSS| Proxy
    Desktop <-->|HTTPS / WSS| Proxy
    Mobile <-->|Delta Sync + Outbox UUIDs| Proxy
    Proxy <--> API
    Proxy <--> Hub
    API --> Domain
    Workers --> Domain
    Domain --> DB
    Workers <--> Store
    API --> Storage
```

---

## End-to-End Operational Lifecycle

Every service order moves through a strictly governed state machine where transitions, financial preconditions, and role permissions are enforced server-side.

```mermaid
flowchart LR
    A["1. Lead & Intake<br/>(CRM + Smart Paste<br/>+ Color/Zone Rules)"] --> B["2. Multi-City Dispatch<br/>(Smart Tech Ranking<br/>+ Load Balancing)"]
    B --> C["3. Field Execution<br/>(Offline-First Mobile<br/>GPS + Photos + TDS)"]
    C --> D["4. Financial Verification<br/>(SoD Guard: Cash / Split<br/>/ BNPL Link Confirm)"]
    D --> E["5. Supervisor Approval<br/>(Report Audit or<br/>Governed Manual Close)"]
    E --> F["6. Post-Closure Engine<br/>(Auto Commissions +<br/>Periodic Maintenance)"]
    F -.->|"45-Day Pre-Call<br/>Audit Guard"| A
```

---

## Architectural Deep-Dive Documentation

Explore the five focused engineering documents in this repository for detailed breakdowns of the system design, distributed sync mechanics, security controls, and architectural trade-offs:

| Document | Engineering Focus |
| :--- | :--- |
| **[01 · System Architecture & Modular Monolith](docs/01-system-architecture.md)** | Multi-branch isolation, 57-phase additive advisory-locked migrations, SignalR live state propagation, and the dual-mode Windows Desktop Shell. |
| **[02 · Offline-First Field Mobile Engineering](docs/02-offline-first-mobile-engineering.md)** | Local SQLite v29 architecture, Outbox pattern, UUID `EventId` idempotency, delta synchronization, GPS proof-of-presence, and media resilience. |
| **[03 · Financial Governance & Security Hardening](docs/03-financial-governance-and-security.md)** | Segregation of Duties (SoD), BNPL & split-payment guards, catalog pricing integrity, dynamic per-supervisor RBAC, audit trails, and backup posture. |
| **[04 · Domain Intelligence & Operational Workflows](docs/04-domain-intelligence-and-workflows.md)** | 45-day pre-call maintenance audit guard, per-city/region atomic order numbering, smart technician recommendation engine, governed manual close, and live e-commerce sync. |
| **[05 · Architecture Decision Records (ADRs)](docs/05-architecture-decision-records.md)** | Six real-world engineering trade-offs explaining *why* each architectural choice was made over competing alternatives. |

---

## Key Engineering Highlights

- **Zero-Trust State & Financial Guards**: Business rules are never trusted to the client. Approval of BNPL/electronic-link orders is server-blocked until confirmed by authorized personnel; catalog prices cannot be arbitrarily overridden; field additions are audited as explicit site-change events.
- **Resilient Distributed Sync**: Technicians operate seamlessly inside basements and low-coverage districts. Mutations are persisted locally in SQLite, queued in an Outbox with client-generated UUIDs, and reconciled idempotently against the backend without risking duplicate orders or double-counted commissions.
- **Real-World Operational Intelligence**: Features were engineered directly from frontline operational bottlenecks—including an automatic **45-day pre-call maintenance guard** that prevents embarrassing duplicate reminder calls after recent complaint/maintenance visits, and **atomic per-city/region order counters** that preserve legacy enterprise tracking continuity.
- **Enterprise-Grade Delivery & Observability**: Full automated test suite, zero-warning static analysis gates, stale-bundle auto-recovery in the SPA, unified A4 PDF & UTF-8 XLSX reporting engine, and encrypted automated database backups.

---

## Author & Contact

Designed, architected, and engineered end-to-end by **[@Asoomkamel](https://github.com/Asoomkamel)** — Full-Stack Systems Architect & Application Security Specialist.

> Interested in discussing enterprise ERP architecture, offline-first mobile systems, or secure full-stack engineering? Feel free to connect via GitHub.
