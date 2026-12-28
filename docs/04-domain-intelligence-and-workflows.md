# 04 · Domain Intelligence & Operational Workflows

> [← Back to Overview](../README.md)

---

## 1. Engineering from Real Frontline Pain Points

Many ERP systems fail in the field not because of missing CRUD screens, but because they ignore the subtle operational edge cases that happen every day in real companies. Below are six domain-specific engineering features built directly from real operational patterns.

---

## 2. The 45-Day Pre-Call Maintenance Audit Guard

### The Problem
Customers on a 3-month filter-replacement cycle occasionally open a **complaint or ad-hoc maintenance visit** two weeks before their scheduled reminder date, during which the technician replaces their full filter set. Without cross-module awareness, the periodic maintenance team still calls the customer two weeks later asking them to book a filter change—damaging customer trust.

### The Engineering Solution
The Periodic Maintenance engine runs an automated **45-day lookback audit** across every customer's recent closed visits (both complaints and service orders):
- **Device-Family Classification**: Distinguishes between **RO Water Purifiers**, **Jumbo Whole-House Filters**, and **Water Dispensers**, ensuring a recent dispenser visit does not falsely suppress a purifier filter reminder.
- **Actionable Pre-Call Warning Banner**: Surfaces the exact recent order number, days elapsed, technician name, and actual work performed directly on the maintenance card.
- **One-Click Governed Roll-Forward**: Allows reception to roll the cycle forward (with customizable `1 / 2 / 3 / 4 / 6 / 12`-month intervals per customer/device) cleanly without falsely marking the schedule as "Cancelled".

---

## 3. Atomic Per-City & Regional Customizable Order Numbering

### The Problem
Organizations migrating from regional spreadsheets already have established tracking sequences (e.g., Riyadh at `#1212`, Eastern Province cluster at `#E452`). Forcing a rigid global auto-increment breaks continuity with existing customer invoices and regional reporting.

### The Engineering Solution
A dedicated `CityOrderNumberSequences` engine provides:
- **Unified Regional Counters & Standalone City Counters**: Cities belonging to a unified operational region (e.g., all 7 Eastern Province cities) atomically share a single regional sequence, while standalone metropolitan cities (Riyadh, Jeddah, Makkah, Taif) each maintain an independent counter.
- **Concurrency-Safe Atomic Allocation**: Sequence increments execute inside serialized database transactions so concurrent receptionists or supervisors can never collide on an order number.
- **Admin-Only Starting-Number Continuation**: Executive Admins can optionally enter a custom starting number when creating an order (e.g., `#10000`), and the system automatically advances the regional counter so all subsequent orders continue sequentially (`#10001`, `#10002`, ...) with zero manual input.

---

## 4. Smart Multi-City Technician Recommendation Engine

On the Dispatch board, every unassigned order automatically highlights the **best-fit technician** calculated deterministically from:
1. **City & Geographic Zone Coverage** (supporting technicians who serve multi-city regional clusters).
2. **Required Skill Match** (e.g., RO Install vs. Commercial Plant vs. Dispenser vs. Jumbo).
3. **Live Shift Status** (`OnShift` / `Available` vs. `InProgress`).
4. **Daily Capacity & Workload Balance** (booked minutes vs. shift capacity, visualized per technician).

Supervisors managing multi-city regions also have a controlled **"Show Adjacent Branch Technicians Within My Region"** fallback when a specific city's local pool is fully booked.

---

## 5. Governed Supervisor Manual Close

In real field operations, a supervisor may coordinate an urgent visit by phone or handle a job where a technician's phone ran out of battery. Instead of leaving orders stuck forever in `AwaitingSupervisorAssignment`, a **Governed Manual Close** workflow allows authorized supervisors to close an order on behalf of a technician while enforcing full compliance:
- Requires selecting the **actual executing technician**, entering a **mandatory manual-close reason**, **completion summary**, and **verified financial settlement**.
- Automatically enforces the **same BNPL/link payment guards** as standard closures.
- Triggers the exact same downstream engines: **technician commission accrual**, **periodic maintenance scheduling**, and an **explicitly tagged audit log entry**.

---

## 6. Live E-Commerce Catalog Sync & Smart Intake Ergonomics

- **15-Minute Live Storefront Synchronization**: A background worker polls the company's e-commerce storefront API every 15 minutes using bearer-token authentication, syncing active products, regular vs. promotional offer pricing, stock availability, and percent-encoded media URLs—keyed on immutable `StoreProductId` rather than nullable SKUs.
- **Smart Intake Ergonomics**:
  - **One-Click Clipboard Paste & Saudi Phone Normalization**: Automatically normalizes `+966`, `00966`, Arabic-Indic digits (`٠-٩`), and whitespace into canonical `05xxxxxxxx` format with instant customer history lookup.
  - **Conditional Appliance Color Selector**: Automatically appears for dispensers, ice makers, and faucets, embedding the selected color directly into the order item snapshot so supervisors, field technicians, and printed invoices all stay aligned.
  - **Shared Branch Quick-Notes & On-Hold Expiry Worker**: Staff can reuse or contribute shared operational notes, and `OnHold` orders automatically release technicians and alert reception via a background worker the moment their hold window expires.
