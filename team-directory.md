---
title: Team Directory
description: People, roles, and responsibilities across the Demo Bank Payments team and adjacent stakeholders
---

# Team Directory

## Core Payments Team

| Name | Role | Focus area | Slack | Location |
|---|---|---|---|---|
| **Tobias Reinholt** | Payment Platform Lead | Architecture, tech strategy, on-call escalation | `@tobias.reinholt` | Frankfurt (hybrid) |
| **Lena Bauer** | Product Owner | Roadmap, requirements, stakeholder mgmt | `@lena.bauer` | Frankfurt (hybrid) |
| **Mihail Ionescu** | Senior Backend Engineer | Transfer Service, AML integration | `@mihail.ionescu` | Remote (Bucharest) |
| **Yuki Tanaka** | Senior Frontend Engineer | React SPA, Design System, accessibility | `@yuki.tanaka` | Remote (Tokyo) |
| **Priya Sharma** | QA Lead | Test strategy, E2E automation, quality gates | `@priya.sharma` | Frankfurt (hybrid) |
| **Jonas Kraft** | Backend Engineer | API development, Flyway migrations | `@jonas.kraft` | Frankfurt (office) |
| **Amara Diallo** | Frontend Engineer | Form components, UX implementation | `@amara.diallo` | Remote (Paris) |
| **Max Okonkwo** | DevOps / Platform Engineer | CI/CD, Kubernetes, AWS infrastructure | `@max.okonkwo` | Frankfurt (hybrid) |

---

## Adjacent Teams & Key Contacts

### Compliance & AML

| Name | Role | Contact |
|---|---|---|
| **Dr. Sabine Hoffmann** | Chief Compliance Officer | `@sabine.hoffmann` (Slack); direct only for P1 AML issues |
| **Rolf Becker** | AML Operations Lead | `@rolf.becker`; contact for AML hold queries |

### Information Security

| Name | Role | Contact |
|---|---|---|
| **Carlo Esposito** | AppSec Lead | `@carlo.esposito`; required reviewer for auth/payment flow changes |
| **Security team** | General | `#security-reviews` Slack channel for review requests |

### Infrastructure / SRE

| Name | Role | Contact |
|---|---|---|
| **Keiko Yamamoto** | SRE Lead | `@keiko.yamamoto`; escalation for infra P1 |
| **DevOps on-call** | Rotating | PagerDuty: "Infrastructure" service |

### Product & Design

| Name | Role | Contact |
|---|---|---|
| **Felix Wagner** | Head of Product – Payments | `@felix.wagner` |
| **Chiara Romano** | UX Designer | `@chiara.romano`; Figma designs owner |

### External Contacts

| Organisation | Contact | When to use |
|---|---|---|
| **EPC (clearing support)** | support@epc-serviceline.eu | SEPA clearing incidents, STEP2 issues |
| **AWS Support** | via AWS Console (Business Support) | Infrastructure outages, RDS issues |
| **Datadog Support** | support.datadoghq.com | Monitoring platform issues |

---

## Escalation Paths

```
Production issue →
  1. On-call engineer (PagerDuty)
  2. Tobias Reinholt (platform lead)
  3. Max Okonkwo (infra)
  4. Keiko Yamamoto (SRE lead)
  5. Head of Payments (exec escalation)

AML / Compliance issue →
  1. Tobias Reinholt
  2. Rolf Becker (AML Ops)
  3. Dr. Sabine Hoffmann (CCO)

Security incident →
  1. Carlo Esposito (AppSec)
  2. CISO on-call (via PagerDuty "Security" service)
```

---

## On-Call Rotation

The on-call rotation covers the Transfer Service and all payment infrastructure. Schedule is in PagerDuty under the "Payments" service.

- Rotation: weekly, Monday 09:00 → next Monday 09:00
- Handover meeting: Monday 09:00 (15 min, Zoom)
- Shadow period: 4 weeks before going primary on-call

Current on-call schedule visible in `#payments-team` Slack channel topic and PagerDuty.

---

## Working Hours & Time Zones

The team spans CET (Frankfurt, Paris), EET (Bucharest), and JST (Tokyo). Core overlap hours: **09:00–11:00 CET**.

- Daily standup: 09:15 CET — covers all locations during working hours
- Async-first culture for non-urgent decisions
- Yuki Tanaka: Slack responses expected during JST business hours (CET: 01:00–10:00)

---

## Related Docs

- [onboarding.md](./onboarding.md) — getting started as a new team member
- [team-meetings.md](./team-meetings.md) — recurring meetings
