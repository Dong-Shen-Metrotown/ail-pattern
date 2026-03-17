# Azure Integration Pattern Library

A reusable design reference for bidirectional, polling-based enterprise application integration middleware built on Azure Integration Services.

---

## What Is This?

This repository contains a three-document design reference system derived from a fully specified Azure integration architecture. It captures infrastructure patterns proven through rigorous design — including concurrency control, idempotency, message sequencing, error handling, observability, and security — in a form that future integration projects can reuse without re-litigating foundational decisions.

---

## The Three Documents

| Document | File | Purpose | When to Read |
|----------|------|---------|--------------|
| **1. Integration Pattern Library** | `docs/01-integration-pattern-library.md` | Permanent reference — the "why" behind every infrastructure decision | Before starting any new integration project |
| **2. Implementation Template** | `docs/02-implementation-template.md` | Per-project delivery worksheet | When starting a new implementation |
| **3. Worked Example** | `docs/03-worked-example-shipment-logistics.md` | Document 2 fully completed for ERP Shipment/Logistics | When you need a concrete reference while filling Document 2 |

---

## How to Start a New Integration Project

1. **Read** Document 1 (Pattern Library) in full — understand what is already designed for you
2. **Copy** Document 2 (Implementation Template) and rename it: `docs/implementations/{your-domain}-implementation.md`
3. **Fill in** Phase 1 (Discovery) before writing any code
4. **Reference** Document 3 (Worked Example) for concrete examples of each section
5. **Complete** Phases 2–6 before go-live
6. **Fill in** Phase 7 within 30 days of go-live — this feeds future Pattern Library improvements

---

## What Changes Between Implementations

The following are the only sections that require fresh design work per implementation:

| Section | What Changes |
|---------|-------------|
| Phase 3.1 | Business entity name, ID format, recycling rules, CorrelationId format |
| Phase 3.2 | Status value enumeration and ownership classification |
| Phase 3.3 | Outbound message types, API endpoints, XSLT map names |
| Phase 3.4 | Inbound message types, ERP write targets, XSLT map names |
| Phase 3.5 | Inbound business sequence steps and prerequisite rules |
| Phase 3.6 | Domain-specific table names and fields |
| Phase 3.7 | XSLT map inventory |

Everything else follows the patterns in Document 1 — configure values, do not redesign the patterns.

---

## How to Contribute a New Pattern

Patterns are promoted to Document 1 through a formal amendment process:

1. Complete Phase 7 (Post-Implementation Feedback) in your implementation document
2. Identify the candidate pattern in Section 7.5 (Recommended Pattern Library Amendments)
3. Submit a pull request adding the pattern to the `PROPOSED AMENDMENTS` section of Document 1
4. The integration architecture team reviews and approves
5. On approval: pattern is promoted to a new numbered section, `PROPOSED AMENDMENTS` entry is removed, changelog is updated

**Rule:** No pattern is promoted from a single implementation. Minimum two confirmed implementations required.

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-03-17 | Initial release — ERP Shipment/Logistics integration |