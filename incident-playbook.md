---
title: Incident Playbook
description: Structured response procedures for common production incidents affecting the SEPA transfer form
---

# Incident Playbook

## Severity Levels

| Severity | Definition | Response time | Example |
|---|---|---|---|
| **P1** | Full transfer service outage; customers cannot send money | 15 min | Transfer API returning 503 |
| **P2** | Significant degradation; >5% of transfers failing | 30 min | AML screening down |
| **P3** | Partial issue; edge-case failures or UI glitch | 4 h | IBAN format error not displayed |
| **P4** | Minor issue; no immediate customer impact | Next sprint | Wrong character count shown |

---

## Incident Response Steps

1. **Acknowledge** the PagerDuty alert within SLA
2. **Join** `#incident-<date>` Slack channel (auto-created by PagerDuty)
3. **Assess** severity using the table above
4. **Communicate** initial status in `#incident-channel` and update the status page
5. **Diagnose** using the runbooks below
6. **Mitigate** (rollback, config change, feature flag)
7. **Verify** via smoke tests and dashboards
8. **Resolve** PagerDuty alert, close status page incident
9. **Post-mortem** scheduled within 48 h for P1/P2

---

## Runbook: Transfer API Down (P1)

**Symptoms:** `POST /transfers` returning 503 or timing out; customer complaints.

**Steps:**
1. Check pod health:
   ```bash
   kubectl get pods -n payments -l app=transfer-service
   ```
2. Check recent deployments:
   ```bash
   kubectl rollout history deployment/transfer-service -n payments
   ```
3. If recent deploy — rollback immediately (see [deployment-runbook.md](./deployment-runbook.md))
4. Check RDS connection pool:
   - Grafana: `transfer-service → DB connection pool` panel
   - If exhausted: restart pods (temporary relief) then investigate root cause
5. Check upstream STEP2 endpoint availability
6. If no root cause found, escalate to DevOps (`#infra-oncall`) and payment platform lead

---

## Runbook: AML Screening Timeout (P2)

**Symptoms:** Transfers stuck in `PENDING` longer than 10 minutes; AML timeout rate spike in Grafana.

**Steps:**
1. Check AML service health: `curl https://aml.demobank.internal/health`
2. If AML service is down:
   - Notify Compliance team immediately (regulatory requirement to document)
   - Do **not** disable AML screening to restore service — escalate to Compliance
3. If AML service is healthy but slow:
   - Increase AML timeout threshold via Parameter Store (temporary):
     `/demobank/transfer/aml-timeout-ms` → increase from 500 to 2000
   - Restart transfer service pods to pick up new config
4. Transfers stuck in `PENDING` will be retried automatically on AML recovery

---

## Runbook: Daily Limit Errors Spiking (P3)

**Symptoms:** Sharp increase in `DAILY_LIMIT_EXCEEDED` errors; unusual traffic pattern.

**Steps:**
1. Check if this is expected (payday, end of quarter — legitimate spike)
2. If unexpected: check for scripted/automated abuse via Datadog APM (request patterns)
3. If fraud suspected: escalate to AML/Fraud team immediately; do not change limits
4. If legitimate traffic: no action needed; review if default limits need adjustment

---

## Runbook: IBAN Validation Rejecting Valid IBANs (P2)

**Symptoms:** Customer support reports; valid German IBANs getting `IBAN_INVALID_CHECKSUM` error.

**Steps:**
1. Reproduce with a known-good IBAN (e.g. `DE89370400440532013000`)
2. Check if a recent deploy changed the IBAN validation library or logic
3. If reproducible → rollback the latest deploy
4. Collect affected customer IBANs from support tickets (do not log full IBANs in Slack)
5. After fix: process any failed transfers manually with finance team

---

## Status Page

Update [status.demobank.com](https://status.demobank.com) for any P1/P2 incident:
- Set component "SEPA Transfers" to **Degraded Performance** or **Major Outage**
- Post an incident update every 30 minutes until resolved
- Use plain language — avoid technical jargon; customers read this

---

## Post-Mortem Template

```
## Incident: <title>
**Date:** YYYY-MM-DD
**Severity:** P1 / P2
**Duration:** X hours Y minutes
**Author:** <name>

## Summary
One paragraph describing what happened and its impact.

## Timeline
- HH:MM – Alert fired
- HH:MM – On-call acknowledged
- HH:MM – Root cause identified
- HH:MM – Mitigation applied
- HH:MM – Service restored

## Root Cause
What broke and why.

## Contributing Factors
What made this worse or harder to detect.

## Action Items
| Action | Owner | Due |
|---|---|---|
| | | |

## Lessons Learned
What went well, what didn't.
```

Post-mortems are stored in the `postmortems/` folder in this repo and linked from the relevant incident ticket.

---

## Related Docs

- [deployment-runbook.md](./deployment-runbook.md) — rollback steps
- [architecture.md](./architecture.md) — system topology for diagnosis
