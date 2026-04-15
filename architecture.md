---
title: System Architecture
description: Technical architecture of the Demo Bank SEPA Credit Transfer form — frontend, backend, integrations, and data flow
---

# System Architecture

## Overview

The SEPA Credit Transfer form is a web-based single-page application embedded in the Demo Bank online banking portal. It follows a thin-client architecture: all business logic and validation runs on the backend; the frontend enforces only UX-level constraints (character limits, format masks).

---

## Component Diagram

```
Browser (SPA)
    │
    │  HTTPS / REST
    ▼
API Gateway  ─────────────────────────────────────────────────┐
    │                                                          │
    ▼                                                          ▼
Transfer Service                                       Auth Service (SCA)
    │                                                          │
    ├── Validation Engine (business-rules.md)                  │
    ├── Fraud / AML screening                                  │
    └── Payment Rail Adapter                                   │
            │                                                  │
            ▼                                                  │
     SEPA Clearing (EPC network)                               │
                                                               ▼
                                                     Customer Identity Store
```

---

## Frontend

| Property | Value |
|---|---|
| Framework | React 18 |
| State management | Zustand |
| Form library | React Hook Form + Zod schema |
| Design system | Demo Bank UI Kit (internal) |
| Build tool | Vite |
| Hosting | CDN-backed S3 bucket (EU-WEST-1) |

**Key screens:**
1. Transfer form (IBAN, amount, reference, recipient name)
2. Review & confirm modal (SCA challenge injected here)
3. Success / error result page

---

## Backend – Transfer Service

| Property | Value |
|---|---|
| Language | Java 21 (Spring Boot 3) |
| Protocol | REST JSON over HTTPS (TLS 1.3) |
| Auth | OAuth 2.0 Bearer token (issued by Auth Service) |
| Deployment | Kubernetes (EKS), 3 replicas minimum |
| Database | PostgreSQL 16 (RDS Multi-AZ) |

**Responsibilities:**
- IBAN validation (format + MOD-97 checksum)
- Daily limit enforcement per customer tier
- Duplicate detection (idempotency key per submission)
- AML/sanctions screening (async, pre-clearance)
- ISO 20022 message construction (pacs.008)
- Submission to STEP2 clearing via SWIFT FileAct

---

## Auth & SCA

Strong Customer Authentication is required before every transfer (PSD2 Art. 97). The auth service supports:
- Push notification (app-based OTP)
- SMS OTP (fallback)
- FIDO2 hardware key (optional, business customers)

SCA challenge is triggered **after** the user reviews the transfer summary, before final submission.

---

## Data Flow

```
1. User fills form → client-side format validation (UX only)
2. User clicks "Review" → POST /transfers/validate (dry-run, no side effects)
3. Backend returns validation result (errors or summary)
4. SCA challenge initiated → user authenticates
5. User confirms → POST /transfers (with idempotency key)
6. Transfer Service creates DB record (status: PENDING)
7. AML screening (sync, < 500 ms p99 target)
8. ISO 20022 pacs.008 message built and queued
9. Next batch window → message sent to STEP2 clearing
10. Clearing acknowledgement → status updated to SUBMITTED
11. D+1: settlement confirmation → status SETTLED
```

---

## Non-Functional Requirements

| Requirement | Target |
|---|---|
| Availability | 99.9% (monthly) |
| Validate endpoint p95 latency | < 300 ms |
| Submit endpoint p95 latency | < 800 ms |
| Max concurrent users | 5,000 |
| Data residency | EU only |
| Audit log retention | 10 years (regulatory) |

---

## Related Docs

- [business-rules.md](./business-rules.md) — validation constraints
- [api-reference.md](./api-reference.md) — endpoint specification
- [deployment-runbook.md](./deployment-runbook.md) — release & deploy process
