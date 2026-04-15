---
title: Deployment Runbook
description: Step-by-step instructions for deploying the SEPA transfer form — release checklist, rollback procedure, and environment overview
---

# Deployment Runbook

## Environments

| Environment | URL | Purpose | Deploy trigger |
|---|---|---|---|
| `dev` | `transfer-dev.demobank.internal` | Feature development, fast iteration | Push to any feature branch |
| `staging` | `transfer-staging.demobank.internal` | QA, E2E tests, stakeholder review | Merge to `main` |
| `production` | `transfer.demobank.com` | Live customers | Manual approval gate in CI |

---

## Release Process

### 1. Pre-release checklist

- [ ] All tickets in the release milestone are merged and closed
- [ ] E2E test suite passes on `staging` (link CI run in release ticket)
- [ ] No open severity-1 or severity-2 bugs in the release scope
- [ ] Security review completed (if changes touch auth, IBAN handling, or AML flow)
- [ ] Release notes drafted and reviewed by PO
- [ ] On-call engineer notified (at least 24 h before production deploy)

### 2. Trigger production deploy

```bash
# Tag the release commit
git tag -a v2.14.0 -m "Release 2.14.0 – daily limit UI improvements"
git push origin v2.14.0
```

Pushing the tag triggers the CI production pipeline. The pipeline:
1. Runs all tests against the tagged commit
2. Builds Docker images and pushes to ECR
3. Pauses at the **approval gate** (requires sign-off from two engineers)
4. Runs a canary deploy: 10% of traffic for 15 minutes
5. Monitors error rate and p95 latency (auto-abort thresholds below)
6. Promotes to 100% if health checks pass

### 3. Post-deploy verification

Run smoke tests against production (read-only, no real transfers):

```bash
cd e2e
ENVIRONMENT=production npx playwright test tests/smoke.spec.ts
```

Check the dashboards:
- [Transfer API latency – Grafana](http://grafana.demobank.internal/d/transfer-api)
- [Error rate – Grafana](http://grafana.demobank.internal/d/transfer-errors)
- [Logs – Datadog](http://datadog.demobank.internal)

---

## Canary Auto-Abort Thresholds

If any of the following are breached during the canary window, the deploy is automatically rolled back:

| Metric | Threshold |
|---|---|
| HTTP 5xx error rate | > 0.5% |
| `POST /transfers` p95 latency | > 1,500 ms |
| `POST /transfers/validate` p95 latency | > 600 ms |
| AML screening timeout rate | > 1% |

---

## Rollback Procedure

### Automatic rollback (canary abort)

CI handles this automatically. No manual action needed. The previous image tag stays active. Notify the team in `#deployments` Slack channel.

### Manual rollback (post full deploy)

```bash
# Find the previous image tag
aws ecr describe-images --repository-name demobank/transfer-service \
  --query 'sort_by(imageDetails,&imagePushedAt)[-2].imageTags[0]'

# Trigger rollback pipeline (sets the previous image tag in Kubernetes)
./scripts/rollback.sh --service transfer-service --tag v2.13.1
```

Rollback typically completes within 3 minutes. Verify with smoke tests.

---

## Configuration & Secrets

Configuration is managed via AWS Parameter Store. The transfer service reads config at startup; a config change requires a pod restart (not a full redeploy).

| Parameter path | Description |
|---|---|
| `/demobank/transfer/daily-limit-retail` | Default retail daily limit (EUR cents) |
| `/demobank/transfer/daily-limit-business` | Default business daily limit (EUR cents) |
| `/demobank/transfer/aml-timeout-ms` | AML screening timeout |
| `/demobank/transfer/step2-endpoint` | STEP2 clearing endpoint URL |

Secrets (database credentials, API keys) are stored in AWS Secrets Manager and injected as environment variables via the pod spec.

---

## Database Migrations

Migrations run automatically on service startup via Flyway. Migration files live in `backend/src/main/resources/db/migration/`.

Rules:
- Migrations must be backward-compatible (no destructive column changes without a multi-phase approach)
- Test migration against a production-size data snapshot in staging before release
- Include a rollback script for every migration in `db/rollback/`

---

## On-Call Contacts

| Role | Who | Contact |
|---|---|---|
| Primary on-call | Rotating (see PagerDuty schedule) | PagerDuty alert |
| Payment platform lead | Tobias Reinholt | Slack: `@tobias.reinholt` |
| Infrastructure | DevOps team | Slack: `#infra-oncall` |
| SEPA clearing issues | External: EPC support | support@epc-serviceline.eu |

---

## Related Docs

- [architecture.md](./architecture.md) — infrastructure topology
- [incident-playbook.md](./incident-playbook.md) — what to do when things break
