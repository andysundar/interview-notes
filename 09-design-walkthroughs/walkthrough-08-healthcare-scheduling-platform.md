# Walkthrough 8: Design a Multi-Tenant Healthcare Appointment Scheduling Platform

> **Prompt:** "Design a SaaS platform used by thousands of hospitals and clinics to manage clinician schedules and let patients book appointments online, integrated with each hospital's EHR."
>
> Why it's asked (and why it's a strong differentiator for you): scale is moderate, but the design must handle **correctness (no double booking)**, multi-tenancy, regulated data (PHI), integrations with unreliable external systems, data residency, and high availability for clinical operations. Staff candidates show they don't over-engineer scale and instead focus on what actually matters.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Tenants & scale? | Sizing, tenancy model | 3,000 hospitals/clinics, 100K clinicians, 30M patients; 500K appointments/day |
| Who books? | Flows | Patients (portal/app), front-desk staff, call centers, EHR-originated bookings |
| Source of truth for schedules? | Integration design | Our platform for most tenants; for some large hospitals the **EHR is the source of truth** and we sync |
| Booking rules? | Domain complexity | Slot types, durations, clinician rules, insurance eligibility, buffers, overbooking policies per tenant |
| Regulations & residency? | Architecture | HIPAA (US), GDPR (EU), India DPDP; data stays in-country per tenant |
| Availability expectations? | DR | Clinics operate 7am–9pm; booking downtime hurts revenue and care; 99.95% target |
| Notifications? | Scope | SMS/email/WhatsApp reminders |

**Requirements:** never double-book a slot; patients and staff see consistent availability; EHR sync; reminders; tenant isolation; compliance (audit, encryption, residency); 99.95% availability.

---

## 2. Estimates (5–10 min)
```
Bookings: 500K/day + ~3× updates (reschedule/cancel/check-in) ≈ 2M writes/day ≈ 25/s avg; peak (Mon 9–10am) ~200/s
Availability searches: 20M/day ≈ 230/s avg, ~2K/s peak
Storage: appointments 180M/year × 2 KB ≈ 360 GB/year; slots precomputed 90 days ahead:
         100K clinicians × ~20 slots/day × 90 days = 180M slot rows ≈ 50 GB
Reminders: ~1M messages/day
```
**Implication (say it):** "This is modest scale — a relational database per regional cell handles it comfortably. The hard problems are double-booking correctness under concurrency, EHR integration reliability, tenant isolation and compliance."

---

## 3. API & Data Model (10–13 min)

```
GET  /v1/tenants/{t}/availability?clinician=…&location=…&from=…&to=…&visit_type=…
POST /v1/tenants/{t}/appointments          Idempotency-Key  { slot_id, patient_id, visit_type, … }
     → 201 { appointment_id, status: CONFIRMED | PENDING_EHR }
POST /v1/tenants/{t}/appointments/{id}/cancel | reschedule
FHIR façade for partner/EHR apps: Appointment, Slot, Schedule resources (SMART on FHIR auth)
```

| Table (per tenant, tenant_id in every row) | Notes |
|---|---|
| `schedules` (clinician, location, rules, version) | Templates generating slots |
| `slots` (slot_id, clinician_id, start, end, status: AVAILABLE/HELD/BOOKED/BLOCKED, hold_id, hold_expires_at, version) | One row per bookable slot (or capacity counter for group slots) |
| `appointments` (id, slot_id, patient_id, status, source, ehr_ref, version) | Booking record |
| `patients` (pseudonymous ID, contact preferences; PHI fields encrypted) | Minimal PHI |
| `outbox`, `audit_log` | Reliable events, compliance |
| Unique constraint: one active appointment per slot (`UNIQUE (slot_id) WHERE status IN ('HELD','BOOKED')`) | Database-enforced no double booking |

---

## 4. High-Level Design (13–23 min)

```
Patients/staff/call center ─► Edge (WAF, TLS) ─► API gateway (OIDC/SSO per tenant, rate limits)
         │
         ▼   tenant directory: tenant → regional cell
   Regional CELL (e.g., India-1, EU-1, US-1; each tenant homed in one cell, DR pair in same country)
     ├─ Scheduling service (slots, holds, bookings) ── relational DB (primary + sync standby across AZs)
     ├─ Availability read model (precomputed availability per clinician/day; cache) ◄── events
     ├─ Integration service (EHR adapters: FHIR/HL7 v2 via interface engines) ── queues per tenant
     ├─ Notification service (SMS/email/WhatsApp providers, templates, consent) ◄── events
     ├─ Outbox relay → event bus (per cell)
     └─ Audit pipeline → immutable audit store
   Analytics: de-identified CDC → warehouse
```

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Preventing double booking
| Option | Assessment |
|---|---|
| Distributed lock (Redis) per slot | Extra dependency; locks without fencing aren't correctness-safe |
| `SELECT … FOR UPDATE` then insert | Works; holds row locks during the transaction |
| **Conditional update on slot row** (decision) | `UPDATE slots SET status='BOOKED', version=version+1 WHERE slot_id=? AND status='AVAILABLE'` → 1 row = success, 0 = taken; same transaction inserts the appointment + outbox event |
| Unique constraint backstop | Partial unique index guarantees at most one active booking per slot even if code has bugs |

**Holds for multi-step booking:** patient picks a slot → `HELD` with `hold_expires_at = now + 10 min` → completes forms/insurance → confirm; expiry job releases abandoned holds (TCC-like Try/Confirm/Cancel).

**Group/capacity slots** (vaccination drives): `UPDATE … SET booked = booked + 1 WHERE slot_id = ? AND booked < capacity`.

### Deep dive B: EHR integration (source of truth outside our system)
| Tenant mode | Design |
|---|---|
| Platform is source of truth | Book locally (strongly consistent), push to EHR asynchronously via outbox → integration queue; retries with backoff; DLQ + ops dashboard |
| **EHR is source of truth** | Saga: hold slot locally → call EHR booking API (timeout, idempotency key) → on success confirm; on failure release hold; on timeout → `PENDING_EHR`, poll EHR status, notify user when resolved |
| Inbound EHR changes | Subscribe to EHR events (FHIR Subscriptions/HL7 SIU messages) → update local slots; conflict policy: EHR wins; notify affected patients |
| Reconciliation | Nightly compare local appointments vs EHR schedules per tenant; fix drift, alert |

**Staff point:** external systems are slow, flaky and sometimes wrong; design explicit pending states, idempotency, reconciliation and per-tenant isolation of integration queues (one hospital's broken interface must not stall others).

### Deep dive C: Multi-tenancy & isolation
| Concern | Decision |
|---|---|
| Tenancy model | **Cells per region** (pooled tenants per cell); very large hospital networks get dedicated cells (silo) |
| Data isolation | `tenant_id` from validated token only; repository-level filters + database row-level security; per-tenant encryption keys (envelope encryption, customer-managed keys for enterprise) |
| Noisy neighbors | Per-tenant rate limits, per-tenant integration queues/consumers, availability search caching |
| Configuration | Tenant-specific booking rules, templates and EHR adapters as versioned configuration |
| Residency | Tenant homed in an in-country cell; DR pair in the same jurisdiction |

### Deep dive D: Availability search at peak
- Precomputed availability read model (per clinician/location/day), updated from booking events within seconds.
- Cache hot clinic queries (short TTL); final correctness enforced at booking time (conditional update) — search may be slightly stale, booking never wrong.
- Show "slot just taken" gracefully and suggest alternatives.

### Deep dive E: Compliance & security
- PHI minimization in events and notifications (reminder text without diagnosis; links requiring login).
- Audit every access to patient appointments (who, what, when, why), immutable store, patient access reports.
- Encryption at rest and in transit; private endpoints; least-privilege access; break-the-glass for staff overrides.
- Consent for SMS/WhatsApp; opt-outs honored.
- Observability without PHI (redaction in telemetry pipeline).

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Handling |
|---|---|
| DB primary failure | Synchronous standby (RPO 0), automatic failover in the cell |
| Region/cell outage | Warm standby cell in same country; runbook-driven failover (RTO ~30 min); clinics fall back to **downtime procedures** (read-only schedule exports cached locally/printed) |
| EHR outage | Bookings go to `PENDING_EHR` (or blocked for EHR-source tenants with clear messaging); queue drains on recovery |
| SMS provider outage | Secondary provider; retries; reminders are non-critical path |
| Monday-morning spike | Availability cache, read model, autoscaling of stateless services, rate limiting per tenant |
| Bad deploy | Cell-by-cell waves, canary tenants (internal/pilot clinics first), feature flags per tenant |

**SLIs/SLOs:** booking success rate (excluding "slot taken"), booking latency p99 < 1 s, availability freshness (95% of changes visible < 10 s), EHR sync lag per tenant, reminder delivery rate, double-booking incidents = 0 (invariant monitored by reconciliation queries).

---

## 7. Scaling 10× & Evolution
- More cells; tenants placed by region and size; cell count grows linearly.
- Waitlists and auto-fill of cancelled slots (event-driven).
- AI assistant (book/reschedule via chat) using tools on top of the same APIs with user-delegated auth and confirmations.
- Interoperability: expand FHIR APIs for partner apps.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not a NoSQL store for scale?" | "Peak writes are ~200/s; we need transactional booking + outbox + constraints. A relational DB per cell is simpler and safer; cells give horizontal scale." |
| "How do you guarantee no double booking across instances?" | "The database enforces it with a conditional update and a partial unique index — no distributed locks needed." |
| "What if the EHR confirms after we released the hold?" | "We use idempotent EHR requests and a PENDING_EHR state; if a late confirmation arrives, reconciliation detects it and either keeps the booking or cancels in the EHR, notifying staff." |
| "How do you stop one hospital's broken integration affecting others?" | "Per-tenant queues and consumers with their own retry budgets and circuit breakers; DLQs and dashboards per tenant." |
| "Isn't one cell a big blast radius?" | "Cells hold a bounded set of tenants; deployments roll cell by cell; large customers can have dedicated cells." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| Microservices + Kafka + NoSQL by default | Recognizes modest scale; chooses relational per cell; focuses on correctness and compliance |
| "Use a lock" for double booking | Conditional update + unique constraint + holds with expiry |
| EHR sync as an API call | Explicit modes (who's source of truth), sagas, pending states, reconciliation, per-tenant isolation |
| Mentions HIPAA | Concrete controls: PHI minimization, audit trail, residency cells, redaction, break-the-glass |
| DR as "multi-region" | In-country DR pairs, RPO/RTO, clinical downtime procedures |

## 10. Common Mistakes
- Over-engineering for scale that doesn't exist.
- Distributed locks for booking correctness.
- Treating the EHR as always available and correct.
- Sending PHI in SMS/notifications or logs.
- Ignoring residency in DR design.
