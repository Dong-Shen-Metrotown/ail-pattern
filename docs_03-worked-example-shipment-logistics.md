# Worked Example — ERP Shipment / Logistics Integration

**Project Name:** ERP Shipment & Logistics Integration
**Version:** 1.0
**Date:** 2026-03-17
**Authors:** _{Integration Architecture Team}_
**Source System:** On-Premise ERP (private network, behind firewall)
**Target System:** 3rd-Party Cloud Logistics Platform (REST API)
**Integration Purpose:** Bidirectional shipment data exchange for procurement operations
**Document Status:** DESIGN-COMPLETE (pre-implementation)

> **How to read this document:**
> This is Document 2 (Implementation Template) fully completed for the shipment/logistics integration project.
> It is frozen at v1.0 as a reference example for future implementors.
>
> Three annotation types appear throughout:
> - 🔒 **FIXED INFRASTRUCTURE** — identical across all implementations
> - ⚙️ **CONFIGURED** — values set for this implementation
> - 🎨 **DOMAIN-SPECIFIC** — designed for shipment/logistics

---

## Phase 1 — Discovery Answers

### 1.1 Source System Characteristics

> 🎨 **DOMAIN-SPECIFIC**

| Field | Answer |
|-------|--------|
| System name | On-Premise ERP (vendor name redacted) |
| System type | ERP |
| Deployment model | On-premise |
| Network location | Private network, behind corporate firewall |
| REST APIs available | Yes |
| Stored procedures available | Yes |
| Direct database access | Yes (SQL Server) |
| REST API auth | Basic Authentication (Base64 encoded credentials) |
| Database auth | SQL Authentication |
| Special requirements | Requires On-Premise Data Gateway for Azure connectivity |

---

### 1.2 Target System Characteristics

> 🎨 **DOMAIN-SPECIFIC**

| Field | Answer |
|-------|--------|
| System name | 3rd-Party Logistics Cloud Platform |
| System type | Cloud REST API (SaaS logistics) |
| Deployment model | Cloud, public HTTPS |
| API base URL | _{redacted — stored in Key Vault and APIM}_ |
| Auth method | API Key in request header |
| Key rotation frequency | On-demand (vendor-managed) |
| Push/webhook support | Not available — polling required |
| Polling API contract | Cursor-based: `GET /shipment-updates?afterSystemId={id}` |
| Max records per call | 1000 (hard API cap) |
| System IDs | Numeric, monotonically increasing integers |

---

### 1.3 Message Volume & Frequency

> ⚙️ **CONFIGURED**

| Field | Value |
|-------|-------|
| Average messages/hour | ~200 |
| Peak messages/hour | ~500 |
| Peak duration | Business hours (8am–6pm) |
| Outbound poll interval | 5 minutes |
| Inbound poll interval | 5 minutes |
| Acceptable end-to-end latency | Near real-time (~10 minutes maximum) |

---

### 1.4 Message Format & Transformation

> 🎨 **DOMAIN-SPECIFIC**

| Field | Answer |
|-------|--------|
| Source system format | XML |
| Target system format | XML (different schema) |
| Schemas documented | Yes — ERP schema v2, 3rd-party schema v1 |
| Transformation type | Both structural and data-driven enrichment anticipated |
| Stage 3 enrichment needed now | No — pre-positioned for future injection |

---

### 1.5 Business Entity & Identity

> 🎨 **DOMAIN-SPECIFIC**

| Field | Answer |
|-------|--------|
| Business entity name | Shipment |
| Business entity ID field | `ShipmentId` |
| Format | Alphanumeric, e.g., `SHP-1001` |
| Assigned by | ERP (source system) |
| Can ID be recycled | **Yes** — ERP ShipmentIds can be recycled after cancellation |
| Recycling conditions | Shipment must be in CANCELLED status before ID is reused |
| Recycling frequency | Rare, but operationally confirmed possible |

---

### 1.6 Status & State Classification

> 🎨 **DOMAIN-SPECIFIC**

All ERP status values confirmed with ERP team:

| Status Value | Direction | Notes |
|-------------|-----------|-------|
| NEW | OUTBOUND | First creation of shipment in ERP |
| UPDATED | OUTBOUND | Any field change (weight, destination, due date) |
| TENDERED | OUTBOUND | Shipment submitted to logistics provider |
| CANCELLED | OUTBOUND | Shipment cancelled — before invoiced |
| BOOKED-APPOINTMENT | INBOUND | Written by integration from 3rd-party response |
| DELIVERED | INBOUND | Written by integration from 3rd-party response |
| INVOICED | INBOUND | Written by integration from 3rd-party response |
| CLOSED | TERMINAL | ERP-internal final state post-invoicing |

**Outbound filter rule:** BOOKED-APPOINTMENT, DELIVERED, INVOICED, and CLOSED must be explicitly skipped in the outbound poll classifier. These statuses carry a `LastModifiedTimestamp` and will appear in poll results — but must never be re-submitted to the 3rd party.

---

### 1.7 Inbound Process Sequence

> 🎨 **DOMAIN-SPECIFIC**

Sequence required: **Yes**. ERP enforces a predefined business entity process sequence.

| Step | Message Type | Prerequisite |
|------|-------------|-------------|
| 1 | TENDERED (acknowledgement) | Shipment exists in ERP (outbound NEW confirmed) |
| 2 | COST-ESTIMATED | Step 1 complete |
| 3 | PICKUP-APPOINTMENT | Step 2 complete |
| 4 | DELIVERED | Step 3 complete |
| 5 | INVOICED | Step 4 complete |
| 6 | CANCELLED (abort path) | Valid at any point before Step 5 |

Sequence violation strategy: **Strategy B (requeue with delay) + Strategy A (DLQ backstop)**

Rationale: Polling-based architecture with N=50 cursor overlap means slight out-of-order arrivals are a natural and expected occurrence. Self-healing is preferable to mandatory human intervention for transient violations. Persistent violations (10+ attempts) escalate to ops automatically.

---

### 1.8 Error Handling

> ⚙️ **CONFIGURED**

| Setting | Value |
|---------|-------|
| Max retry attempts | 5 (before DLQ) |
| Retry delay schedule | Exponential: 1s → 2s → 4s → 8s → 16s |
| Circuit breaker scope | 4 independent (per-direction, per-failure-domain) |
| CB failure threshold (delivery) | 5 failures per 10-minute window |
| CB failure threshold (poll) | 3 failures per 10-minute window |
| CB cool-down period | 15 minutes |

---

### 1.9 Retention & Compliance

> ⚙️ **CONFIGURED**

| Record Type | Retention |
|-------------|-----------|
| Idempotency records | 30 days |
| CorrelationId records | 30 days post-CANCELLED or COMPLETED |
| Sequence state records | 30 days post-COMPLETED |
| Replay audit log | 30 days |
| Poll state (Table 1) | Permanent |
| Extended compliance requirement | None identified |

---

### 1.10 Observability & Operations

> ⚙️ **CONFIGURED**

| Setting | Value |
|---------|-------|
| Alert channels | Email (ops team) + Microsoft Teams (integration channel) |
| DLQ replay required | Yes |
| Replay audience | Operations team (not developers for routine operations) |
| APIM required | Yes — Options 1, 2, and 4 |

---

## Phase 2 — Design Decisions

> 🔒 **FIXED INFRASTRUCTURE** — decisions 1–18 are established patterns. Domain skin decisions (CorrelationId format, status enumeration, sequence) are in Phase 3.

| # | Decision | Selected Option | Justification |
|---|----------|-----------------|---------------|
| 1 | Polling mechanism (outbound) | Timestamp-based (`LastModifiedTimestamp`) | ERP maintains timestamp on all shipment records — standard, low-complexity change detection |
| 2 | Polling mechanism (inbound) | Cursor-based (`afterSystemId`) | 3rd-party API contract — cursor is the only available mechanism |
| 3 | Cursor rollback strategy | Fixed-count, N=50 | Predictable, bounded overlap regardless of ID magnitude growth over time |
| 4 | Singleton lock | Azure Blob Lease (60s, auto-renewing) | Native Azure, auto-expiry crash safety, zero extra services |
| 5 | State storage backend | Azure Table Storage (consolidated, 6 tables) | Sufficient performance at 500/hr peak, lowest operational complexity, lowest cost |
| 6 | CorrelationId format | `SHIP-{ShipmentId}-v{N}` | Human-readable, shipment-traceable, lifecycle-versioned |
| 7 | Recycled ID handling | Version increment (v1 → v2) with PreviousVersion back-link | Preserves cancellation audit trail while allowing new lifecycle |
| 8 | Idempotency gate | Table Storage HTTP 409 atomic insert | Race-condition-safe, no TOCTOU window, no additional service |
| 9 | Transformation pipeline | 4-stage (validate → map → enrich → validate) | Structured failure isolation, injectable enrichment without pipeline code changes |
| 10 | Enrichment injection | Config-driven Azure Function endpoint | Zero pipeline code change when future enrichment is added |
| 11 | ERP connector model | Adapter pattern (IErpConnector interface) | Decouples pipeline from connectivity method entirely |
| 12 | Active adapter | Config-driven (StoredProcedure default, RestApi available) | Implementation flexibility, environment-specific selection |
| 13 | Processing model | Batch poll → fan-out to Service Bus | Decouples poll state from delivery confirmation, per-message retry |
| 14 | Service Bus sessions | Enabled (SessionId = ERP ShipmentId) | ERP enforces required business sequence — sessions are mandatory |
| 15 | Sequence violation strategy | Strategy B (requeue + delay) + Strategy A backstop (DLQ at attempt 10) | Self-healing for transient violations; escalates persistent violations to ops |
| 16 | Circuit breaker scope | 4 independent (CB-1 through CB-4) | Target outage must not stop inbound; source outage must not stop outbound |
| 17 | DLQ replay strategy | Two-tier: auto (delivery) + ops-triggered (transformation) | Transformation failures need human fix before replay; delivery failures self-heal on circuit close |
| 18 | APIM options | Options 1 + 2 + 4 | Option 1: future webhook readiness; Option 2: egress governance; Option 4: ops tooling |

---

## Phase 3 — Domain-Specific Design

### 3.1 Business Entity & CorrelationId Design

> 🎨 **DOMAIN-SPECIFIC**

| Field | Value |
|-------|-------|
| Business entity name | Shipment |
| Business entity ID field | `ShipmentId` |
| Business entity ID format | Alphanumeric, e.g., `SHP-1001` |
| ID recyclable | Yes — after CANCELLED status |
| CorrelationId format | `SHIP-{ShipmentId}-v{N}` |
| CorrelationId example | `SHIP-1001-v1`, `SHIP-1001-v2` |
| Cancellation trigger | ERP status value = `CANCELLED` |
| Terminal state trigger | ERP status value = `CLOSED` |

**Domain-specific lifecycle rules:**

1. CorrelationId is generated on **first encounter** of a ShipmentId with ERP status `NEW`
2. ERP status `CANCELLED` permanently retires the current CorrelationId version — status is immutable once set
3. If a ShipmentId reappears with `NEW` status after a `CANCELLED` version exists, the next version is issued (`v1 → v2`) with `PreviousVersion = SHIP-{id}-v1`
4. ERP status `CLOSED` marks the CorrelationId as `COMPLETED` — no further messages are expected
5. A `CLOSED` shipment will still appear in ERP poll results (it carries `LastModifiedTimestamp`) — it must be detected and CorrelationId marked `COMPLETED`, then skipped from further outbound processing

---

### 3.2 Source System Status Enumeration

> 🎨 **DOMAIN-SPECIFIC**

| Status Value | Direction | Integration Action | CorrelationId Behaviour | Skip in Outbound Poll |
|-------------|-----------|-------------------|------------------------|-----------------------|
| NEW | OUTBOUND | Create shipment on 3rd-party platform via POST | Generate `SHIP-{id}-v1` ACTIVE | No |
| UPDATED | OUTBOUND | Update shipment on 3rd-party via PUT | Reuse existing ACTIVE version | No |
| TENDERED | OUTBOUND | Submit tender to 3rd-party | Reuse existing ACTIVE version | No |
| CANCELLED | OUTBOUND | Cancel shipment on 3rd-party | Reuse ACTIVE version, then mark CANCELLED | No |
| BOOKED-APPOINTMENT | INBOUND | Written to ERP by inbound process | Reuse existing ACTIVE version | **Yes** |
| DELIVERED | INBOUND | Written to ERP by inbound process | Reuse existing ACTIVE version | **Yes** |
| INVOICED | INBOUND | Written to ERP by inbound process | Reuse existing ACTIVE version | **Yes** |
| CLOSED | TERMINAL | No outbound action | Mark CorrelationId COMPLETED | **Yes** |

**Outbound filter rule:**
The outbound poll classifier must explicitly skip: `BOOKED-APPOINTMENT`, `DELIVERED`, `INVOICED`, `CLOSED`.
These statuses carry a `LastModifiedTimestamp` and will appear in poll results but must never trigger an outbound delivery.

---

### 3.3 Outbound Message Type Inventory

> 🎨 **DOMAIN-SPECIFIC**

| Message Type | Trigger Status | 3rd-Party API Method | Endpoint Pattern | XSLT Map Name | CorrelationId Action |
|-------------|---------------|---------------------|-----------------|--------------|---------------------|
| CREATE_SHIPMENT | NEW | POST | `/shipments` | `erp-new-to-3p-v1.xslt` | Generate v1 ACTIVE |
| UPDATE_SHIPMENT | UPDATED | PUT | `/shipments/{3pShipmentId}` | `erp-upd-to-3p-v1.xslt` | Reuse ACTIVE |
| TENDER_SHIPMENT | TENDERED | POST | `/shipments/{3pShipmentId}/tender` | `erp-tnd-to-3p-v1.xslt` | Reuse ACTIVE |
| CANCEL_SHIPMENT | CANCELLED | POST | `/shipments/{3pShipmentId}/cancel` | `erp-can-to-3p-v1.xslt` | Reuse ACTIVE → Mark CANCELLED |

---

### 3.4 Inbound Message Type Inventory

> 🎨 **DOMAIN-SPECIFIC**

| Message Type | 3rd-Party Response Indicator | ERP Write Target | XSLT Map Name | Sequence Step |
|-------------|------------------------------|-----------------|--------------|--------------|
| TENDERED_ACK | `messageType = "TENDERED"` | SP: `usp_WriteShipmentTendered` | `3p-tendered-to-erp-v1.xslt` | 1 |
| COST_ESTIMATED | `messageType = "COST_ESTIMATED"` | SP: `usp_WriteShipmentCost` | `3p-cost-to-erp-v1.xslt` | 2 |
| PICKUP_APPOINTMENT | `messageType = "PICKUP_APPOINTMENT"` | SP: `usp_WriteShipmentAppointment` | `3p-appt-to-erp-v1.xslt` | 3 |
| DELIVERED | `messageType = "DELIVERED"` | SP: `usp_WriteShipmentDelivery` | `3p-dlvr-to-erp-v1.xslt` | 4 |
| INVOICED | `messageType = "INVOICED"` | SP: `usp_WriteShipmentInvoice` | `3p-inv-to-erp-v1.xslt` | 5 |
| CANCELLED_ACK | `messageType = "CANCELLED"` | SP: `usp_WriteShipmentCancelled` | `3p-cancel-to-erp-v1.xslt` | Abort path |

---

### 3.5 Inbound Business Sequence Definition

> 🎨 **DOMAIN-SPECIFIC**

| Step | Message Type | Prerequisite | ERP Write Target | Notes |
|------|-------------|-------------|-----------------|-------|
| 1 | TENDERED_ACK | Shipment exists in ERP (outbound NEW was processed) | `usp_WriteShipmentTendered` | First inbound message for any shipment lifecycle |
| 2 | COST_ESTIMATED | Step 1 (TENDERED_ACK) complete | `usp_WriteShipmentCost` | ERP cannot post cost without tender confirmation |
| 3 | PICKUP_APPOINTMENT | Step 2 (COST_ESTIMATED) complete | `usp_WriteShipmentAppointment` | ERP cannot schedule pickup without cost approval |
| 4 | DELIVERED | Step 3 (PICKUP_APPOINTMENT) complete | `usp_WriteShipmentDelivery` | ERP cannot mark delivered without scheduled pickup |
| 5 | INVOICED | Step 4 (DELIVERED) complete | `usp_WriteShipmentInvoice` | ERP cannot attach invoice without delivery confirmation |
| — | CANCELLED_ACK | Valid at any step before Step 5 | `usp_WriteShipmentCancelled` | Abort path — not valid after INVOICED |

**Cancellation path:** Valid at any point before Step 5 (INVOICED). If INVOICED has been processed, the lifecycle proceeds to CLOSED — cancellation is no longer accepted.

**Terminal state:** ERP status `CLOSED` (ERP-internal, set after INVOICED confirmed). Triggers `CorrelationId → COMPLETED`.

**Sequence violation strategy:** Strategy B (requeue with exponential delay) + Strategy A backstop at attempt 10.

| Attempt | Requeue Delay |
|---------|--------------|
| 1 | 2 minutes |
| 2 | 4 minutes |
| 3 | 8 minutes |
| 4–10 | 10 minutes (capped) |
| 10 | DLQ + ops alert |

---

### 3.6 Table Storage Schema

> 🔒 **FIXED INFRASTRUCTURE** (pattern) + ⚙️ **CONFIGURED** (table names and domain fields)

**Storage Account:** `integrationstate{env}` (e.g., `integrationstateprd`)

| Logical Table | Physical Table Name |
|--------------|-------------------|
| PollStateRegistry | `PollStateRegistry` |
| CorrelationRegistry | `ShipmentCorrelationRegistry` |
| SequenceStateRegistry | `ShipmentSequenceStateRegistry` |
| OutboundIdempotencyRegistry | `OutboundIdempotencyRegistry` |
| InboundProcessedIdRegistry | `InboundProcessedIdRegistry` |
| ReplayAuditLog | `ReplayAuditLog` |

**ShipmentCorrelationRegistry schema:**

| Field | Type | Notes |
|-------|------|-------|
| PartitionKey | String | ERP ShipmentId (e.g., "SHP-1001") |
| RowKey | String | Lifecycle version (e.g., "v1", "v2") |
| CorrelationId | String | e.g., "SHIP-1001-v1" |
| Status | String | ACTIVE \| CANCELLED \| COMPLETED |
| CreatedAt | DateTime | |
| CancelledAt | DateTime? | Null until cancelled |
| CompletedAt | DateTime? | Null until completed |
| PreviousVersion | String? | e.g., "SHIP-1001-v1" on v2 record |
| FirstSeenMsgType | String | e.g., "NEW" |
| LastUpdatedAt | DateTime | |
| ETag | (system) | Optimistic concurrency |

**ShipmentSequenceStateRegistry schema:**

| Field | Type | Notes |
|-------|------|-------|
| PartitionKey | String | ERP ShipmentId |
| RowKey | String | CorrelationId (e.g., "SHIP-1001-v1") |
| TenderedAt | DateTime? | Step 1 completion timestamp |
| CostEstimatedAt | DateTime? | Step 2 completion timestamp |
| PickupAppointmentAt | DateTime? | Step 3 completion timestamp |
| DeliveredAt | DateTime? | Step 4 completion timestamp |
| InvoicedAt | DateTime? | Step 5 completion timestamp |
| CancelledAt | DateTime? | Abort path timestamp |
| CurrentStep | Int | 0–5 |
| LifecycleStatus | String | ACTIVE \| CANCELLED \| COMPLETED |
| ETag | (system) | Optimistic concurrency |

---

### 3.7 XSLT Map Inventory

> 🎨 **DOMAIN-SPECIFIC**

| Map Name | Direction | Source Schema | Target Schema | Stage |
|---------|-----------|--------------|--------------|-------|
| `erp-new-to-3p-v1.xslt` | OUTBOUND | `erp-shipment-v2.xsd` | `3p-shipment-create-v1.xsd` | 2 |
| `erp-upd-to-3p-v1.xslt` | OUTBOUND | `erp-shipment-v2.xsd` | `3p-shipment-update-v1.xsd` | 2 |
| `erp-tnd-to-3p-v1.xslt` | OUTBOUND | `erp-shipment-v2.xsd` | `3p-shipment-tender-v1.xsd` | 2 |
| `erp-can-to-3p-v1.xslt` | OUTBOUND | `erp-shipment-v2.xsd` | `3p-shipment-cancel-v1.xsd` | 2 |
| `3p-tendered-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |
| `3p-cost-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |
| `3p-appt-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |
| `3p-dlvr-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |
| `3p-inv-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |
| `3p-cancel-to-erp-v1.xslt` | INBOUND | `3p-update-response-v1.xsd` | `erp-inbound-v2.xsd` | 2 |

---

### 3.8 Transformation Pipeline Configuration

> ⚙️ **CONFIGURED**

| Message Type | Direction | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Enrichment Endpoint |
|-------------|-----------|---------|---------|---------|---------|---------------------|
| CREATE_SHIPMENT | OUT | enabled | enabled | **disabled** | enabled | null (pre-positioned) |
| UPDATE_SHIPMENT | OUT | enabled | enabled | **disabled** | enabled | null |
| TENDER_SHIPMENT | OUT | enabled | enabled | **disabled** | enabled | null |
| CANCEL_SHIPMENT | OUT | enabled | enabled | **disabled** | enabled | null |
| TENDERED_ACK | IN | enabled | enabled | **disabled** | enabled | null |
| COST_ESTIMATED | IN | enabled | enabled | **disabled** | enabled | null |
| PICKUP_APPOINTMENT | IN | enabled | enabled | **disabled** | enabled | null |
| DELIVERED | IN | enabled | enabled | **disabled** | enabled | null |
| INVOICED | IN | enabled | enabled | **disabled** | enabled | null |
| CANCELLED_ACK | IN | enabled | enabled | **disabled** | enabled | null |

_Stage 3 is disabled for all message types at launch. Endpoints are null. Injectable without pipeline code change when business enrichment requirements emerge._

---

### 3.9 Circuit Breaker Configuration

> ⚙️ **CONFIGURED**

| Breaker ID | Monitors | Failure Threshold | Window | Cool-Down | Effect |
|-----------|---------|------------------|--------|-----------|--------|
| CB-1-SHIPMENT-OUTBOUND-DELIVERY | 3rd-party API delivery calls | 5 failures | 10 min | 15 min | Pause outbound Service Bus consumer |
| CB-2-SHIPMENT-OUTBOUND-ERP-READ | ERP poll queries (SP/REST) | 3 failures | 10 min | 15 min | Pause outbound poll phase |
| CB-3-SHIPMENT-INBOUND-DELIVERY | ERP write calls (SP/REST) | 5 failures | 10 min | 15 min | Pause inbound Service Bus consumer |
| CB-4-SHIPMENT-INBOUND-3P-READ | 3rd-party poll API calls | 3 failures | 10 min | 15 min | Pause inbound poll phase |

All four breakers are fully independent. CB-1 opening does not affect CB-3 or CB-4. See Pattern Library Section 12.

---

### 3.10 Service Bus Topology

> ⚙️ **CONFIGURED**

| Component | Name | Notes |
|-----------|------|-------|
| Namespace | `integration-{env}` | Standard tier (sufficient at 500/hr) |
| Outbound topic | `shipment-outbound` | Partitioned |
| Outbound subscription | `outbound-processor` | Sessions: **enabled**, SessionId = ShipmentId |
| Outbound transformation DLQ | `shipment-outbound/transformation-failures` | |
| Outbound delivery DLQ | `shipment-outbound/delivery-failures` | |
| Inbound topic | `shipment-inbound` | Partitioned |
| Inbound subscription | `inbound-processor` | Sessions: **enabled**, SessionId = ShipmentId |
| Inbound transformation DLQ | `shipment-inbound/transformation-failures` | |
| Inbound delivery DLQ | `shipment-inbound/delivery-failures` | |
| Alerts topic | `dlq-alerts` | |
| Alerts subscription | `ops-notifications` | Email + Teams |
| Message lock duration | 60 seconds | |
| Max delivery count (consumers) | 5 (before DLQ) | |
| Max delivery count (sequence requeue) | 10 (before Strategy A DLQ) | |
| Retry starting delay | 1 second | |
| Retry max delay | 16 seconds | |

---

## Phase 4 — Gap Analysis

> 🔒 **FIXED INFRASTRUCTURE** (framework) + 🎨 **DOMAIN-SPECIFIC** (content)

### 4.1 Pattern Library Applicability

| Pattern Library Section | Applies As-Is | Adaptation | Notes |
|------------------------|---------------|-----------|-------|
| Section 3: Polling | Partial | Inbound uses cursor-based (not timestamp) | Both patterns are in the library — no deviation |
| Section 4: Blob Lease | Yes | None | |
| Section 5: Table Storage | Yes | 6-table names configured for shipment domain | |
| Section 6: CorrelationId | Yes | Format: `SHIP-{id}-v{N}`, recycling confirmed | Standard pattern applies |
| Section 7: Race Conditions | Yes | None | All 5 surfaces apply unchanged |
| Section 8: Pipeline | Yes | Stage 3 disabled at launch, pre-positioned | Standard injectable pattern |
| Section 9: Adapter | Yes | SP adapter active, REST adapter available | Config-driven |
| Section 10: Batch Fan-Out | Yes | None | |
| Section 11: Sessions | Yes | SessionId = ShipmentId, 6-step sequence | Domain sequence defined in Phase 3.5 |
| Section 12: Error Handling | Yes | 4 circuit breakers named for shipment domain | |
| Section 13: Security | Yes | 3 secrets: API key, Basic Auth, DB connection | |
| Section 14: APIM | Yes | Options 1+2+4 all activated | |
| Section 15: Observability | Yes | `BusinessEntityId` = `ShipmentId` | Standard telemetry schema |

### 4.2 Delta from Prior Implementation

N/A — this is the first implementation. No prior baseline to diff.

### 4.3 New Patterns Discovered

None identified at design phase. To be completed in Phase 7 post-implementation.

### 4.4 Deviations from Pattern Library

None. All design decisions align with established patterns. No deviations required for this implementation.

---

## Phase 5 — Implementation Checklist

### 5.1 Azure Resource Provisioning

| Resource | Name (prod) | Owner | Status |
|----------|-------------|-------|--------|
| Resource Group | `rg-integration-shipment-prd` | Infrastructure Team | TODO |
| Table Storage Account | `integrationstateprd` | Infrastructure Team | TODO |
| Blob Storage Account | `integrationlocksprd` | Infrastructure Team | TODO |
| Service Bus Namespace | `integration-prd` (Standard) | Infrastructure Team | TODO |
| Key Vault | `kv-integration-prd` | Security Team | TODO |
| Integration Account | `ia-integration-prd` | Integration Team | TODO |
| Application Insights | `appi-integration-prd` | Integration Team | TODO |
| Log Analytics Workspace | `law-integration-prd` | Integration Team | TODO |
| API Management | `apim-integration-prd` | Integration Team | TODO |
| App Configuration | `appcs-integration-prd` | Integration Team | TODO |
| Logic App (outbound) | `la-shipment-outbound-prd` | Integration Team | TODO |
| Logic App (inbound) | `la-shipment-inbound-prd` | Integration Team | TODO |
| Azure Function App | `func-integration-prd` | Integration Team | TODO |
| On-Premise Data Gateway | Existing gateway (confirm version) | Infrastructure Team | TODO |

### 5.2 Integration Account Artifacts

| Artifact | Type | Direction | Status |
|---------|------|-----------|--------|
| `erp-shipment-v2.xsd` | Schema | Outbound input / Inbound output | TODO |
| `3p-shipment-create-v1.xsd` | Schema | Outbound output | TODO |
| `3p-shipment-update-v1.xsd` | Schema | Outbound output | TODO |
| `3p-shipment-tender-v1.xsd` | Schema | Outbound output | TODO |
| `3p-shipment-cancel-v1.xsd` | Schema | Outbound output | TODO |
| `3p-update-response-v1.xsd` | Schema | Inbound input | TODO |
| `erp-inbound-v2.xsd` | Schema | Inbound output | TODO |
| `erp-new-to-3p-v1.xslt` | Map | Outbound | TODO |
| `erp-upd-to-3p-v1.xslt` | Map | Outbound | TODO |
| `erp-tnd-to-3p-v1.xslt` | Map | Outbound | TODO |
| `erp-can-to-3p-v1.xslt` | Map | Outbound | TODO |
| `3p-tendered-to-erp-v1.xslt` | Map | Inbound | TODO |
| `3p-cost-to-erp-v1.xslt` | Map | Inbound | TODO |
| `3p-appt-to-erp-v1.xslt` | Map | Inbound | TODO |
| `3p-dlvr-to-erp-v1.xslt` | Map | Inbound | TODO |
| `3p-inv-to-erp-v1.xslt` | Map | Inbound | TODO |
| `3p-cancel-to-erp-v1.xslt` | Map | Inbound | TODO |

### 5.3 Logic App Workflows

| Workflow | Purpose | Status |
|---------|---------|--------|
| `la-shipment-outbound-prd` — Poll Orchestrator | Timer (5 min), lock, ERP poll, classify, dedup, enqueue | TODO |
| `la-shipment-inbound-prd` — Poll Orchestrator | Timer (5 min), lock, 3rd-party poll, dedup, enqueue | TODO |
| `la-shipment-outbound-prd` — Consumer | Session consumer, transform, 3rd-party delivery | TODO |
| `la-shipment-inbound-prd` — Consumer | Session consumer, sequence check, ERP write | TODO |

### 5.4 Azure Functions

| Function | Purpose | Status |
|---------|---------|--------|
| `TransformationEnrichment` | Stage 3 pipeline (disabled at launch, pre-deployed) | TODO |
| `RetentionPurge` | Daily 30-day purge of Tables 3–6 | TODO |
| `DLQAutoDrain` | Auto-replay delivery-failures on CB → CLOSED | TODO |

### 5.5 Key Vault Secrets

| Secret Name | Description | Status |
|------------|-------------|--------|
| `shipment-3p-api-key` | 3rd-party logistics API key | TODO |
| `shipment-erp-api-credentials` | ERP REST API Basic Auth (Base64) | TODO |
| `shipment-erp-db-connection` | ERP SQL Server connection string | TODO |

### 5.6 App Configuration Values

| Key | Value | Status |
|-----|-------|--------|
| `Integration:OutboundPollInterval` | 5 | TODO |
| `Integration:InboundPollInterval` | 5 | TODO |
| `Integration:CursorSafetyOverlapCount` | 50 | TODO |
| `Integration:MaxRecordsPerPoll` | 1000 | TODO |
| `Integration:RetentionDays` | 30 | TODO |
| `Integration:CircuitBreaker:FailureThreshold:Delivery` | 5 | TODO |
| `Integration:CircuitBreaker:FailureThreshold:Poll` | 3 | TODO |
| `Integration:CircuitBreaker:TimeWindowMinutes` | 10 | TODO |
| `Integration:CircuitBreaker:CoolDownMinutes` | 15 | TODO |
| `Integration:DLQ:AutoDrainMaxBatch` | 100 | TODO |
| `Integration:SequenceRequeue:MaxAttempts` | 10 | TODO |
| `SourceSystemConnector:ActiveAdapter` | StoredProcedure | TODO |
| _(All Stage 3 enrichment configs)_ | disabled + null endpoint | TODO |


### 5.7 Application Insights Alerts

| Alert Name | KQL Condition | Threshold | Channel | Status |
|-----------|-------------|-----------|---------|--------|
| InboundPollCapProximity | `InboundPollRecordCount` ≥ 950 for 3 consecutive cycles | 3 cycles | Email + Teams | TODO |
| OutboundDLQArrival | Any message dead-lettered on `shipment-outbound` | Any | Email + Teams | TODO |
| InboundDLQArrival | Any message dead-lettered on `shipment-inbound` | Any | Email + Teams | TODO |
| CircuitBreakerOpened | Any CB state changes to OPEN | Any of CB-1 through CB-4 | Email + Teams | TODO |
| SequenceViolationBurst | >10 violations/hour for same ShipmentId | 10/hr | Email | TODO |
| ETagCursorConflict | ETag conflict detected on cursor write | Any | PagerDuty (P1) | TODO |
| BlobLeaseConflict | Second poll execution skipped in 3 consecutive cycles | 3 consecutive | Email | TODO |

---

## Phase 6 — Validation & Go-Live Checklist

> 🔒 **FIXED INFRASTRUCTURE** (checklist structure) + 🎨 **DOMAIN-SPECIFIC** (test scenarios)

### 6.1 Unit Tests

| Component | Test Scenario | Expected Result | Status |
|-----------|-------------|----------------|--------|
| Outbound classifier | ERP status = NEW | Routes to CREATE_SHIPMENT action | TODO |
| Outbound classifier | ERP status = UPDATED | Routes to UPDATE_SHIPMENT action | TODO |
| Outbound classifier | ERP status = TENDERED | Routes to TENDER_SHIPMENT action | TODO |
| Outbound classifier | ERP status = CANCELLED | Routes to CANCEL_SHIPMENT + retire CorrelationId | TODO |
| Outbound classifier | ERP status = BOOKED-APPOINTMENT | Skipped, not enqueued | TODO |
| Outbound classifier | ERP status = DELIVERED | Skipped, not enqueued | TODO |
| Outbound classifier | ERP status = INVOICED | Skipped, not enqueued | TODO |
| Outbound classifier | ERP status = CLOSED | Skipped, CorrelationId marked COMPLETED | TODO |
| CorrelationId registry | First NEW for SHP-1001 | Generates SHIP-1001-v1 ACTIVE | TODO |
| CorrelationId registry | Second NEW for SHP-1001 (active) | Returns SHIP-1001-v1 (reuse) | TODO |
| CorrelationId registry | NEW for SHP-1001 after v1 CANCELLED | Generates SHIP-1001-v2, PreviousVersion = v1 | TODO |
| CorrelationId registry | Concurrent generation for SHP-1001 | Both threads return SHIP-1001-v1 (first-write-wins) | TODO |
| Idempotency gate | Duplicate outbound ShipmentId insert | HTTP 409 caught, message dropped, counted | TODO |
| Idempotency gate | Duplicate inbound systemId insert | HTTP 409 caught, message dropped, counted | TODO |
| Cursor advancement | Normal cycle: TrueCursor = 1005, N = 50 | CommittedCursor = 955 | TODO |
| Cursor advancement | ETag conflict on write | Critical alert raised | TODO |
| Transformation Stage 1 | Invalid ERP XML (missing required field) | Fails, routes to transformation-failures DLQ | TODO |
| Transformation Stage 2 | Valid ERP XML via erp-new-to-3p-v1.xslt | Produces valid 3rd-party XML | TODO |
| Transformation Stage 4 | XSLT output fails target XSD | Fails, routes to transformation-failures DLQ with before+after logged | TODO |
| Sequence guard | COST_ESTIMATED arrives, Step 1 not done | Requeued with 2-min delay | TODO |
| Sequence guard | INVOICED arrives, all prior steps done | Processes normally | TODO |

---

### 6.2 Integration Tests — Happy Path

> 🎨 **DOMAIN-SPECIFIC**

| Scenario | Steps | Expected Outcome | Status |
|---------|-------|-----------------|--------|
| Full outbound lifecycle | ERP: NEW → UPDATED → TENDERED → CANCELLED | 4 3rd-party API calls, CorrelationId SHIP-{id}-v1 CANCELLED | TODO |
| Recycled ShipmentId | ERP: NEW (after prior CANCELLED) | CorrelationId SHIP-{id}-v2 generated, v1 remains CANCELLED | TODO |
| Full inbound lifecycle | 3rd-party: TENDERED_ACK → COST_ESTIMATED → PICKUP_APPOINTMENT → DELIVERED → INVOICED | 5 ERP SP writes, sequence steps 1–5 marked, CorrelationId COMPLETED | TODO |
| Inbound cancellation path | Steps 1–2 complete, then CANCELLED_ACK | ERP SP write for cancel, CorrelationId CANCELLED | TODO |
| Outbound + inbound combined | ERP NEW → 3rd party → TENDERED_ACK back → COST_ESTIMATED → full sequence | End-to-end CorrelationId SHIP-{id}-v1 traces through all stages in App Insights | TODO |
| Empty poll cycle | No ERP changes since last poll | Poll state timestamp updated, no messages enqueued | TODO |
| 1000-record cap cycle | Inbound poll returns exactly 1000 records | Cap-proximity alert fires, CommittedCursor advances to (max-50), next cycle catches remainder | TODO |

---

### 6.3 Idempotency Tests

> 🔒 **FIXED INFRASTRUCTURE**

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Outbound: same ERP ShipmentId + status submitted twice (same poll cycle) | Second submission caught by idempotency gate, dropped, duplicate count metric incremented | TODO |
| Inbound: same 3rd-party systemId returned in two consecutive poll cycles (within N=50 overlap) | Second occurrence dropped at HTTP 409 gate, not written to ERP | TODO |
| Service Bus outbound message redelivered after consumer crash | Idempotency gate catches duplicate, no second 3rd-party API call | TODO |
| Service Bus inbound message redelivered after ERP write crash | Idempotency gate catches duplicate, no second ERP SP execution | TODO |
| Inbound systemId appears in both current page and overlap window | Overlap record dropped, non-overlap record processed once | TODO |

---

### 6.4 Sequence Enforcement Tests

> 🎨 **DOMAIN-SPECIFIC**

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| COST_ESTIMATED arrives before TENDERED_ACK (Step 2 before Step 1) | Requeued with 2-min delay, processed after TENDERED_ACK completes | TODO |
| PICKUP_APPOINTMENT arrives with Steps 1+2 missing | Requeued, processed after Steps 1+2 both complete | TODO |
| DELIVERED arrives before all prior steps | Requeued until Steps 1–3 all complete | TODO |
| INVOICED arrives out of sequence (Step 5 before Step 4) | Requeued, processed after Step 4 completes | TODO |
| CANCELLED_ACK arrives after INVOICED already processed | Dropped and ops alert — cancellation not valid post-invoice | TODO |
| Out-of-sequence message: max retries (10) exhausted | Dead-lettered to transformation-failures DLQ, ops alert fired | TODO |
| Two shipments (SHP-1001, SHP-1002) — SHP-1001 out of sequence | SHP-1001 requeued, SHP-1002 processed concurrently unaffected (session isolation) | TODO |

---

### 6.5 Concurrency & Race Condition Tests

> 🔒 **FIXED INFRASTRUCTURE**

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Two outbound poll timer fires at same time (T=0 and T=0.1s) | Second acquires no blob lease (HTTP 409), logs "Poll skipped", exits | TODO |
| Two inbound poll timer fires simultaneously | Same as above — separate lock blob | TODO |
| Outbound poll still running when next timer fires (T+5min) | Second poll skips, does not corrupt cursor or enqueue duplicates | TODO |
| Blob lease held; Logic App process crashes at T+30s | Lease auto-expires at T+60s, next poll at T+5min acquires successfully | TODO |
| Two concurrent CorrelationId generation requests for SHP-1001 | Both return SHIP-1001-v1 (HTTP 409 first-write-wins, loser re-reads winner) | TODO |
| ETag conflict on cursor write (anomaly test) | Critical alert raised in App Insights, not silently swallowed | TODO |

---

### 6.6 Circuit Breaker Tests

> ⚙️ **CONFIGURED**

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| CB-1: 5 consecutive delivery failures to 3rd-party within 10 min | CB-1 opens, outbound consumer pauses, ops alert fired | TODO |
| CB-1 open: inbound polling | Continues unaffected — CB-3 and CB-4 independent | TODO |
| CB-1: Cool-down expires (15 min) | Transitions to HALF-OPEN, one probe request sent | TODO |
| CB-1 HALF-OPEN: probe succeeds | Transitions to CLOSED, delivery-failures DLQ auto-drained (Tier 1 replay) | TODO |
| CB-1 HALF-OPEN: probe fails | Returns to OPEN, cool-down resets | TODO |
| CB-2: 3 consecutive ERP poll failures within 10 min | CB-2 opens, outbound poll pauses; inbound continues | TODO |
| CB-3 opens independently | Inbound delivery pauses, outbound delivery continues unaffected | TODO |
| CB-4 opens independently | Inbound poll pauses, outbound delivery continues unaffected | TODO |

---

### 6.7 DLQ Replay Tests

> 🔒 **FIXED INFRASTRUCTURE**

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Delivery failure DLQ has 50 messages; CB-1 transitions to CLOSED | Auto-drain fires, all 50 messages resubmitted to outbound topic, ReplayAuditLog entries created with `replayedBy = AUTO-CB` | TODO |
| Transformation failure DLQ has messages; CB transitions to CLOSED | Auto-drain does NOT touch transformation-failures DLQ | TODO |
| Ops calls POST /ops/dlq/replay with specific messageIds | Only specified messages replayed, audit entry created, caller identity logged | TODO |
| Ops calls replay without Azure AD authentication | APIM rejects with HTTP 401 | TODO |
| Message replayed, fails again | Re-enters DLQ, `ReplayOutcome = FAILED_AGAIN` recorded | TODO |

---

### 6.8 Performance Baseline

> ⚙️ **CONFIGURED** — measure before go-live, record actuals here

| Metric | Target SLA | Baseline (measured) | Status |
|--------|-----------|---------------------|--------|
| Outbound end-to-end latency p50 | < 3 minutes | _{measure}_ | TODO |
| Outbound end-to-end latency p95 | < 8 minutes | _{measure}_ | TODO |
| Inbound end-to-end latency p50 | < 3 minutes | _{measure}_ | TODO |
| Inbound end-to-end latency p95 | < 8 minutes | _{measure}_ | TODO |
| Peak throughput sustained | ≥ 500 messages/hour | _{measure}_ | TODO |
| Poll cycle duration (avg) | < 2 minutes | _{measure}_ | TODO |
| Poll cycle duration (max) | < 5 minutes | _{measure}_ | TODO |
| Table Storage read latency p95 | < 20ms | _{measure}_ | TODO |
| Service Bus enqueue latency p95 | < 100ms | _{measure}_ | TODO |

---

### 6.9 Go-Live Approval Criteria

> 🔒 **FIXED INFRASTRUCTURE** (checklist) + ⚙️ **CONFIGURED** (approvers)

- [ ] All Phase 6.1 unit tests passed (zero failures)
- [ ] All Phase 6.2 integration happy-path tests passed
- [ ] All Phase 6.3 idempotency tests passed
- [ ] All Phase 6.4 sequence enforcement tests passed
- [ ] All Phase 6.5 concurrency tests passed
- [ ] All Phase 6.6 circuit breaker tests passed
- [ ] All Phase 6.7 DLQ replay tests passed
- [ ] Phase 6.8 performance baseline measured and within SLA
- [ ] All Key Vault secrets populated for production environment
- [ ] All App Configuration values verified for production
- [ ] Application Insights alerts confirmed active (tested with synthetic events)
- [ ] On-call runbook completed: DLQ replay procedure documented step-by-step
- [ ] On-call runbook completed: circuit breaker manual reset procedure documented
- [ ] Rollback procedure documented and dry-run tested
- [ ] On-Premise Data Gateway version confirmed current
- [ ] APIM policies deployed and tested (Options 1, 2, 4)
- [ ] All 10 XSLT maps validated against sample payloads
- [ ] All 7 XSD schemas uploaded to Integration Account

**Sign-off required from:**
- [ ] Integration Architect
- [ ] ERP Team Lead
- [ ] 3rd-Party Logistics Vendor (API key confirmed, test environment cleared)
- [ ] Operations Team (runbooks accepted)
- [ ] Security Team (Key Vault access policies confirmed)

---

## Phase 7 — Post-Implementation Feedback

> ⚙️ **TO BE COMPLETED POST GO-LIVE** — left blank by design at DESIGN-COMPLETE status.
> This section is the seeds-of-future-accelerator input. Fill it in within 30 days of go-live.

### 7.1 What Did Not Fit This Template?

_{To be completed after go-live.}_

### 7.2 Which Sections Required the Most Design Effort?

| Section | Effort Level (H/M/L) | Why |
|---------|---------------------|-----|
| _{To be completed}_ | | |

### 7.3 Which Patterns Needed Adaptation?

| Pattern (Library Section) | Adaptation Made | Reason |
|--------------------------|-----------------|--------|
| _{To be completed}_ | | |

### 7.4 What Was Discovered During Implementation Not Covered by Design?

_{To be completed after go-live.}_

### 7.5 Recommended Pattern Library Amendments

| Amendment | Description | Evidence | Priority |
|-----------|-------------|---------|----------|
| _{To be completed}_ | | | |

### 7.6 Candidate Components for Future Code Scaffolding

| Component | Scaffolding Potential | Notes |
|-----------|----------------------|-------|
| Blob lease acquisition / renewal / release | High — identical in all implementations | Pure boilerplate |
| Table Storage cursor read/write with ETag | High — identical pattern every time | Pure boilerplate |
| HTTP 409 idempotency gate | High — identical pattern every time | Pure boilerplate |
| Service Bus session consumer wrapper | High — session management is boilerplate | Business logic injected |
| Circuit breaker state machine | High — state transitions are fixed | Thresholds injected via config |
| Retention purge Function | High — YearMonth partition pattern is fixed | Table names injected via config |
| CorrelationId registry CRUD | High — pattern is fixed | Domain prefix injected via config |
| _{To be completed with implementation findings}_ | | |

### 7.7 Time Spent Per Phase

| Phase | Estimated Days | Actual Days | Notes |
|-------|---------------|------------|-------|
| Phase 1: Discovery | _{fill in}_ | _{fill in}_ | |
| Phase 2: Design Decisions | _{fill in}_ | _{fill in}_ | |
| Phase 3: Domain Design | _{fill in}_ | _{fill in}_ | |
| Phase 4: Gap Analysis | _{fill in}_ | _{fill in}_ | |
| Phase 5: Implementation | _{fill in}_ | _{fill in}_ | |
| Phase 6: Validation | _{fill in}_ | _{fill in}_ | |
| **Total** | | | |