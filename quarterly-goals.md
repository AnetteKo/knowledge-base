---
title: Quarterly Goals – Q2 2026
description: OKRs and key results for the Demo Bank Payments team, April–June 2026
---

# Quarterly Goals – Q2 2026

Period: **2026-04-01 to 2026-06-30**

---

## Objective 1: Launch Instant Payments (SCT Inst)

**Why:** Competitor banks offer real-time transfers; we are losing retail and SME customers who need same-day payment capability. SCT Inst is the SEPA standard for instant transfers (< 10 seconds).

| Key Result | Target | Status |
|---|---|---|
| SCT Inst MVP live in production (basic send flow) | 2026-05-31 | In progress |
| Transfer success rate ≥ 99.5% in first 2 weeks post-launch | ≥ 99.5% | Not started |
| p95 end-to-end transfer latency (submit → settled) | < 8 seconds | In progress |
| 0 compliance findings in pre-launch security review | 0 | Not started |

**Owner:** Tobias Reinholt  
**Epic:** [PAY-1200 – SCT Inst MVP](https://jira.demobank.internal/projects/PAY/epics/1200)

---

## Objective 2: Improve Transfer Form Conversion

**Why:** Analytics show 23% of users who start the transfer form abandon before submission. Exit survey data points to confusing error messages and unclear IBAN validation feedback.

| Key Result | Target | Current |
|---|---|---|
| Reduce form abandonment rate | < 15% | 23% |
| Reduce "IBAN validation" CS tickets | –40% vs Q1 | — |
| Increase CSAT score for payment flow | ≥ 4.2 / 5.0 | 3.8 / 5.0 |

**Owner:** Lena Bauer + Yuki Tanaka  
**Epic:** [PAY-1185 – Form UX improvements](https://jira.demobank.internal/projects/PAY/epics/1185)

Key initiatives:
- Redesign IBAN error messages (A/B test planned for Sprint 48)
- Add progress indicator to multi-step flow
- Improve mobile keyboard handling for amount field

---

## Objective 3: Reduce Operational Toil

**Why:** The team spends ~15% of sprint capacity on manual tasks (deployment verification, DB migration checks, on-call false positives). Reducing this frees capacity for feature work.

| Key Result | Target | Current |
|---|---|---|
| Reduce on-call pages that require manual intervention | < 5 / month | ~18 / month |
| Automate post-deploy smoke test (no manual step) | Done by 2026-05-15 | In progress |
| Reduce average deployment lead time (commit → production) | < 2 hours | ~4.5 hours |

**Owner:** Max Okonkwo + Mihail Ionescu  
**Epic:** [PAY-1195 – Engineering excellence](https://jira.demobank.internal/projects/PAY/epics/1195)

---

## Objective 4: Strengthen Test Coverage and Quality

**Why:** Two production incidents in Q1 were caused by regressions in areas without adequate test coverage (AML timeout handling, IBAN whitespace normalisation).

| Key Result | Target | Current |
|---|---|---|
| Backend integration test coverage | ≥ 90% of API paths | ~72% |
| E2E suite covers all P1/P2 incident scenarios | 100% of Q1 incidents | 60% |
| Zero P1/P2 incidents caused by regression | 0 | — (Q2 target) |

**Owner:** Priya Sharma  
**Epic:** [PAY-1190 – Test hardening](https://jira.demobank.internal/projects/PAY/epics/1190)

---

## OKR Health Check Schedule

| Date | Type | Forum |
|---|---|---|
| 2026-04-30 | Q1 retro + Q2 kickoff | All-hands |
| 2026-05-28 | Mid-quarter check-in | Sprint review |
| 2026-06-25 | Q2 final review + scoring | All-hands |

---

## OKR Scoring

At quarter end each key result is scored 0.0–1.0:
- **0.7–1.0** = strong progress (green)
- **0.4–0.6** = partial progress (yellow) — reflect in retro
- **< 0.4** = missed (red) — root cause required for Q3 planning

Target average score: ≥ 0.7 across all KRs.

---

## Related Docs

- [team-meetings.md](./team-meetings.md) — OKR check-in cadence
- [architecture.md](./architecture.md) — SCT Inst technical context
