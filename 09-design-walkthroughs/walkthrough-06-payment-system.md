# Walkthrough 6: Design a Payment System

> **Prompt:** "Design the payment system for an e-commerce/healthcare marketplace: customers pay for orders using cards and UPI through external payment providers."
>
> Why it's asked at Staff level: correctness under failure — idempotency, unknown outcomes, state machines, double-entry ledgers, reconciliation and compliance. Scale is modest; **correctness is everything**.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Payment methods & providers? | Integration design | Cards and UPI via 2 external payment service providers (PSPs) |
| Flows? | Scope | Authorize & capture (or direct charge), refunds, payouts to merchants (stretch) |
| Volume? | Scale | 5M payments/day ≈ 60/s avg, 600/s peak (sales) |
| Card data handling? | PCI scope | Never store raw card data; PSP-hosted fields/tokenization |
| Currency? | Ledger design | INR primarily, multi-currency later |
| Consistency? | Correctness | No double charges, no lost payments; every rupee accounted for |
| Latency? | UX | Payment confirmation within seconds; async completion acceptable for UPI |

**Requirements:** exactly-once charging from the user's perspective, auditable ledger, reconciliation with PSPs and banks, high availability for checkout, PCI/financial compliance.

---

## 2. Estimates (5–10 min)
```
Writes: ~600/s peak payments; each payment → ~5–10 state changes + ledger entries → ~6K writes/s peak
Storage: 5M/day × ~5 KB (payment + events + ledger lines) = 25 GB/day ≈ 9 TB/year
```
**Implication (say it):** "Scale fits a well-provisioned relational database with ACID transactions; the challenge is correctness, failure handling and reconciliation, not throughput."

---

## 3. API & Data Model (10–13 min)

```
POST /v1/payments
  Idempotency-Key: <uuid from client per checkout attempt>
  { order_id, amount: 129900, currency: "INR", method: "card", payment_method_token }
  → 201 { payment_id, status: "PROCESSING" | "REQUIRES_ACTION" | "SUCCEEDED" | "FAILED", next_action }
GET  /v1/payments/{id}
POST /v1/payments/{id}/refunds   (Idempotency-Key)
Webhooks from PSP → /psp/{provider}/events (signature verified)
```

| Table | Purpose |
|---|---|
| `payments` (id, order_id, amount, currency, status, psp, psp_reference, version) | Payment intent & state machine |
| `payment_attempts` (id, payment_id, psp, request, response, status) | Each call to a PSP (retries, failover) |
| `idempotency_keys` (key, scope, request_hash, response, status, expires_at) | Safe client retries |
| **`ledger_entries`** (id, transaction_id, account_id, debit/credit, amount, currency, created_at) | Double-entry, append-only |
| `accounts` (customer funds clearing, merchant payable, PSP receivable, fees, refunds) | Ledger accounts |
| `outbox` | Reliable event publishing |
| `reconciliation_records` | Imported PSP settlement files & match results |

Amounts as **integer minor units** (paise); never floats.

---

## 4. High-Level Design (13–23 min)

```
Checkout → Payment API (idempotency check) → Payment service (state machine, single DB transaction per step)
                                                │ 1. create payment (CREATED) + outbox
                                                │ 2. call PSP via PSP adapter (timeouts, retries w/ same PSP idempotency key)
                                                │ 3. record attempt result → state transition → ledger entries + outbox
                                                ▼
                                  PSP adapters (per provider: auth, signing, mapping, circuit breakers)
PSP webhooks → Webhook ingestor (verify signature, dedupe by event ID, enqueue) → Payment service (state update)
Outbox relay → event bus → Order service (mark paid), notifications, analytics
Reconciliation job (daily + intraday): PSP settlement reports ↔ internal ledger → mismatches → ops queue
Ledger service: append-only double-entry; balances derived
```

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Idempotency end to end
| Layer | Mechanism |
|---|---|
| Client → API | `Idempotency-Key` per checkout attempt; server stores key + request hash + final response in the **same DB transaction** as the payment creation; duplicates return the stored response; same key with different body → 422 |
| Payment service → PSP | Pass a deterministic PSP idempotency key (e.g., `payment_id:attempt_no`) so retries don't double charge |
| Webhooks | Dedupe by PSP event ID; process idempotently (state transitions are conditional) |
| Events to other services | Consumers dedupe by event ID (inbox pattern) |

### Deep dive B: State machine & unknown outcomes
```
CREATED → PROCESSING → (REQUIRES_ACTION → PROCESSING) → SUCCEEDED
                     ↘ FAILED
                     ↘ UNKNOWN  (timeout / network error after sending to PSP)
SUCCEEDED → PARTIALLY_REFUNDED / REFUNDED
```
- Transitions are **conditional updates** (`UPDATE … SET status = 'SUCCEEDED', version = v+1 WHERE id = ? AND status = 'PROCESSING' AND version = v`) → no illegal or duplicate transitions.
- **Timeout ≠ failure.** If the PSP call times out, the charge may have succeeded:
  1. Mark `UNKNOWN`; don't tell the user "failed".
  2. Query the PSP by idempotency key/reference with backoff; also wait for webhooks.
  3. Resolve to SUCCEEDED/FAILED; reconciliation is the final safety net.
- Never retry with a **new** PSP idempotency key or a different PSP until the first attempt's outcome is known (would risk double charge).

### Deep dive C: Double-entry ledger
```
Customer pays ₹1,299 for an order (PSP fee ₹26):
  Debit  PSP receivable          1,299
  Credit Merchant payable        1,273
  Credit Platform fee revenue       26
Refund ₹1,299: reverse entries (new entries, never edit/delete)
```
| Rule | Why |
|---|---|
| Every transaction's debits = credits | Invariant check catches bugs |
| Append-only, immutable | Auditability; corrections via reversing entries |
| Balances derived (or snapshot + entries) | Consistency |
| Ledger writes in the same transaction as state changes (or via outbox to a ledger service with idempotency) | No state/ledger divergence |

### Deep dive D: Reconciliation
- Import PSP settlement reports (daily files/APIs) → match by PSP reference → compare amounts, fees, statuses.
- Categories: matched, missing internally (we think failed, PSP captured → refund or mark success), missing at PSP, amount mismatch.
- Auto-resolve known cases; ops queue for others; aging alerts.
- **Staff point:** reconciliation is not an afterthought — it's the system's ultimate correctness mechanism, because distributed failures will happen.

### Deep dive E: PSP failover & resilience
- Circuit breakers per PSP; route new payments to the secondary PSP when the primary is unhealthy.
- **Never fail over an in-flight attempt** with unknown status (double-charge risk).
- Timeouts tuned to PSP latency; bulkheads per PSP.

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Handling |
|---|---|
| App crash after PSP success, before DB update | Webhook or status polling resolves; reconciliation catches leftovers |
| Duplicate client submissions (double click, retries) | Idempotency key returns same result |
| PSP outage | Breaker opens → secondary PSP for new payments; user messaging |
| Webhook delays/out of order | Conditional transitions; ignore stale events |
| DB primary failure | Synchronous standby in another AZ (RPO 0), automatic failover; idempotency protects retries |
| Bad deploy | Canary with payment success rate guardrails; feature flags for new PSP integrations |

**SLIs:** payment success rate (by method/PSP), p99 latency to terminal state, % UNKNOWN older than 15 min, reconciliation mismatch rate, ledger imbalance (must be 0).

**Compliance:** PCI DSS scope minimized via PSP tokenization; encryption, access audits, separation of duties; financial audit trail; RBI rules for Indian payments (e.g., tokenization/storage restrictions) — verify specifics.

---

## 7. Scaling 10× & Evolution
- Partition payments by merchant or payment ID if a single primary saturates; ledger partitioned by account with care for cross-account transactions (single-shard transactions by co-locating, or saga + clearing accounts).
- Multi-region: payments home region per merchant/customer; active-passive with synchronous standby across zones.
- Payouts, multi-currency (FX rates captured at transaction time), subscriptions.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not use a distributed transaction with the PSP?" | "External PSPs can't participate in 2PC. The safe pattern is idempotent requests, explicit unknown states, webhooks/polling and reconciliation." |
| "What if the user retries after a timeout and we charge twice?" | "The client reuses the idempotency key, so the server returns the original payment; server retries to the PSP reuse the PSP idempotency key." |
| "Why not NoSQL for scale?" | "We need multi-row ACID for state + ledger + outbox, and 600 payments/s fits a relational primary easily. I'd only partition later, by merchant." |
| "How do you know money isn't lost?" | "Double-entry invariants, immutable ledger, and daily reconciliation against PSP settlements with alerts on mismatches." |
| "Can you mark a payment failed on timeout?" | "No — timeouts are unknown outcomes; marking failed risks charging the user while showing failure. We resolve via status queries and webhooks." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| Idempotency key on API | Idempotency at every hop (client, PSP, webhooks, events) |
| Success/failed states | Explicit UNKNOWN state, conditional transitions, no premature failover |
| Single balance column | Double-entry append-only ledger with invariants |
| No reconciliation | Reconciliation as the correctness backstop |
| Over-scales | States scale is modest and focuses on correctness |

## 10. Common Mistakes
- Floats for money.
- Treating timeouts as failures.
- Retrying a PSP call without its idempotency key or switching PSPs mid-attempt.
- Mutable balances without a ledger.
