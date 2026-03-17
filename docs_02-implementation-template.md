# Azure Integration Implementation Template

**Project Name:** _{fill in}_
**Version:** 1.0
**Date:** _{fill in}_
**Authors:** _{fill in}_
**Source System:** _{fill in}_
**Target System:** _{fill in}_
**Integration Purpose:** _{fill in}_
**Document Status:** DRAFT | IN-REVIEW | APPROVED _(circle one)_

---

## How to Use This Template

This template guides your team through a complete integration implementation using the Azure Integration Pattern Library. Fill it in progressively — start with Phase 1 (Discovery), work through to Phase 6 (Validation). Phase 7 is filled after implementation completes.

**Section labels:**

| Label | Meaning |
|-------|---------|
| `[FIXED]` | Copy from Pattern Library verbatim. Do not modify the pattern. |
| `[CONFIGURE]` | The pattern is fixed. Set the values for your implementation. |
| `[DESIGN-REQUIRED]` | You must design this from scratch for your domain. Follow the guidance. |

**Cross-references:** Each section references the relevant Pattern Library section. Read the Pattern Library section before filling in the template section.

**If you do not know an answer:** Every question below includes a "What to do if unknown" guidance note. Do not leave blanks — document the unknown explicitly and note the design impact.

---

## Phase 1 — Discovery (Requirements Gathering)

> This phase replicates the design discovery conversation that produced the Pattern Library. Answer every question before proceeding to Phase 2. Incomplete discovery is the leading cause of mid-implementation rescheduling.

---

### 1.1 Source System Characteristics `[DESIGN-REQUIRED]`

**Q: What is the source system?**
- System name: _{fill in}_
- System type (ERP / CRM / WMS / custom): _{fill in}_
- Deployment model (on-premise / cloud / hybrid): _{fill in}_
- Network location (private / public / VPN): _{fill in}_

_Design impact: Determines connectivity method (OPDG vs direct HTTPS vs VPN)._
_If unknown: confirm with infrastructure team before proceeding._
_Worked example: On-premise ERP, private network, behind firewall → OPDG required._

---

**Q: How does the source system expose data?**
- REST APIs available? (yes/no): _{fill in}_
- Stored procedures available? (yes/no): _{fill in}_
- Direct database access available? (yes/no): _{fill in}_
- Message broker available? (yes/no, type): _{fill in}_

_Design impact: Determines which ERP adapter to implement first. See Pattern Library Section 9._
_If unknown: request API documentation and database schema from source system team._
_Worked example: Both stored procedures and REST APIs available → Adapter pattern, config-driven._

---

**Q: What authentication method does the source system require?**
- REST API auth: _{API Key / Basic Auth / OAuth2 / Certificate / other}_
- Database auth: _{SQL Auth / Windows Auth / other}_
- Special requirements: _{fill in}_

_Design impact: Determines Key Vault secret structure and connector configuration._
_Worked example: REST API uses Basic Auth; Database uses SQL Auth. Both stored in Key Vault._

---

### 1.2 Target System Characteristics `[DESIGN-REQUIRED]`

**Q: What is the target system?**
- System name: _{fill in}_
- System type: _{fill in}_
- Deployment model: _{fill in}_
- API base URL: _{fill in}_

_Worked example: 3rd-party cloud logistics platform, REST API._

---

**Q: What authentication method does the target system require?**
- Auth method: _{API Key / OAuth2 / Certificate / other}_
- Key/token delivery: _{header / query param / body}_
- Secret rotation frequency: _{fill in}_

_Worked example: API Key in request header. Stored in Key Vault._

---

**Q: Does the target system support push (webhook) notifications, or is polling required?**
- Push supported? (yes/no): _{fill in}_
- If yes: webhook endpoint required? (yes/no): _{fill in}_
- If polling: what is the polling API contract?
  - Cursor-based? (afterSystemId parameter): _{yes/no}_
  - Timestamp-based?: _{yes/no}_
  - Max records per call: _{fill in}_
  - Are target system IDs numeric and monotonically increasing?: _{yes/no}_

_Design impact: Cursor-based → fixed-count rollback pattern. Timestamp-based → same as outbound pattern._
_If unknown: request API documentation from target system vendor._
_Worked example: Polling only. Cursor-based. afterSystemId parameter. ≤1000 records/call. Numeric IDs._

---

### 1.3 Message Volume & Frequency `[CONFIGURE]`

**Q: What is the expected message volume?**
- Average messages/hour: _{fill in}_
- Peak messages/hour: _{fill in}_
- Peak duration (sustained peak): _{fill in}_

_Design impact: Validates polling frequency, Service Bus tier, Table Storage throughput._
_Worked example: Average ~200/hr, peak ~500/hr._

---

**Q: What is the required polling frequency?**
- Outbound poll interval: _{fill in} minutes_
- Inbound poll interval: _{fill in} minutes_
- Acceptable message latency (end-to-end): _{fill in} minutes_

_Worked example: 5-minute polling, near real-time acceptable._

---

### 1.4 Message Format & Transformation `[DESIGN-REQUIRED]`

**Q: What message format does each system use?**
- Source system format: _{XML / JSON / flat file / other}_
- Target system format: _{XML / JSON / flat file / other}_
- Are schemas documented and available?: _{yes/no}_

_Design impact: XML → XML uses Integration Account XSLT (Stage 2). Non-XML requires Azure Function mapper._
_Worked example: Both systems use XML with different schemas. XSLT transformation in Integration Account._

---

**Q: Is transformation purely structural (field mapping) or data-driven (requires lookups)?**
- Purely structural today?: _{yes/no}_
- Data-driven enrichment anticipated?: _{yes/no, describe}_
- External lookups required?: _{yes/no, describe}_

_Design impact: Determines whether Stage 3 (enrichment function) is needed now or pre-positioned._
_Worked example: Both. Stage 3 pre-positioned as injectable for future use._

---

### 1.5 Business Entity & Identity `[DESIGN-REQUIRED]`

**Q: What is the primary business entity being integrated?**
- Entity name: _{fill in}_
- Business significance: _{fill in}_

_Worked example: Shipment — the unit of logistics procurement._

---

**Q: What is the business entity identifier?**
- Field name: _{fill in}_
- Format: _{numeric / alphanumeric / GUID / structured}_
- Example values: _{fill in}_
- System that assigns it: _{source / target / both}_

_Design impact: This becomes the BusinessEntityId in the CorrelationId format._
_Worked example: ERP ShipmentId. Alphanumeric (SHP-NNNN). Assigned by ERP._

---

**Q: Can the business entity identifier be recycled or reused after a terminal event (e.g., cancellation)?**
- Can be recycled?: _{yes/no}_
- Under what conditions?: _{fill in}_
- Is recycling common or rare?: _{fill in}_

_Design impact: If yes → versioned CorrelationId lifecycle (v1, v2...) is mandatory. See Pattern Library Section 6._
_If unknown: confirm with source system data team. This is a critical design decision._
_Worked example: Yes, ERP ShipmentIds can be recycled after cancellation. Versioned CorrelationId required._

---

### 1.6 Status & State Classification `[DESIGN-REQUIRED]`

**Q: What are all possible status values on the business entity in the source system?**

List every status value you know about:

| Status Value | Meaning | Known direction (OUTBOUND/INBOUND/TERMINAL/UNKNOWN) |
|-------------|---------|-----------------------------------------------------|
| _{fill in}_ | _{fill in}_ | _{fill in}_ |

_Design impact: This becomes the complete status enumeration table in Phase 3.2._
_Pitfall: Missing a status value causes runtime classification errors. Get the complete list from source system documentation._
_If unknown: request entity state diagram from source system team._
_Worked example: 8 statuses — NEW, UPDATED, TENDERED, CANCELLED, BOOKED-APPOINTMENT, DELIVERED, INVOICED, CLOSED._

---

**Q: Which statuses are owned by the outbound process (source → target)?**
_Worked example: NEW, UPDATED, TENDERED, CANCELLED._

**Q: Which statuses are written to the source system by the inbound process (target → source)?**
_Worked example: BOOKED-APPOINTMENT, DELIVERED, INVOICED._

**Q: Are there statuses that should be explicitly skipped in the outbound poll?**
_Design impact: Inbound-owned statuses will appear in the outbound poll results (they carry LastModifiedTimestamp). They must be explicitly filtered and skipped._
_Worked example: BOOKED-APPOINTMENT, DELIVERED, INVOICED, CLOSED → SKIP in outbound poll._

---

### 1.7 Inbound Process Sequence `[DESIGN-REQUIRED]`

**Q: Does the target system send inbound messages in a required business sequence?**
- Sequence required?: _{yes/no}_
- If yes: what is the required order of message types?

| Step | Message Type | Prerequisite |
|------|-------------|-------------|
| 1 | _{fill in}_ | _{fill in or "none"}_ |
| 2 | _{fill in}_ | _{fill in}_ |
| ... | | |

_Design impact: If sequence required → Service Bus Sessions mandatory, SequenceStateRegistry table required._
_Worked example: 6-step sequence — TENDERED → COST-ESTIMATED → PICKUP-APPOINTMENT → DELIVERED → INVOICED → (CANCELLED as abort path)._

---

**Q: What should happen when a message arrives out of sequence?**
- Defer and retry (Strategy B)?: _{preferred / not preferred}_
- Fail-fast to DLQ (Strategy A)?: _{preferred / not preferred}_
- Hold in buffer (Strategy C)?: _{preferred / not preferred}_

_See Pattern Library Section 11 for full strategy comparison._
_If unknown: choose Strategy B as default. Re-evaluate after first month of production operation._
_Worked example: Strategy B (requeue with delay) + Strategy A (DLQ backstop at attempt 10)._

---

### 1.8 Error Handling & Resilience `[CONFIGURE]`

**Q: What is the acceptable retry behaviour for delivery failures?**
- Max retry attempts: _{fill in, default 5}_
- Retry delay schedule: _{exponential / fixed}_
- Starting delay: _{fill in, default 1s}_

**Q: Should circuit breakers be per-direction (recommended) or global?**
- Per-direction?: _{yes/no, recommend yes}_
- Failure threshold per breaker: _{fill in, default 5 failures per 10 min}_
- Cool-down period: _{fill in, default 15 min}_

_See Pattern Library Section 12._
_Worked example: 4 independent circuit breakers, threshold 5/10min, 15min cool-down._

---

### 1.9 Retention & Compliance `[CONFIGURE]`

**Q: What is the required retention period for idempotency and audit records?**
- Idempotency records: _{fill in, default 30 days}_
- CorrelationId records: _{fill in, default 30 days}_
- ReplayAuditLog: _{fill in, default 30 days}_
- Compliance requirement (if any): _{fill in}_

_Worked example: 30 days for all tables. No extended compliance requirement._

---

### 1.10 Observability & Operations `[CONFIGURE]`

**Q: What alerting channels are required?**
- Email alerts?: _{yes/no, addresses}_
- Teams/Slack alerts?: _{yes/no, webhook}_
- PagerDuty/OpsGenie?: _{yes/no}_

**Q: Is a manual DLQ replay capability required for operations?**
- Required?: _{yes/no}_
- Who is the audience (ops team / developers / both)?: _{fill in}_

_Design impact: If yes → APIM Option 4 (ops API facade) required._
_Worked example: Yes. Two-tier replay — auto for delivery failures, ops-triggered for transformation failures._

---

## Phase 2 — Design Decisions Worksheet

> For each decision, record the selected option and justification. Reference the Pattern Library section for the full option analysis.

| # | Decision | Pattern Library Reference | Selected Option | Justification |
|---|----------|--------------------------|-----------------|---------------|
| 1 | Polling mechanism (outbound) | Section 3 | _{timestamp-based / other}_ | _{fill in}_ |
| 2 | Polling mechanism (inbound) | Section 3 | _{cursor-based / timestamp / other}_ | _{fill in}_ |
| 3 | Cursor rollback strategy | Section 3 | _{fixed-count N=__ / other}_ | _{fill in}_ |
| 4 | Singleton lock mechanism | Section 4 | _{Blob Lease / other}_ | _{fill in}_ |
| 5 | State storage backend | Section 5 | _{Table Storage / SQL / other}_ | _{fill in}_ |
| 6 | CorrelationId format | Section 6 | _{ {DOMAIN}-{Id}-v{N} / other}_ | _{fill in}_ |
| 7 | Recycled ID handling | Section 6 | _{version increment / other}_ | _{fill in}_ |
| 8 | Idempotency gate mechanism | Section 7 | _{HTTP 409 insert / other}_ | _{fill in}_ |
| 9 | Transformation pipeline | Section 8 | _{4-stage / modified}_ | _{fill in}_ |
| 10 | Enrichment injection | Section 8 | _{config-driven function / other}_ | _{fill in}_ |
| 11 | ERP connector model | Section 9 | _{adapter pattern / other}_ | _{fill in}_ |
| 12 | Active adapter | Section 9 | _{SP / REST / config-driven}_ | _{fill in}_ |
| 13 | Processing model | Section 10 | _{batch poll → fan-out / other}_ | _{fill in}_ |
| 14 | Service Bus sessions | Section 11 | _{enabled / disabled}_ | _{fill in}_ |
| 15 | Sequence violation strategy | Section 11 | _{A / B / B+A / C}_ | _{fill in}_ |
| 16 | Circuit breaker scope | Section 12 | _{4 independent / global / other}_ | _{fill in}_ |
| 17 | DLQ replay strategy | Section 12 | _{2-tier / ops-only / other}_ | _{fill in}_ |
| 18 | APIM options | Section 14 | _{1+2+4 / subset / none}_ | _{fill in}_ |

---

## Phase 3 — Domain-Specific Design

---

### 3.1 Business Entity & CorrelationId Design `[DESIGN-REQUIRED]`

| Field | Value |
|-------|-------|
| Business entity name | _{fill in}_ |
| Business entity ID field name | _{fill in}_ |
| Business entity ID format | _{fill in}_ |
| Can ID be recycled? | _{yes/no}_ |
| Recycling conditions | _{fill in or "N/A"}_ |
| CorrelationId format | `{DOMAIN}-{BusinessEntityId}-v{N}` where DOMAIN = _{fill in}_ |
| CorrelationId example | _{fill in, e.g., "SHIP-1001-v1"}_ |
| Cancellation trigger | _{status value that triggers CANCELLED state}_ |
| Terminal state trigger | _{status value that triggers COMPLETED state}_ |

**CorrelationId lifecycle rules (describe any domain-specific rules):**

_{fill in any rules beyond the standard pattern. If no additional rules, write "Standard pattern applies — see Pattern Library Section 6."}_

---

### 3.2 Source System Status Enumeration `[DESIGN-REQUIRED]`

Complete this table for every status value identified in Phase 1.6:

| Status Value | Direction | Integration Action | CorrelationId Behaviour | Skip in Outbound Poll? |
|-------------|-----------|-------------------|------------------------|------------------------|
| _{fill in}_ | OUTBOUND / INBOUND / TERMINAL | _{fill in}_ | _{Generate v1 / Reuse ACTIVE / Mark CANCELLED / Mark COMPLETED}_ | _{yes/no}_ |

**Outbound filter rule:**
The following statuses must be explicitly skipped in the outbound poll classifier:
_{list all statuses marked "yes" in Skip column above}_

---

### 3.3 Outbound Message Type Inventory `[DESIGN-REQUIRED]`

| Message Type | Trigger Status | 3rd-Party API Method | Endpoint Pattern | XSLT Map Name | CorrelationId Action |
|-------------|---------------|---------------------|-----------------|--------------|---------------------|
| _{fill in}_ | _{fill in}_ | _{POST/PUT/DELETE}_ | _{fill in}_ | _{fill in}_ | _{Generate/Reuse/Retire}_ |

---

### 3.4 Inbound Message Type Inventory `[DESIGN-REQUIRED]`

| Message Type | Target System Response Indicator | ERP Write Target (SP/REST) | XSLT Map Name | Sequence Step |
|-------------|----------------------------------|---------------------------|--------------|--------------|
| _{fill in}_ | _{field/value that identifies type}_ | _{SP name or endpoint}_ | _{fill in}_ | _{1/2/3...}_ |

---

### 3.5 Inbound Business Sequence Definition `[DESIGN-REQUIRED]`

**Required sequence:**

| Step | Message Type | Prerequisite | ERP Write Target | Notes |
|------|-------------|-------------|-----------------|-------|
| 1 | _{fill in}_ | _{None / shipment exists / etc.}_ | _{fill in}_ | _{fill in}_ |
| 2 | _{fill in}_ | _{Step 1 complete}_ | _{fill in}_ | _{fill in}_ |
| ... | | | | |

**Cancellation path:**
Valid at steps: _{list step numbers where CANCELLED is a valid inbound message}_
Not valid after: _{list step numbers where cancellation is no longer accepted}_

**Terminal state:**
Triggered by: _{message type or ERP status value}_
Effect on CorrelationId: _{Mark COMPLETED}_

**Sequence violation strategy selected:** Strategy _{A / B / B+A / C}_

Justification: _{fill in}_

Requeue delay schedule (if Strategy B selected):
- Attempt 1: _{fill in, default 2 min}_
- Attempt 2: _{fill in, default 4 min}_
- Attempt 3: _{fill in, default 8 min}_
- Attempt 4+: _{fill in, default 10 min capped}_
- Max attempts before DLQ: _{fill in, default 10}_

---

### 3.6 Table Storage Schema `[CONFIGURE]`

**Storage Account name:** `integration-state-{env}` _(configure {env} per environment)_

**Table names for this implementation:**

| Logical Table | Physical Table Name | Notes |
|--------------|-------------------|-------|
| PollStateRegistry | `PollStateRegistry` | Fixed name |
| CorrelationRegistry | `{Domain}CorrelationRegistry` | e.g., `ShipmentCorrelationRegistry` |
| SequenceStateRegistry | `{Domain}SequenceStateRegistry` | e.g., `ShipmentSequenceStateRegistry` |
| OutboundIdempotencyRegistry | `OutboundIdempotencyRegistry` | Fixed name |
| InboundProcessedIdRegistry | `InboundProcessedIdRegistry` | Fixed name |
| ReplayAuditLog | `ReplayAuditLog` | Fixed name |

**Domain-specific fields beyond standard schema:**

For `{Domain}CorrelationRegistry`, list any additional fields needed for this domain:

| Field Name | Type | Purpose |
|-----------|------|---------|
| _{fill in or "None"}_ | | |

For `{Domain}SequenceStateRegistry`, list sequence step fields:

| Field Name | Type | Represents |
|-----------|------|-----------|
| _{StepName}At_ | datetime nullable | Completion timestamp for step _{N}_ |
| _{fill in...}_ | | |

---

### 3.7 XSLT Map Inventory `[DESIGN-REQUIRED]`

| Map Name | Direction | Source Schema | Target Schema | Pipeline Stage | Notes |
|---------|-----------|--------------|--------------|---------------|-------|
| _{fill in}_ | OUTBOUND | _{source XSD name}_ | _{target XSD name}_ | Stage 2 | _{fill in}_ |
| _{fill in}_ | INBOUND | _{target XSD name}_ | _{source XSD name}_ | Stage 2 | _{fill in}_ |

---

### 3.8 Transformation Pipeline Configuration `[CONFIGURE]`

For each message type, specify pipeline stage enablement:

| Message Type | Direction | Stage 1 (Validate In) | Stage 2 (Map) | Stage 3 (Enrich) | Stage 4 (Validate Out) | Enrichment Endpoint |
|-------------|-----------|----------------------|--------------|-----------------|----------------------|---------------------|
| _{fill in}_ | OUT/IN | enabled/disabled | enabled/disabled | enabled/disabled | enabled/disabled | _{URL or null}_ |

---

### 3.9 Circuit Breaker Configuration `[CONFIGURE]`

| Breaker ID | Monitors | Failure Threshold | Time Window | Cool-Down | Effect |
|-----------|---------|------------------|------------|-----------|--------|
| CB-1: {DOMAIN}-OUTBOUND-DELIVERY | Target API delivery | _{default 5}_ | _{default 10 min}_ | _{default 15 min}_ | Pause outbound consumer |
| CB-2: {DOMAIN}-OUTBOUND-SOURCE-READ | Source system poll | _{default 3}_ | _{default 10 min}_ | _{default 15 min}_ | Pause outbound poll |
| CB-3: {DOMAIN}-INBOUND-DELIVERY | Source system writes | _{default 5}_ | _{default 10 min}_ | _{default 15 min}_ | Pause inbound consumer |
| CB-4: {DOMAIN}-INBOUND-TARGET-READ | Target API poll | _{default 3}_ | _{default 10 min}_ | _{default 15 min}_ | Pause inbound poll |

---

### 3.10 Service Bus Topology `[CONFIGURE]`

| Component | Name | Setting |
|-----------|------|---------|
| Namespace | `integration-{env}` | Standard or Premium tier |
| Outbound topic | `{domain}-outbound` | Partitioned: yes |
| Outbound subscription | `outbound-processor` | Sessions: _{yes/no}_ |
| Outbound transformation DLQ | `{domain}-outbound/transformation-failures` | |
| Outbound delivery DLQ | `{domain}-outbound/delivery-failures` | |
| Inbound topic | `{domain}-inbound` | Partitioned: yes |
| Inbound subscription | `inbound-processor` | Sessions: _{yes/no}_ |
| Inbound transformation DLQ | `{domain}-inbound/transformation-failures` | |
| Inbound delivery DLQ | `{domain}-inbound/delivery-failures` | |
| Alerts topic | `dlq-alerts` | |
| Message lock duration | _{default 60s}_ | |
| Max delivery count | _{default 10 for sequence / 5 for others}_ | |
| Retry: starting delay | _{default 1s}_ | |
| Retry: max delay | _{default 16s}_ | |

---

## Phase 4 — Gap Analysis Framework

### 4.1 New Implementation vs Pattern Library

For each Pattern Library section, document whether it applies as-is or requires adaptation:

| Pattern Library Section | Applies As-Is? | Adaptation Required | Justification |
|------------------------|----------------|--------------------|-|
| Section 3: Polling | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 4: Blob Lease | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 5: Table Storage | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 6: CorrelationId | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 7: Race Conditions | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 8: Pipeline | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 9: Adapter | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 10: Batch Fan-Out | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 11: Sessions | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 12: Error Handling | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 13: Security | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 14: APIM | _{yes/no/partial}_ | _{describe or "none"}_ | |
| Section 15: Observability | _{yes/no/partial}_ | _{describe or "none"}_ | |

### 4.2 Delta from Prior Implementation (if applicable)

_If this is the first implementation, write "N/A — first implementation."_

| Area | Prior Implementation | This Implementation | Change Impact |
|------|---------------------|--------------------|-|
| _{fill in}_ | | | |

### 4.3 New Patterns Discovered

_Document any patterns discovered during this implementation that are candidates for Pattern Library promotion:_

| Pattern | Description | Evidence | Recommendation |
|---------|-------------|---------|----------------|
| _{fill in or "None"}_ | | | |

### 4.4 Deviations from Pattern Library

**Any deviation from the Pattern Library requires documented justification. Undocumented deviations are not permitted.**

| Section Deviated From | Deviation Description | Justification | Risk | Approved By |
|----------------------|----------------------|---------------|------|-------------|
| _{fill in or "None"}_ | | | | |

---

## Phase 5 — Implementation Checklist

### 5.1 Azure Resource Provisioning

| Resource | Configuration | Owner | Status | Notes |
|----------|--------------|-------|--------|-------|
| Resource Group | `rg-integration-{domain}-{env}` | | TODO / IN-PROGRESS / DONE | |
| Table Storage Account | `integrationstate{env}` | | | |
| Blob Storage Account | `integrationlocks{env}` | | | |
| Service Bus Namespace | `integration-{env}` | | | |
| Key Vault | `kv-integration-{env}` | | | |
| Integration Account | `ia-integration-{env}` | | | |
| Application Insights | `appi-integration-{env}` | | | |
| Log Analytics Workspace | `law-integration-{env}` | | | |
| API Management | `apim-integration-{env}` | | | |
| App Configuration | `appcs-integration-{env}` | | | |
| Logic App (outbound) | `la-{domain}-outbound-{env}` | | | |
| Logic App (inbound) | `la-{domain}-inbound-{env}` | | | |
| Azure Function App | `func-integration-{env}` | | | |
| On-Premise Data Gateway | _(if required)_ | | | |

### 5.2 Integration Account Artifacts

| Artifact | Type | Direction | Status | Notes |
|---------|------|-----------|--------|-------|
| _{source XSD name}_ | Schema | Outbound input | | |
| _{target XSD name}_ | Schema | Outbound output | | |
| _{target XSD name}_ | Schema | Inbound input | | |
| _{source XSD name}_ | Schema | Inbound output | | |
| _{XSLT map names from 3.7}_ | Map | Various | | |

### 5.3 Logic App Workflows

| Workflow | Purpose | Status | Notes |
|---------|---------|--------|-------|
| Outbound Poll Orchestrator | Timer trigger, poll, classify, enqueue | | |
| Inbound Poll Orchestrator | Timer trigger, poll, deduplicate, enqueue | | |
| Outbound Consumer | Service Bus session consumer, transform, deliver | | |
| Inbound Consumer | Service Bus session consumer, sequence check, ERP write | | |

### 5.4 Azure Functions

| Function | Purpose | Status | Notes |
|---------|---------|--------|-------|
| TransformationEnrichment | Stage 3 pipeline enrichment | | |
| RetentionPurge | Daily 30-day purge of Table Storage | | |
| DLQAutoDrain | Auto-replay delivery failures on circuit close | | |
| SequenceBufferMonitor | _(if Strategy C implemented)_ | | |

### 5.5 Table Storage Setup

| Table | PartitionKey Design | RowKey Design | Status |
|-------|--------------------|-|--------|
| PollStateRegistry | Logical group (OUTBOUND, INBOUND, CIRCUIT_BREAKER) | State key | |
| {Domain}CorrelationRegistry | BusinessEntityId | LifecycleVersion (v1, v2) | |
| {Domain}SequenceStateRegistry | BusinessEntityId | CorrelationId | |
| OutboundIdempotencyRegistry | YearMonth | BusinessEntityId + StatusValue | |
| InboundProcessedIdRegistry | YearMonth | TargetSystemId | |
| ReplayAuditLog | YearMonth | ReplayId (GUID) | |

### 5.6 Key Vault Secrets

| Secret Name | Value Description | Status |
|------------|------------------|--------|
| `{domain}-target-api-key` | Target system API key | |
| `{domain}-source-api-credentials` | Source system REST API credentials | |
| `{domain}-source-db-connection` | Source system database connection string | |
| _{add others as needed}_ | | |

### 5.7 App Configuration Values

| Key | Value | Notes |
|-----|-------|-------|
| `Integration:OutboundPollInterval` | _{minutes}_ | |
| `Integration:InboundPollInterval` | _{minutes}_ | |
| `Integration:CursorSafetyOverlapCount` | _{default 50}_ | |
| `Integration:MaxRecordsPerPoll` | _{API cap}_ | |
| `Integration:RetentionDays` | _{default 30}_ | |
| `Integration:CircuitBreaker:FailureThreshold` | _{default 5}_ | |
| `Integration:CircuitBreaker:TimeWindowMinutes` | _{default 10}_ | |
| `Integration:CircuitBreaker:CoolDownMinutes` | _{default 15}_ | |
| `Integration:DLQ:AutoDrainMaxBatch` | _{default 100}_ | |
| `TransformationPipeline:{MessageType}:{Stage}:enabled` | _{true/false}_ | Per message type |
| `SourceSystemConnector:ActiveAdapter` | _{StoredProcedure / RestApi}_ | |

### 5.8 Application Insights Alerts

| Alert Name | KQL Condition | Threshold | Channel | Status |
|-----------|-------------|-----------|---------|--------|
| InboundPollCapProximity | RecordCount ≥ 950 for 3 consecutive cycles | | Email + Teams | |
| DLQArrival | Any message dead-lettered | Any | Email + Teams | |
| CircuitBreakerOpened | State changes to OPEN | Any breaker | Email + Teams | |
| SequenceViolationBurst | >10 violations per hour per entity | | Email | |
| ETagConflictDetected | ETag conflict on cursor write | Any | PagerDuty (P1) | |

---

## Phase 6 — Validation & Go-Live Checklist

### 6.1 Unit Tests

| Component | Test | Status |
|-----------|------|--------|
| Outbound classifier | Each status value routes correctly | |
| Outbound classifier | Inbound-owned statuses are skipped | |
| CorrelationId registry | First-write-wins under concurrency | |
| CorrelationId registry | Recycled ID produces v2 with PreviousVersion link | |
| Idempotency gate | Duplicate insert returns 409, message dropped | |
| Transformation Stage 1 | Invalid input fails with DLQ route | |
| Transformation Stage 2 | Each XSLT map produces valid output | |
| Transformation Stage 4 | Invalid output fails with DLQ route | |
| Cursor advancement | CommittedCursor = TrueCursor - N | |
| ETag conflict | Conflict on cursor write raises critical alert | |

### 6.2 Integration Tests — Happy Path

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| _{MessageType}_NEW outbound end-to-end | ERP record → 3rd-party API → CorrelationId v1 created | |
| _{MessageType}_UPDATED outbound | ERP record → 3rd-party API → CorrelationId reused | |
| _{MessageType}_CANCELLED outbound | ERP record → 3rd-party API → CorrelationId CANCELLED | |
| _{Sequence Step 1}_ inbound end-to-end | 3rd-party poll → ERP write → Sequence step 1 marked | |
| _{Sequence Step 2}_ inbound (after step 1) | 3rd-party poll → ERP write → Sequence step 2 marked | |
| _{fill in remaining steps}_ | | |
| Full lifecycle (all steps) | All 6 steps complete → CorrelationId COMPLETED | |

### 6.3 Idempotency Tests

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Same outbound message submitted twice | Second submission dropped, no duplicate to 3rd party | |
| Same inbound systemId returned twice (overlap window) | Second occurrence dropped, no duplicate ERP write | |
| Service Bus message redelivered after consumer crash | Idempotency gate catches duplicate, no double write | |

### 6.4 Sequence Enforcement Tests

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Step 2 arrives before Step 1 | Requeued, processed after Step 1 completes | |
| Step 3 arrives before Steps 1+2 | Requeued twice, processed after Steps 1+2 | |
| Step N arrives, max retries exceeded | Dead-lettered, ops alert fired | |

### 6.5 Concurrency & Race Condition Tests

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| Two poll executions triggered simultaneously | Second acquires no lock, skips, logs warning | |
| Two concurrent CorrelationId generation attempts | Both return same CorrelationId (first-write-wins) | |
| Blob lease held, process crashes | Lock auto-released after 60s, next poll succeeds | |

### 6.6 Circuit Breaker Tests

| Scenario | Expected Outcome | Status |
|---------|-----------------|--------|
| CB-1: 5 consecutive delivery failures | Circuit opens, outbound consumer pauses | |
| CB-1: Cool-down expires | HALF-OPEN, probe request sent | |
| CB-1: Probe succeeds | Circuit closes, delivery-failures DLQ auto-drained | |
| CB-3 opens | Inbound delivery pauses, outbound continues unaffected | |

### 6.7 Performance Baseline

Establish before go-live:

| Metric | Baseline Value | SLA |
|--------|---------------|-----|
| Outbound end-to-end latency p50 | _{measure}_ | _{fill in}_ |
| Outbound end-to-end latency p95 | _{measure}_ | _{fill in}_ |
| Inbound end-to-end latency p50 | _{measure}_ | _{fill in}_ |
| Inbound end-to-end latency p95 | _{measure}_ | _{fill in}_ |
| Messages/hour throughput | _{measure}_ | ≥ _{fill in}_ |
| Poll cycle duration (avg) | _{measure}_ | < 5 min |

### 6.8 Go-Live Approval Criteria

- [ ] All Phase 6.1–6.6 tests passed
- [ ] Performance baseline established and within SLA
- [ ] All Key Vault secrets populated for production environment
- [ ] All App Configuration values verified for production
- [ ] Application Insights alerts confirmed active and tested
- [ ] On-call runbook completed (DLQ replay procedure documented)
- [ ] Rollback procedure documented and tested
- [ ] Sign-off obtained from: _{Integration Architect, ERP Team, 3rd-Party Team, Operations}_

---

## Phase 7 — Post-Implementation Feedback

> **Complete this section after go-live.** This is the seeds-of-future-accelerator section. It feeds Pattern Library amendments and eventual delivery accelerator construction.

### 7.1 What Did Not Fit This Template?

_{Describe any aspects of your implementation that the template did not accommodate. Be specific.}_

### 7.2 Which Sections Required the Most Design Effort?

| Section | Effort Level (H/M/L) | Why |
|---------|---------------------|-----|
| | | |

### 7.3 Which Patterns Needed Adaptation?

| Pattern (Library Section) | Adaptation Made | Reason |
|--------------------------|-----------------|--------|
| | | |

### 7.4 What Was Discovered During Implementation Not Covered by Design?

_{List surprises, edge cases, and integration behaviours not anticipated in the design phase.}_

### 7.5 Recommended Pattern Library Amendments

| Amendment | Description | Evidence | Priority |
|-----------|-------------|---------|----------|
| | | | |

### 7.6 Candidate Components for Future Code Scaffolding

| Component | Scaffolding Potential | Notes |
|-----------|----------------------|-------|
| | | |

### 7.7 Time Spent Per Phase (for Future Estimation)

| Phase | Estimated Days | Actual Days | Notes |
|-------|---------------|------------|-------|
| Phase 1: Discovery | | | |
| Phase 2: Design Decisions | | | |
| Phase 3: Domain Design | | | |
| Phase 4: Gap Analysis | | | |
| Phase 5: Implementation | | | |
| Phase 6: Validation | | | |
| **Total** | | | |