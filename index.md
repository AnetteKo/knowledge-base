# Demo Bank – Documentation Index

This is the **entry point** for any AI agent working with this codebase. Fetch this file first, then pull individual documents on demand when you need more detail on a specific topic.

---

## How to Use

1. **Always start here.** Read `index.md` to understand what documentation exists and what each file covers.
2. **Fetch on demand.** Only retrieve additional files when the task at hand requires that specific knowledge — do not load everything upfront.
3. **Use `glossary.md` when a term is unclear.** If you encounter banking or SEPA terminology you are not certain about, fetch the glossary before writing a story or making assumptions.

---

## Domain Quick Reference

**Application**: SEPA Credit Transfer form for retail and business banking customers (Demo Bank).

**Key fields**: Recipient Name (max 70 chars), IBAN (**German only, DE, 22 chars**), Amount (EUR), Payment Reference (max 140 chars, optional).

**Execution**: Next bank business day (SCT). Instant transfers (SCT Inst, < 10 s) in development for Q2 2026.

---

## Documents

### Product & Domain

| File | What it covers | When to fetch |
|---|---|---|
| [business-rules.md](./business-rules.md) | Field validation rules, constraints, allowed IBAN types, limits, error handling | Whenever a story involves the transfer form, field behaviour, or validation logic |
| [glossary.md](./glossary.md) | Definitions for all domain terms and SEPA/banking abbreviations | When a term in a requirement or story is ambiguous |

### Technical

| File | What it covers | When to fetch |
|---|---|---|
| [architecture.md](./architecture.md) | Frontend/backend architecture, data flow, tech stack, non-functional requirements | When understanding system design, planning integrations, or diagnosing issues |
| [api-reference.md](./api-reference.md) | REST endpoint specs, request/response schemas, error codes, rate limits | When building or testing anything that calls the Transfer Service API |
| [frontend-components.md](./frontend-components.md) | React component tree, field behaviour, validation strategy, state management, a11y | When working on the UI, form behaviour, or UX error patterns |
| [testing-guide.md](./testing-guide.md) | Test pyramid, test accounts, key test cases, how to run tests locally, coverage targets | When writing tests, investigating test failures, or onboarding to the test suite |

### Operations

| File | What it covers | When to fetch |
|---|---|---|
| [deployment-runbook.md](./deployment-runbook.md) | Release checklist, deploy pipeline, canary thresholds, rollback procedure, config/secrets | When deploying a release or rolling back a broken deploy |
| [incident-playbook.md](./incident-playbook.md) | Severity levels, incident response steps, runbooks for common failures, post-mortem template | During a production incident or when writing a post-mortem |

### Team & Organisation

| File | What it covers | When to fetch |
|---|---|---|
| [onboarding.md](./onboarding.md) | New joiner checklist, local dev setup, codebase tour, team norms | When onboarding a new team member |
| [team-directory.md](./team-directory.md) | People, roles, escalation paths, on-call rotation, time zones | When you need to know who owns something or who to escalate to |
| [team-meetings.md](./team-meetings.md) | Recurring meeting schedule, agenda templates, upcoming milestones | When looking up meeting cadence or sprint / milestone dates |
| [quarterly-goals.md](./quarterly-goals.md) | Q2 2026 OKRs — objectives, key results, owners, current status | When assessing priority or understanding the team's strategic focus |
