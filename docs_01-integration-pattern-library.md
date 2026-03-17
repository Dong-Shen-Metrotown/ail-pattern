# Azure Integration Pattern Library

**Version:** 1.0
**Status:** ACTIVE — Append-only. Do not modify existing sections.
**Maintained by:** Integration Architecture Team
**Last updated:** 2026-03-17

---

## Governance

### Purpose

This library is the permanent reference for the Azure Integration Services infrastructure skeleton. It captures every infrastructure design decision, its rationale, its trade-offs, and the anti-patterns it replaces. It is the "why" behind every pattern.

**What this library is:**
- A permanent record of proven infrastructure patterns
- The authoritative source for all integration layer implementations
- A trade-off reference — not a mandate

**What this library is not:**
- A step-by-step implementation guide (see Document 2)
- A business domain design document (see Document 3)
- A code repository

### How to Use This Library

| You are... | Use this document to... |
|------------|------------------------|
| Starting a new integration project | Understand which infrastructure decisions are already made for you |
| Filling in Document 2 (Implementation Template) | Reference the relevant pattern section for each decision |
| Reviewing an existing implementation | Verify alignment with established patterns |
| Proposing a new pattern | Follow the amendment process below |

### Versioning Scheme

```
v1.0   Initial version — shipment/logistics implementation
v1.1   First amendment — pattern(s) promoted from implementation 2
v2.0   Breaking change — existing pattern fundamentally revised
```

Changelog is maintained at the bottom of this document.

### Amendment Process

A pattern may only be promoted to this library after:

1. It has been used in **at least one completed implementation**
2. It has been documented in that implementation's Phase 7 feedback (Document 2)
3. It has been reviewed and approved by the integration architecture team
4. It does not contradict or destabilise an existing pattern

Proposed amendments are tracked in the `PROPOSED AMENDMENTS` section at the bottom of this document. They are **not authoritative** until promoted.

### Known Unknowns

The following scenarios have **not yet been tested** against these patterns. Exercise additional design caution if your implementation involves any of them:

| Unknown | Risk | Guidance |
|---------|------|----------|
| High volume (>50,000 msg/hr) | Table Storage throughput, Service Bus session throughput | Re-evaluate storage tier and consider Redis cache layer |
| Multi-tenant integration | CorrelationId namespace collision, shared state isolation | Prefix all PartitionKeys with TenantId |
| Non-XML message formats (JSON, flat file) | Transformation pipeline Stage 2 (XSLT) does not apply | Replace Stage 2 with Azure Function mapping |
| Multi-region deployment | Table Storage replication lag, cursor state consistency | Evaluate Cosmos DB for cursor and correlation registry |
| Push-based (webhook) inbound from 3rd party | APIM Option 1 stub needs full activation | Activate APIM Option 1, replace inbound poll with event trigger |
| ERP systems without LastModifiedTimestamp | Outbound change tracking mechanism does not apply | Design alternative change detection (hash comparison, event log polling) |
| More than 6 inbound sequence steps | Sequence state registry schema may need extension | Extend ShipmentSequenceStateRegistry with additional nullable step fields |

---

## Section 1 — The Two-Layer Architecture Principle

Every integration implementation built on this pattern library has exactly two layers:

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 1: INFRASTRUCTURE SKELETON                               │
│                                                                 │
│  Fixed across ALL implementations.                              │
│  Contains: system topology, polling patterns, singleton lock,   │
│  state management, race condition prevention, transformation     │
│  pipeline, adapter abstraction, batch fan-out, session          │
│  ordering, error handling, circuit breakers, DLQ replay,        │
│  security, observability.                                       │
│                                                                 │
│  → Designed once. Reused always.                                │
│  → Changing this layer requires a Pattern Library amendment.    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  LAYER 2: BUSINESS DOMAIN SKIN                                  │
│                                                                 │
│  Unique per implementation.                                     │
│  Contains: CorrelationId format, business entity ID rules,      │
│  status enumeration and ownership classification, inbound       │
│  sequence steps and prerequisites, message type inventory,      │
│  XSLT map definitions, ERP write targets per message type,      │
│  domain-specific table naming.                                  │
│                                                                 │
│  → Designed fresh for each project using Document 2.            │
│  → All design effort concentrates here.                         │
└─────────────────────────────────────────────────────────────────┘
```

**Why this separation matters:**

The infrastructure skeleton represents hundreds of hours of design discovery, failure mode analysis, and concurrency reasoning. Without this separation, every new integration project would re-litigate the same infrastructure decisions — and would likely get some of them wrong. The domain skin is where genuine business-domain expertise is required and where implementation teams should spend their design effort.

---

## Section 2 — System Topology Pattern

### Standard Azure Middleware Boundary

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          AZURE MIDDLEWARE                                │
│                                                                          │
│  ┌──────────────────┐  ┌─────────────────────┐  ┌───────────────────┐  │
│  │  OUTBOUND        │  │  SHARED SERVICES     │  │  INBOUND          │  │
│  │  Source → Target │  │                      │  │  Target → Source  │  │
│  │                  │  │  Table Storage       │  │                   │  │
│  │  Poll source     │  │  Blob Storage        │  │  Poll target      │  │
│  │  Transform       │  │  Key Vault           │  │  Transform        │  │
│  │  Deliver         │  │  App Insights        │  │  Sequence-enforce │  │
│  │                  │  │  App Configuration   │  │  Deliver          │  │
│  │                  │  │  Integration Account │  │                   │  │
│  │                  │  │  APIM                │  │                   │  │
│  └──────────────────┘  └─────────────────────┘  └───────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  SERVICE BUS NAMESPACE                                           │   │
│  │  outbound-topic (sessions)   inbound-topic (sessions)            │   │
│  │  DLQ: transformation-failures  DLQ: delivery-failures            │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
          ▲   │                                          ▲   │
          │   ▼                                          │   ▼
┌─────────────────────┐                    ┌────────────────────────────┐
│  SOURCE SYSTEM      │                    │  TARGET SYSTEM             │
│  (e.g. On-Premise)  │                    │  (e.g. Cloud REST API)     │
│  Private Network    │                    │                            │
│  OPDG Tunnel        │                    │  Cursor or timestamp poll  │
│  SP + REST APIs     │                    │  REST API                  │
└─────────────────────┘                    └────────────────────────────┘
```

### Azure Services — Confirmed Roles

| Service | Role | Scope |
|---------|------|-------|
| **Logic Apps** | Poll orchestration, workflow sequencing, system connectors | Outbound + Inbound |
| **Azure Functions** | Enrichment, dedup checks, retention purge, DLQ drain | Shared |
| **Service Bus** | Message queuing, FIFO sessions, DLQ per failure type | Outbound + Inbound |
| **Table Storage** | All state management (6 logical tables) | Shared |
| **Blob Storage** | Singleton poll locks (one blob per direction) | Outbound + Inbound |
| **Key Vault** | All secrets — API keys, credentials, connection strings | Shared |
| **Integration Accounts** | XSLT maps, XSD schemas, B2B artifacts | Shared |
| **On-Premise Data Gateway** | Secure tunnel to on-premise systems | As required |
| **Application Insights** | Structured telemetry, KQL queries, alerts | Shared |
| **API Management** | Webhook facade, egress proxy, ops API | Shared |
| **App Configuration** | Pipeline stage config, adapter selection, thresholds | Shared |

**Design principle:** Neither the source system nor the target system is aware of the other. The middleware owns all transformation, sequencing, state, and auditability responsibilities.

---

## Section 3 — Polling Architecture Pattern

### Outbound: Timestamp-Based Change Tracking

The source system maintains a `LastModifiedTimestamp` column on business entity records. The integration layer stores the last successful poll timestamp and queries only for records modified since that point.

```
Poll query logic:
WHERE LastModifiedTimestamp > @LastSuccessfulPollTimestamp

State stored in Table Storage:
PartitionKey: OUTBOUND
RowKey: {SOURCE_SYSTEM}_POLL_STATE
Fields: LastSuccessfulPollTimestamp, LastPollRunId, ETag
```

**Timestamp update rule:** Only advance the timestamp on full successful batch enqueue. Never advance on partial success or failure.

### Inbound: Cursor-Based Polling

The target system assigns a monotonically increasing numeric system ID to every update record. The integration layer submits the last processed system ID and receives all records with a greater ID.

```
API call: GET /updates?afterSystemId={CommittedCursor}
Returns: ≤ MaxRecordsPerCall records (configurable cap)

Cursor state stored in Table Storage:
PartitionKey: INBOUND
RowKey: {TARGET_SYSTEM}_CURSOR
Fields:
  CommittedCursor  = TrueCursor - SafetyOverlapCount (N)
  TrueCursor       = MAX(systemId) from last successful poll
  SafetyOverlapCount = configurable (default: 50)
```

### Fixed-Count Rollback (N) — Late-Arriving Record Protection

The `CommittedCursor` is set to `TrueCursor - N` rather than `TrueCursor` to protect against late-arriving records caused by concurrent transactions on the target system that commit after the cursor has advanced.

**Why fixed-count, not percentage:**

```
Percentage rollback (ANTI-PATTERN):
Month 1:  TrueCursor = 1,000    → rollback to 850    → 150 re-checked
Month 6:  TrueCursor = 50,000   → rollback to 42,500 → 7,500 re-checked ❌
Month 12: TrueCursor = 200,000  → rollback to 170,000 → 30,000 re-checked ❌

Fixed-count rollback (N=50):
Month 1:  TrueCursor = 1,000    → rollback to 950    → 50 re-checked ✅
Month 6:  TrueCursor = 50,000   → rollback to 49,950 → 50 re-checked ✅
Month 12: TrueCursor = 200,000  → rollback to 199,950 → 50 re-checked ✅
```

N should be calibrated to the number of records that can be "in-flight" (started but not yet committed) on the target system at any moment. Default N=50 is conservative and suitable for most implementations.

### Burst Handling and 1000-Record Cap

When a hard per-call record cap is imposed by the target API:

- Processing naturally lags by one or more cycles during burst
- No data loss occurs — the cursor only advances to the highest returned ID
- Next cycle picks up the remainder automatically (self-healing)
- **Alert threshold:** emit a warning metric when returned count ≥ 95% of cap for 3 or more consecutive cycles — this signals sustained ingestion lag

### Polling vs Event-Driven — Design Rationale

Polling was chosen over event-driven (webhook/push) for the following reasons:

| Factor | Polling | Event-Driven |
|--------|---------|--------------|
| Source system capability | Timestamp column sufficient | Requires webhook support |
| Integration layer control | Full — integration owns the schedule | Partial — depends on source push reliability |
| Retry on missed events | Inherent — next poll catches up | Complex — requires event replay |
| Infrastructure complexity | Lower | Higher (APIM webhook + event routing) |
| Latency | Near real-time (5 min) | Real-time |

If the target system adds push/webhook support in future, APIM Option 1 (webhook facade) is pre-positioned to activate without architectural change. See Section 14.

---

## Section 4 — Singleton Execution Pattern (Blob Lease Lock)

### Purpose

Prevents two poll executions (for the same direction) from running simultaneously. This is the outermost concurrency control — it eliminates the primary race condition before any other defence layer is reached.

### Pattern

```
On poll cycle start:
  1. Attempt to acquire exclusive lease on a designated Blob
     → Lease duration: 60 seconds
     → If lease unavailable (HTTP 409): another poll is running
       → Log warning: "Poll skipped — prior execution still running"
       → EXIT immediately
     → If lease acquired: proceed with poll

  2. During poll execution:
     → Renew lease every 30 seconds (before 60s expiry)
     → Renewal keeps the lock alive for long-running polls

  3. On poll completion (success or failure):
     → Release lease explicitly
     → Next timer fire can acquire freely

  4. On unexpected crash (no explicit release):
     → Lease expires automatically after 60 seconds
     → No deadlock — no manual intervention required
```

### Blob Naming Convention

```
locks/{direction}-poll-lock.txt

Examples:
  locks/outbound-poll-lock.txt
  locks/inbound-poll-lock.txt
```

**Critical:** Outbound and inbound use **separate blob files**. They must never share a lock — they are independent processes and must not block each other.

### Blob Metadata (Diagnostics)

Write the following to blob content on acquisition:

```json
{
  "acquiredBy":  "PollRun-{guid}",
  "acquiredAt":  "{datetime}",
  "processType": "OUTBOUND | INBOUND"
}
```

This provides operational visibility into which execution holds the lock at any moment.

### Why Blob Lease Over Other Mechanisms

| Mechanism | Suitable? | Reason |
|-----------|-----------|--------|
| Azure Blob Lease | ✅ Recommended | Native distributed lock, auto-expiry, no extra service |
| Azure SQL with row lock | ⚠️ Possible | Requires SQL instance, connection management overhead |
| Redis SETNX | ⚠️ Possible | Requires Redis instance, overkill at this scale |
| Logic Apps concurrency setting | ⚠️ Partial | Platform-level only, does not protect across restarts |
| Azure Durable Functions singleton | ⚠️ Possible | Valid alternative if Durable Functions already in use |

---

## Section 5 — State Management Pattern (Consolidated Table Storage)

### Why Azure Table Storage

At the typical polling-based integration scale (hundreds to low thousands of messages per hour):

| Criterion | Table Storage | Azure SQL | Cosmos DB | Redis |
|-----------|:---:|:---:|:---:|:---:|
| Read latency | <10ms ✅ | <5ms ✅ | <10ms ✅ | <1ms ✅✅ |
| Write latency | <15ms ✅ | <10ms ✅ | <15ms ✅ | <5ms ✅ |
| Schema flexibility | ✅ | ❌ migrations | ✅ | ✅ |
| Native ETag locking | ✅ | ⚠️ row version | ✅ | ⚠️ WATCH |
| Native TTL | ❌ manual | ⚠️ scheduled | ✅ | ✅ |
| Already in spec | ✅ | ❌ new service | ❌ new service | ❌ new service |
| Cost at 500 msg/hr | ~$1/month ✅ | ~$15–370/month | ~$24+/month | ~$16/month |
| Operational complexity | Low ✅ | Medium | High | Medium |

**Decision:** Table Storage is the correct choice at this scale. Re-evaluate at >10x volume growth.

### Six Logical Tables Pattern

One Storage Account, six tables with distinct logical responsibilities:

```
Storage Account: integration-state-{env}

TABLE 1: PollStateRegistry
  Purpose: Poll timestamps, cursor state, circuit breaker states
  Retention: Permanent (tiny, never purged)

TABLE 2: {Domain}CorrelationRegistry
  Purpose: CorrelationId per business entity per lifecycle version
  Retention: 30 days post-CANCELLED or COMPLETED

TABLE 3: {Domain}SequenceStateRegistry
  Purpose: Track multi-step inbound sequence completion
  Retention: 30 days post-completion

TABLE 4: OutboundIdempotencyRegistry
  Purpose: Track processed outbound business entity IDs
  Retention: 30 days (YearMonth partition purge)

TABLE 5: InboundProcessedIdRegistry
  Purpose: Track processed inbound target system IDs
  Retention: 30 days (YearMonth partition purge)

TABLE 6: ReplayAuditLog
  Purpose: Full audit trail of all DLQ replay actions
  Retention: 30 days (YearMonth partition purge)
```

### PartitionKey Design Principles

```
For idempotency and audit tables (Tables 4, 5, 6):
  PartitionKey = YearMonth (e.g., "202603")
  → All records for a given month are co-located
  → 30-day purge = single partition delete (O(1) operation)
  → No full-table scan required

For registry tables (Tables 2, 3):
  PartitionKey = BusinessEntityId (e.g., "SHP-1001")
  → All lifecycle versions for one entity are co-located
  → Single-partition query returns full entity history

For poll state and circuit breakers (Table 1):
  PartitionKey = logical process group (e.g., "OUTBOUND", "CIRCUIT_BREAKER")
  → Logical separation, not scale-based partitioning
```

### ETag Optimistic Locking

Every record that is read-then-written uses ETag-based optimistic concurrency:

```
Read entity      → capture ETag from response
Modify entity    → prepare update
Write entity     → submit with captured ETag
  → HTTP 200: write succeeded, entity updated
  → HTTP 412: another writer updated between read and write
              → retry or raise alert (depends on context)
```

**The ETag conflict on the cursor state is a critical anomaly alert** — it should never occur in normal operation if the Blob lease (Section 4) is functioning. An ETag conflict means the Blob lease silently failed. Treat as a P1 incident.

### 30-Day Retention via YearMonth Partition Purge

```
Daily Timer-triggered Azure Function:

1. Compute purge threshold:
   purgeMonth = current YearMonth - 30 days

2. Delete all entities in Tables 4, 5, 6:
   WHERE PartitionKey <= purgeMonth

3. Soft-purge Tables 2, 3:
   WHERE Status IN (CANCELLED, COMPLETED)
   AND LastUpdatedAt < 30 days ago

4. Log purge statistics to Application Insights
```

---

## Section 6 — Correlation ID Versioned Lifecycle Pattern

### Purpose

Every message that flows through the integration layer — in either direction — must be traceable to a single business entity across its entire lifecycle, including multiple lifecycle versions if the business entity ID is recycled.

### Format

```
{DOMAIN}-{BusinessEntityId}-v{LifecycleVersion}

Examples:
  SHIP-1001-v1    first lifecycle of shipment 1001
  SHIP-1001-v2    second lifecycle (after cancellation + ID recycled)
  ORDER-5543-v1   first lifecycle of order 5543
```

The `{DOMAIN}` prefix is a short uppercase identifier for the business domain (e.g., SHIP, ORDER, INV, PO). This makes CorrelationIds human-readable in logs and immediately identifies the business context.

### Generation Rules

```
First encounter of a BusinessEntityId:
  → Generate CorrelationId: {DOMAIN}-{Id}-v1
  → Insert into CorrelationRegistry (Table Storage)
  → Use HTTP 409 first-write-wins for concurrent generation safety
  → First writer's record persists; losers re-read and return the winner's ID

Subsequent encounters (ACTIVE version exists):
  → Look up CorrelationRegistry by BusinessEntityId
  → Return existing ACTIVE CorrelationId
  → No new generation

BusinessEntityId recycled (prior version is CANCELLED):
  → Detect CANCELLED status in CorrelationRegistry
  → Increment version: v1 → v2
  → Generate new CorrelationId: {DOMAIN}-{Id}-v2
  → Set PreviousVersion = v1 on new record
  → v1 record remains unchanged (permanent, immutable)
```

### Lifecycle States

```
              ┌────────────────┐
              │    (none)      │
              └───────┬────────┘
                      │ first encounter
                      ▼
              ┌────────────────┐
              │    ACTIVE      │◄── all messages for this lifecycle
              └───────┬────────┘
                      │
          ┌───────────┴──────────────┐
          │                          │
          ▼                          ▼
   Cancellation event          Terminal event
   (domain-specific)           (domain-specific)
          │                          │
          ▼                          ▼
  ┌───────────────┐          ┌───────────────┐
  │   CANCELLED   │          │   COMPLETED   │
  │   (retired)   │          │   (terminal)  │
  └───────────────┘          └───────────────┘
          │
          │ BusinessEntityId recycled
          │ NEW message arrives
          ▼
  ┌───────────────────────────────────┐
  │  New CorrelationId generated      │
  │  {DOMAIN}-{Id}-v2 ACTIVE          │
  │  PreviousVersion = v1             │
  └───────────────────────────────────┘
```

### Immutability Rules

```
1. A CANCELLED CorrelationId is NEVER reused
   → "Reused" means: new messages stamped with a retired ID
   → A new version (v2) is always issued for a recycled BusinessEntityId

2. A CANCELLED or COMPLETED status is permanent and immutable
   → Once set, status cannot be changed back to ACTIVE
   → Any attempt to do so is an anomaly — log and alert

3. PreviousVersion is set once (on version creation) and never changed
   → Provides an immutable audit chain across all lifecycle versions
```

### KQL Queryability Design

The CorrelationId format is designed to support two query patterns simultaneously:

```kusto
// Query by specific lifecycle (exact CorrelationId)
traces
| where customDimensions["CorrelationId"] == "SHIP-1001-v1"
| order by timestamp asc

// Query by BusinessEntityId across all lifecycles (prefix match)
traces
| where customDimensions["ShipmentId"] == "SHP-1001"
| order by timestamp asc
```

Both `CorrelationId` and `BusinessEntityId` must be emitted as custom dimensions on every telemetry event. See Section 15 for the full telemetry schema.

---

## Section 7 — Race Condition Prevention: Five Surfaces

Every concurrent operation in the integration layer exposes a race condition surface. Each surface has its own dedicated concurrency control mechanism. The layers are **defence-in-depth** — each layer assumes the layer above it can fail.

```
INBOUND / OUTBOUND MESSAGE ARRIVES
              │
              ▼
┌─────────────────────────────────┐
│  Layer 1: Blob Lease            │  ← eliminates 99.9% of races
│  (Section 4)                    │    prevents concurrent polls
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Layer 2: Service Bus Lock      │  ← prevents duplicate message
│  (Section 11)                   │    delivery to consumers
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Layer 3: Idempotency Gate      │  ← catches any duplicate
│  HTTP 409 (Surface 4)           │    that slips through
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Layer 4: CorrelationId Gate    │  ← ensures exactly one
│  HTTP 409 (Surface 3)           │    CorrelationId per entity
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Layer 5: ETag Cursor Write     │  ← atomic, consistent
│  (Surface 2)                    │    final state write
└─────────────────────────────────┘
```

### Surface 1 — Poll Execution Overlap

**Mechanism:** Azure Blob Lease (Section 4)
**Behaviour:** Concurrent poll attempt → skip cycle, log warning
**Fallback:** 60-second auto-expiry → no deadlock on crash

### Surface 2 — Cursor / Poll State Write

**Mechanism:** Table Storage ETag optimistic concurrency
**Behaviour:** Stale write rejected (HTTP 412) → log **critical alert**
**Role:** Secondary defence — should never trigger if Surface 1 is working. An ETag conflict here means the Blob lease has silently failed.

### Surface 3 — CorrelationId Generation

**Mechanism:** Table Storage HTTP 409 first-write-wins insert
**Behaviour:** Concurrent insert of same PartitionKey+RowKey → one wins, others get HTTP 409 → re-read winner's record → all return same CorrelationId
**Guarantee:** Exactly one CorrelationId generated per BusinessEntityId per lifecycle version, regardless of concurrency

### Surface 4 — Idempotency Registry Write

**Mechanism:** Table Storage HTTP 409 atomic insert gate
**Behaviour:** Duplicate detected → DROP silently → log and count as metric
**Covers:** Both outbound (source entity IDs) and inbound (target system IDs)

**Why HTTP 409 insert is better than read-then-check:**
A read-then-check pattern has a TOCTOU (Time-of-Check-Time-of-Use) race window. Two concurrent processors could both read "not found" and both proceed to process the same message. The insert-and-catch-conflict pattern is atomic at the storage level — no race window exists.

### Surface 5 — Service Bus Message Processing

**Mechanism:** Service Bus Message Lock (60 seconds, configurable) + Sessions per BusinessEntityId
**Behaviour:**
- Message lock prevents two consumers from receiving the same message simultaneously
- Session lock prevents two consumers from processing messages for the same BusinessEntityId simultaneously
- Consumer crash → lock expires → message redelivered automatically
- DeliveryCount incremented on each redelivery
- DeliveryCount reaches MaxDeliveryCount → auto dead-lettered

---

## Section 8 — Transformation Pipeline Pattern (4 Stages)

### Pipeline Structure

```
INPUT (source system XML/payload)
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  STAGE 1: SCHEMA VALIDATION                             │
│  Service: Integration Account (XSD)                     │
│  Validate incoming payload against source XSD           │
│  Failure: immediate → transformation DLQ                │
│  No retry on validation failure (data error)            │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│  STAGE 2: STRUCTURAL MAPPING                            │
│  Service: Integration Account (XSLT)                    │
│  Pure field-to-field schema transformation              │
│  Deterministic, stateless, no external dependencies     │
│  Map selected by: message type + direction              │
│  Failure: → transformation DLQ                         │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│  STAGE 3: ENRICHMENT (injectable)                       │
│  Service: Azure Function (config-driven)                │
│  Default: pass-through (no-op) when disabled            │
│  When enabled: lookups, business rules, external calls  │
│  Activated by config change only (zero pipeline change) │
│  Failure: → transformation DLQ (not delivery DLQ)      │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│  STAGE 4: OUTPUT VALIDATION                             │
│  Service: Integration Account or Azure Function (XSD)   │
│  Validate transformed payload against target XSD        │
│  Catches enrichment errors before delivery attempt      │
│  Failure: → transformation DLQ with before+after logged │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
OUTPUT (target system XML/payload)
→ Enqueue to Service Bus
```

### Why Transformation Failures Route to a Separate DLQ

Transformation failures are **data errors or code errors** — they cannot be resolved by retrying. The payload will fail in the same way on every attempt until a human fixes the schema, the XSLT, or the enrichment logic.

Delivery failures are **infrastructure errors** — the payload is valid, but the target system is temporarily unavailable. Retry is appropriate.

Mixing these in a single DLQ makes remediation ambiguous. Separate queues enable separate remediation workflows:
- Transformation DLQ → developer investigation → code/schema fix → manual replay
- Delivery DLQ → infrastructure investigation → auto-drain when circuit closes

### Code Injection Mechanism

Enrichment logic is injected via Azure App Configuration, not code changes:

```json
"TransformationPipeline": {
  "Outbound": {
    "MessageType_NEW": {
      "Stage1_SchemaValidation":  { "enabled": true,  "schema": "source-v1.xsd" },
      "Stage2_StructuralMapping": { "enabled": true,  "map": "source-to-target.xslt" },
      "Stage3_Enrichment":        { "enabled": false, "functionEndpoint": null },
      "Stage4_OutputValidation":  { "enabled": true,  "schema": "target-v1.xsd" }
    }
  }
}
```

To inject new enrichment logic:
1. Deploy new Azure Function with enrichment implementation
2. Set `Stage3_Enrichment.enabled = true`
3. Set `Stage3_Enrichment.functionEndpoint = {function URL}`
4. **No changes to pipeline orchestration code required**

---

## Section 9 — ERP Connector Abstraction Pattern (Adapter)

### Purpose

The processing pipeline must never be coupled to how it communicates with the source system. The connector method (stored procedure vs REST API) is an implementation detail, not an architectural concern.

### Pattern

```
Interface: ISourceSystemConnector

  ReadEntities(lastPollTimestamp) → EntityPayload[]
  WriteUpdate(payload)            → WriteResult
  WriteStatus(payload)            → WriteResult
  ... (one method per write operation type)

Implementations:

StoredProcedureAdapter          RestApiAdapter
  Executes named SPs              Calls REST endpoints
  SQL Auth via Key Vault          Auth via Key Vault
  Via OPDG tunnel                 Via OPDG or direct HTTPS
```

### Configuration-Driven Adapter Selection

```json
"SourceSystemConnector": {
  "ActiveAdapter": "StoredProcedure",
  "StoredProcedure": {
    "connectionString": "@KeyVault:erp-db-connection",
    "schema": "dbo"
  },
  "RestApi": {
    "baseUrl": "https://erp.internal/api/v2",
    "credentialsSecret": "@KeyVault:erp-api-credentials"
  }
}
```

**Switching adapters** = change `ActiveAdapter` value in App Configuration. No code change, no redeployment.

### Design Principles

- Both adapters implement the same interface and are independently deployable
- Both adapters retrieve credentials from Key Vault at runtime via Managed Identity
- Adapter selection is environment-aware — different environments may use different adapters
- Neither adapter leaks implementation details into the pipeline logic

---

## Section 10 — Batch Poll → Fan-Out Pattern

### Two-Phase Design

```
PHASE 1: POLL ORCHESTRATOR (Logic App)
─────────────────────────────────────────────────────────────────
  Timer fires → acquire lock → query source system →
  classify & filter batch → deduplicate →
  resolve/generate CorrelationIds → run transformation pipeline →
  publish each record as individual Service Bus message →
  advance poll state → release lock

  Poll phase is COMPLETE once all records are enqueued.
  Poll state advancement is DECOUPLED from delivery confirmation.

PHASE 2: CONSUMER WORKERS (Logic App / Azure Function)
─────────────────────────────────────────────────────────────────
  Each Service Bus message = one business entity record
  Workers process concurrently (across sessions)
  Within each session: strict FIFO
  Independent retry per message
  Independent DLQ per failure type
```

### Why Decouple Poll State from Delivery Confirmation

If poll state advancement waited for delivery confirmation:
- One failed delivery would prevent all subsequent records from being polled
- A slow target system would cause the polling window to drift
- A single bad record could block the entire integration indefinitely

**Service Bus is the durability guarantee.** Once a message is enqueued, it is safe. The poll state can advance — the message will be delivered eventually, or it will be dead-lettered for ops investigation. Neither outcome requires re-polling.

### Partial Batch Failure Handling

```
Scenario: 40 records polled, 38 succeed, 2 fail in consumer

Expected behaviour:
  → 38 records delivered successfully ✅
  → 2 records enter Service Bus retry cycle
  → Poll state has already advanced past this batch ✅
  → Next poll cycle returns NEW records only ✅
  → The 2 failing records are retried independently
    until they succeed or are dead-lettered
  → No re-polling of the 38 already-successful records ✅
```

---

## Section 11 — Service Bus Session Ordering Pattern

### The Problem with Standard Competing Consumers

When multiple workers consume from the same queue concurrently, message delivery order is not guaranteed. For business processes with a required sequence of steps, this causes write failures on the target system when a later step arrives before an earlier prerequisite step.

### Session Pattern

```
Service Bus Sessions:
  SessionId = BusinessEntityId (e.g., entity primary key)

  → All messages for one BusinessEntityId are locked to ONE session consumer
  → Only ONE worker processes messages for a given entity at any time
  → Messages within a session are delivered in FIFO order (enqueue order)
  → Different entities (different sessions) are processed concurrently

Result:
  Entity A: Worker 1 processes STEP-1 → STEP-2 → STEP-3 (sequential) ✅
  Entity B: Worker 2 processes STEP-1 → STEP-2           (concurrent) ✅
  Entity C: Worker 3 processes STEP-1                    (concurrent) ✅
```

### Sequence Violation Strategies

When a message arrives out of sequence (prerequisite not yet met):

#### Strategy A — Fail-Fast (DLQ Immediately)
```
Prerequisite not met → dead-letter immediately → ops alert
Best for: systems where out-of-sequence is always a critical data error
Ops burden: HIGH — every violation requires human intervention
```

#### Strategy B — Requeue with Delay (Self-Healing) ⭐ Recommended default
```
Prerequisite not met → abandon to Service Bus session queue
→ Redelivered after exponential delay:
   Attempt 1: 2-minute delay
   Attempt 2: 4-minute delay
   Attempt 3: 8-minute delay
   Attempt 4+: 10-minute delay (capped)
   Attempt 10: Strategy A backstop → DLQ + alert

Best for: polling-based systems where arrival order is slightly unpredictable
Ops burden: LOW — self-heals for transient violations
```

#### Strategy C — Sequence Buffer (Guaranteed Eventual Delivery)
```
Prerequisite not met → store in SequenceBuffer table →
wait for prerequisite → replay from buffer when met

Best for: systems with frequent or unpredictable out-of-order arrivals
Ops burden: MINIMAL
Implementation complexity: HIGH
Activation: upgrade path from Strategy B — buffer table schema pre-defined
```

**Recommendation:** Implement Strategy B with Strategy A as backstop. Pre-define the SequenceBuffer table schema for Strategy C as a future upgrade path. Do not implement Strategy C unless operational data confirms frequent out-of-order arrivals.

---

## Section 12 — Error Handling Topology Pattern

### Service Bus Topic Structure

```
Service Bus Namespace: integration-{env}

Topic: {domain}-outbound
  Subscription: outbound-processor (sessions: ENABLED)
    Retry: exponential (1s → 2s → 4s → 8s → 16s, max 5 before DLQ)
    DLQ: transformation-failures
    DLQ: delivery-failures

Topic: {domain}-inbound
  Subscription: inbound-processor (sessions: ENABLED)
    Retry: exponential (1s → 2s → 4s → 8s → 16s, max 5 before DLQ)
    Sequence requeue: max 10 attempts before Strategy A backstop
    DLQ: transformation-failures
    DLQ: delivery-failures

Topic: dlq-alerts
  Subscription: ops-notifications
    → Email + Teams alert on any DLQ arrival
```

### Four Independent Circuit Breakers

```
CB-1: {DOMAIN}-OUTBOUND-DELIVERY
  Monitors: target system API delivery
  Trigger:  ≥5 failures in 10 minutes
  Effect:   pause outbound consumer
  Other processes: unaffected

CB-2: {DOMAIN}-OUTBOUND-SOURCE-READ
  Monitors: source system poll queries
  Trigger:  ≥3 failures in 10 minutes
  Effect:   pause outbound poll phase

CB-3: {DOMAIN}-INBOUND-DELIVERY
  Monitors: source system write operations
  Effect:   pause inbound consumer

CB-4: {DOMAIN}-INBOUND-TARGET-READ
  Monitors: target system poll API
  Effect:   pause inbound poll phase
```

**Why four independent breakers, not one global breaker:**

A global breaker means a target system outage stops inbound delivery to the source system — even though the source system is perfectly healthy and waiting for updates. Independent breakers ensure that a failure in one direction never causes collateral damage in the other direction.

### Circuit Breaker State Machine

```
CLOSED ──── threshold exceeded ──► OPEN
  ▲                                  │
  │                                  │ cool-down expires
  │                                  ▼
  └──── all probes succeed ────  HALF-OPEN
                                  (1 test request per cycle)
```

State stored in `PollStateRegistry` table — no additional service required.

### Two-Tier DLQ Replay

```
Tier 1 — AUTO replay (delivery failures only)
  Trigger: circuit breaker transitions OPEN → CLOSED
  Action:  drain delivery-failures DLQ automatically
  Limit:   configurable max batch (default: 100 messages)
  Audit:   ReplayAuditLog entry (replayedBy = "AUTO-CB")

Tier 2 — OPS-TRIGGERED replay (transformation failures + overflow)
  Endpoint: POST /ops/dlq/replay (APIM-secured)
  Auth:     Azure AD (ops team only)
  Scope:    selective by messageId or CorrelationId
  Rule:     transformation failures NEVER auto-replayed
            (code/schema fix must be deployed first)
  Audit:    ReplayAuditLog entry (replayedBy = caller identity)

Tier 3 — EMERGENCY (Azure Portal / Service Bus Explorer)
  Use:      break-glass only
  Audit:    mandatory post-incident ReplayAuditLog entry
```

---

## Section 13 — Security Pattern

### Core Principle: Zero Credentials in Code or Config

No credential — API key, password, connection string, or certificate — may be stored in application code, configuration files, environment variables, or Logic App definitions. All credentials are stored in Azure Key Vault and retrieved at runtime via Managed Identity.

### Pattern

```
Logic App / Azure Function
  → Assigned System-Managed Identity
  → Identity granted Key Vault Secrets User role
  → Secret referenced at runtime (not at deploy time)
  → Secret cached in memory: configurable TTL (default: 5 minutes)
  → On HTTP 401 received from target system:
       → Invalidate cached secret
       → Re-fetch from Key Vault
       → Retry request once
       → Second 401: route to delivery-failures DLQ + alert
```

### Per-System Authentication Methods

| System Type | Recommended Auth Method | Key Vault Secret Type |
|-------------|------------------------|----------------------|
| REST API (3rd party) | API Key (request header) | Secret string |
| REST API (source system) | Basic Auth (Base64) | Secret string |
| Database | SQL Auth / Windows Auth | Connection string |
| On-Premise via OPDG | OPDG-managed credentials | OPDG config |

### Secret Rotation

Secret rotation is zero-downtime by design:
- New secret version published to Key Vault
- Cached version expires within TTL window (≤5 minutes)
- Next cache miss fetches new version automatically
- No redeployment required

---

## Section 14 — APIM Placement Patterns

Three distinct placement options are relevant to this integration pattern:

### Option 1 — Inbound Webhook Facade (Future-Proofing)

```
Current state:  Integration layer polls target system
Future state:   Target system pushes updates via webhook

APIM as:        Secure public HTTPS endpoint
                → Auth: API key or OAuth validation at gateway
                → IP whitelist: target system IP ranges only
                → Routes push payload to Logic App trigger
                → Decouples Logic App URL from external exposure

Activation:     Config change only — no architectural change
Pre-position:   Create APIM API with stubbed policy now
                → zero cost until activated
```

### Option 2 — Egress Proxy for External API Calls

```
Integration layer → APIM → External REST API

APIM provides:
  → Centralised API key management (key not in Logic App)
  → Rate limiting (respects external API quotas)
  → URL abstraction (endpoint change = APIM config only)
  → Request/response logging to App Insights
  → Native backend circuit breaker policy
```

### Option 4 — Internal Ops API Facade

```
Ops tools → APIM → Logic App HTTP triggers / Azure Functions

Exposes:
  POST /ops/dlq/replay        ← Tier 2 DLQ replay
  POST /ops/circuit/reset     ← manual circuit breaker reset
  GET  /ops/health            ← integration health status
  POST /ops/poll/trigger      ← manual poll trigger (emergency)

APIM enforces:
  → Azure AD authentication (ops team only)
  → Rate limiting (prevent accidental bulk replay)
  → Full audit logging of all ops actions
```

**Note:** Option 3 (ERP REST API facade) is conditional — include if the source system has connection limits or if multiple consumers need governed access to the source REST API.

---

## Section 15 — Observability Pattern

### Structured Telemetry Schema

Every message event — at every stage — emits the following fields to Application Insights as custom dimensions:

```
MANDATORY FIELDS (all events):
  CorrelationId      string    e.g., "SHIP-1001-v1"
  BusinessEntityId   string    e.g., "SHP-1001"
  MessageType        string    e.g., "TENDERED"
  ProcessType        string    OUTBOUND | INBOUND
  Stage              string    POLLED | VALIDATED | TRANSFORMED |
                               ENQUEUED | DELIVERED | SEQUENCE-DEFERRED |
                               FAILED | DLQ
  SourceSystem       string    e.g., "ERP"
  TargetSystem       string    e.g., "3RDPARTY"
  Timestamp          datetime
  DurationMs         int
  PollRunId          string    e.g., "PollRun-{guid}"

CONDITIONAL FIELDS:
  SequenceStep       int       inbound only (1–N)
  RetryAttempt       int       on retry events
  ErrorCode          string    on failure events
  ErrorMessage       string    on failure events
  AdapterUsed        string    StoredProcedure | RestApi
  PayloadBefore      string    pre-transformation XML (on transform events)
  PayloadAfter       string    post-transformation XML (on transform events)
```

### Standard KQL Query Catalogue

```kusto
-- All activity for one business entity (all lifecycles)
traces
| where customDimensions["BusinessEntityId"] == "{id}"
| order by timestamp asc

-- Specific lifecycle
traces
| where customDimensions["CorrelationId"] == "{correlationId}"
| order by timestamp asc

-- DLQ arrival rate by failure type
customEvents
| where name == "MessageDeadLettered"
| summarize count() by
    bin(timestamp, 15m),
    tostring(customDimensions["FailureType"])
| render timechart

-- Poll cap proximity alert
customMetrics
| where name == "InboundPollRecordCount"
| where value >= 950
| summarize hits = count() by bin(timestamp, 1h)
| where hits >= 3

-- Circuit breaker state changes
customEvents
| where name == "CircuitBreakerStateChanged"
| project timestamp,
    breaker = tostring(customDimensions["BreakerId"]),
    fromState = tostring(customDimensions["FromState"]),
    toState   = tostring(customDimensions["ToState"])
| order by timestamp desc

-- Sequence violation frequency
customEvents
| where name == "SequenceViolationDetected"
| summarize violations = count()
    by BusinessEntityId = tostring(customDimensions["BusinessEntityId"]),
       bin(timestamp, 1h)
| order by violations desc

-- End-to-end latency by message type
traces
| where customDimensions["Stage"] == "DELIVERED"
| summarize
    avg_ms = avg(toint(customDimensions["DurationMs"])),
    p95_ms = percentile(toint(customDimensions["DurationMs"]), 95),
    p99_ms = percentile(toint(customDimensions["DurationMs"]), 99)
    by tostring(customDimensions["MessageType"]),
       tostring(customDimensions["ProcessType"])
```

---

## Section 16 — Anti-Patterns Catalogue

These are patterns that were explicitly considered and rejected during the design process. Document the reason for rejection so future implementors do not re-litigate these decisions.

| Anti-Pattern | Why It Fails | Correct Pattern |
|-------------|-------------|-----------------|
| Percentage-based cursor rollback | Rollback window grows unboundedly as IDs increase | Fixed-count rollback (N=50) — Section 3 |
| Global circuit breaker | Target outage stops inbound delivery unnecessarily | Four independent per-direction, per-domain breakers — Section 12 |
| Single DLQ for all failure types | Transformation and delivery failures need different remediation | Separate DLQs: transformation-failures + delivery-failures — Section 12 |
| Auto-replay of transformation failures | Code/schema bug will fail again — replay loops | Transformation DLQ: ops-triggered only after fix deployed — Section 12 |
| Polling without singleton lock | Concurrent polls produce duplicate messages and cursor corruption | Blob Lease singleton — Section 4 |
| Cursor advancement before processing completes | Crash after advance but before process → records silently skipped | Advance cursor only on full successful enqueue — Section 3 |
| CorrelationId reuse after cancellation | Audit trail is contaminated; retired lifecycle's history is polluted | Version increment on recycled BusinessEntityId — Section 6 |
| Read-then-check for idempotency | TOCTOU race window allows duplicate processing | Insert-and-catch-409 atomic gate — Section 7 |
| Single shared lock blob for all directions | Outbound lock blocks inbound unnecessarily | Separate lock blob per direction — Section 4 |
| Poll state advancement after delivery confirmation | One slow/failed delivery blocks all subsequent polling | Decouple poll state from delivery via Service Bus durability — Section 10 |
| Cosmos DB or SQL at <1000 msg/hr | Over-engineered, high cost, operational complexity without benefit | Azure Table Storage at this scale — Section 5 |

---

## Changelog

| Version | Date | Change | Author |
|---------|------|--------|--------|
| 1.0 | 2026-03-17 | Initial version — shipment/logistics implementation | Integration Architecture Team |

## Proposed Amendments

*No proposed amendments at v1.0.*
