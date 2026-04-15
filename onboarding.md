---
title: Team Onboarding
description: Guide for new team members joining the Demo Bank payments team — access, tooling, codebase orientation, and first tasks
---

# Team Onboarding

Welcome to the Demo Bank Payments team. This page gets you from zero to your first pull request.

---

## Week 1 Checklist

### Day 1 – Access & Accounts

- [ ] GitHub access: ask `@tobias.reinholt` to add you to the `demobank/payments` team
- [ ] AWS SSO: request access via IT helpdesk ticket (mention "payments team, dev/staging access")
- [ ] Datadog: auto-provisioned on first login via SSO
- [ ] PagerDuty: ask `@tobias.reinholt` to add you to the rotation (shadow only for first 4 weeks)
- [ ] Jira: `https://jira.demobank.internal/projects/PAY` — request "Developer" role
- [ ] Slack: join `#payments-team`, `#deployments`, `#incidents`, `#payments-dev`
- [ ] 1Password: IT provides a team vault invite — staging credentials live here

### Day 2 – Local Dev Setup

```bash
# Clone both repos
git clone git@github.com:demobank/transfer-frontend.git
git clone git@github.com:demobank/transfer-service.git

# Frontend
cd transfer-frontend
nvm use          # uses .nvmrc
npm install
cp .env.example .env.local   # fill in values from 1Password: "local dev env"
npm run dev      # starts at http://localhost:5173

# Backend (requires Java 21 + Docker)
cd transfer-service
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
# Local profile uses an in-memory H2 DB + mock AML service
```

Verify setup: open `http://localhost:5173`, fill in the transfer form with a valid German IBAN, click Review. If you see the confirmation modal, you're set.

### Day 3–4 – Codebase Tour

Go through these docs in order:
1. [architecture.md](./architecture.md) — understand the system
2. [business-rules.md](./business-rules.md) — understand the domain
3. [api-reference.md](./api-reference.md) — understand the contract
4. [frontend-components.md](./frontend-components.md) — understand the UI layer
5. [testing-guide.md](./testing-guide.md) — understand how we test

Then: read the last 5 merged PRs on both repos to get a feel for code style and review culture.

### Day 5 – First Task

Pick a `good-first-issue` ticket from the Jira board. These are pre-scoped, low-risk changes. Pair with your buddy (assigned on day 1 by Tobias) if you're unsure about scope.

---

## Team Norms

| Topic | Norm |
|---|---|
| PR size | Keep PRs under 400 lines changed; split larger work |
| PR reviews | Two approvals required; one must be from a senior |
| Code style | Frontend: ESLint + Prettier (enforced by CI); Backend: Checkstyle |
| Commit messages | Conventional Commits format: `feat:`, `fix:`, `chore:`, etc. |
| Branch naming | `feat/<ticket-id>-short-description` or `fix/<ticket-id>-description` |
| Meetings | See [team-meetings.md](./team-meetings.md) for recurring calendar |
| On-call | Rotation starts after 4 weeks; always shadow first |

---

## Key People

| Name | Role | Slack |
|---|---|---|
| Tobias Reinholt | Payment Platform Lead | `@tobias.reinholt` |
| Lena Bauer | Product Owner | `@lena.bauer` |
| Mihail Ionescu | Senior Backend Engineer | `@mihail.ionescu` |
| Yuki Tanaka | Senior Frontend Engineer | `@yuki.tanaka` |
| Priya Sharma | QA Lead | `@priya.sharma` |
| Max Okonkwo | DevOps | `@max.okonkwo` |

---

## Useful Links

- Jira board: `https://jira.demobank.internal/projects/PAY`
- Figma designs: `https://figma.com/demobank-payments` (ask Lena for access)
- SonarQube: `https://sonar.demobank.internal`
- Grafana: `http://grafana.demobank.internal/d/transfer-api`
- Internal tech docs: this knowledge base

---

## Related Docs

- [team-meetings.md](./team-meetings.md) — recurring meeting schedule
- [team-directory.md](./team-directory.md) — broader team contacts
