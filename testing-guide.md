---
title: Testing Guide
description: Test strategy, tools, and test case catalogue for the Demo Bank SEPA Credit Transfer form
---

# Testing Guide

## Test Pyramid

```
         ╔══════════════╗
         ║   E2E / UI   ║  ← Playwright, ~30 tests, run on merge to main
         ╠══════════════╣
         ║ Integration  ║  ← Spring Boot Test + Testcontainers, ~150 tests
         ╠══════════════╣
         ║    Unit      ║  ← Jest (FE) + JUnit 5 (BE), ~500 tests
         ╚══════════════╝
```

CI runs all three layers on every pull request. E2E tests run against a dedicated staging environment with seeded test accounts.

---

## Test Accounts (Staging)

| Account ID | Type | Daily Limit | Notes |
|---|---|---|---|
| `TEST-RETAIL-001` | Retail | €10,000 | Standard account |
| `TEST-RETAIL-002` | Retail | €500 | Low-limit account for limit-exceeded tests |
| `TEST-BIZ-001` | Business | €500,000 | Business account |
| `TEST-AML-001` | Retail | €10,000 | Flagged account — triggers AML hold |
| `TEST-LOCKED-001` | Retail | — | Account locked — all transfers rejected |

Credentials are in the team vault under `staging/test-accounts`.

---

## Key Test Cases

### IBAN Validation

| # | Input | Expected result |
|---|---|---|
| T-01 | `DE89370400440532013000` | Valid, no error |
| T-02 | `GB29NWBK60161331926819` | Error: "Only German IBANs (DE) are supported" |
| T-03 | `DE00000000000000000000` | Error: invalid checksum |
| T-04 | `DE893704004405320130` (20 chars) | Error: wrong length |
| T-05 | `de89370400440532013000` (lowercase) | Auto-uppercased; treated as valid |
| T-06 | `DE89 3704 0044 0532 0130 00` (with spaces) | Spaces stripped; treated as valid |

### Amount Validation

| # | Input | Expected result |
|---|---|---|
| T-10 | `0,01` | Valid |
| T-11 | `0,00` | Error: amount too low |
| T-12 | `999.999.999,99` | Valid (system max) |
| T-13 | `1.000.000.000,00` | Error: exceeds system limit |
| T-14 | `10.001,00` (TEST-RETAIL-001, limit €10k) | Error: daily limit exceeded |
| T-15 | `-50,00` | Error: negative not allowed |
| T-16 | `abc` | Error: non-numeric |

### Happy Path (E2E)

| # | Scenario | Steps |
|---|---|---|
| E-01 | Successful retail transfer | Login → fill form → validate → SCA → confirm → success page |
| E-02 | Successful business transfer | Same flow with TEST-BIZ-001 |
| E-03 | Retry after network error | Simulate 500 on submit → retry → success |

### Edge Cases

| # | Scenario |
|---|---|
| E-10 | Double-click on "Confirm" — only one transfer created (idempotency) |
| E-11 | Session expires during SCA — user redirected to login, form data preserved |
| E-12 | AML hold — user sees generic review message, no transfer ID shown |
| E-13 | Max character limits — all fields at exact max length, form submits successfully |

---

## Running Tests Locally

```bash
# Frontend unit tests
cd frontend
npm test

# Frontend tests with coverage
npm run test:coverage

# Backend unit + integration tests
cd backend
./mvnw test

# E2E tests (requires staging credentials in .env.local)
cd e2e
npx playwright test

# E2E tests — specific file
npx playwright test tests/transfer-form.spec.ts

# E2E tests — headed (visible browser)
npx playwright test --headed
```

---

## Test Data Generation

Use the seeding script to generate one-time test transfers in staging:

```bash
cd backend/scripts
./seed-test-data.sh --account TEST-RETAIL-001 --count 5
```

Do **not** run seeding scripts against production.

---

## Coverage Targets

| Layer | Target | Current |
|---|---|---|
| Frontend unit | 80% branch coverage | ~83% |
| Backend unit | 90% line coverage | ~91% |
| Integration | All happy paths + top 10 error paths | Covered |
| E2E | All user-facing flows | Covered |

Coverage reports are published to the internal SonarQube instance after each CI run.

---

## Related Docs

- [business-rules.md](./business-rules.md) — rules that test cases T-01–T-16 are derived from
- [api-reference.md](./api-reference.md) — error codes tested in integration layer
- [frontend-components.md](./frontend-components.md) — component behaviour under test
