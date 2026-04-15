---
title: API Reference – Transfer Service
description: REST endpoint specification for the Demo Bank SEPA Credit Transfer form backend
---

# API Reference – Transfer Service

Base URL: `https://api.demobank.internal/v1`

All requests require `Authorization: Bearer <token>` and `Content-Type: application/json`.

---

## POST /transfers/validate

Dry-run validation. No payment is created. Use this to surface field errors before the user reaches the SCA step.

**Request body**

```json
{
  "recipientName": "Maria Mustermann",
  "iban": "DE89370400440532013000",
  "amountEurCents": 15000,
  "reference": "Invoice #2024-042"
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `recipientName` | string | Yes | Max 70 chars |
| `iban` | string | Yes | DE only, 22 chars, no spaces |
| `amountEurCents` | integer | Yes | Minimum 1 (= €0.01) |
| `reference` | string | No | Max 140 chars |

**Response 200 – valid**

```json
{
  "valid": true,
  "executionDate": "2026-04-16",
  "dailyLimitRemainingEurCents": 850000
}
```

**Response 422 – validation errors**

```json
{
  "valid": false,
  "errors": [
    {
      "field": "iban",
      "code": "IBAN_NOT_DE",
      "message": "Only German IBANs (DE) are supported"
    }
  ]
}
```

---

## POST /transfers

Submit a transfer. Requires a valid SCA token in the header.

**Headers**

| Header | Value |
|---|---|
| `Authorization` | `Bearer <access_token>` |
| `X-SCA-Token` | SCA challenge response token |
| `Idempotency-Key` | UUID v4, client-generated |

**Request body** — same schema as `/transfers/validate`

**Response 201 – accepted**

```json
{
  "transferId": "txn_01HZ9K2BXQK3P4W5NMVR0Y",
  "status": "PENDING",
  "executionDate": "2026-04-16",
  "createdAt": "2026-04-15T14:32:00Z"
}
```

**Response 409 – duplicate** (same `Idempotency-Key`)

```json
{
  "error": "DUPLICATE_REQUEST",
  "existingTransferId": "txn_01HZ9K2BXQK3P4W5NMVR0Y"
}
```

**Response 403 – daily limit exceeded**

```json
{
  "error": "DAILY_LIMIT_EXCEEDED",
  "limitEurCents": 1000000,
  "usedEurCents": 980000
}
```

---

## GET /transfers/{transferId}

Retrieve status of a previously submitted transfer.

**Response 200**

```json
{
  "transferId": "txn_01HZ9K2BXQK3P4W5NMVR0Y",
  "status": "SETTLED",
  "recipientName": "Maria Mustermann",
  "iban": "DE89370400440532013000",
  "amountEurCents": 15000,
  "reference": "Invoice #2024-042",
  "executionDate": "2026-04-16",
  "settledAt": "2026-04-16T09:14:22Z"
}
```

**Transfer status values**

| Status | Meaning |
|---|---|
| `PENDING` | Accepted, awaiting AML clearance |
| `SUBMITTED` | Sent to STEP2 clearing |
| `SETTLED` | Funds credited to recipient (D+1) |
| `REJECTED` | Rejected by clearing or AML |
| `FAILED` | Technical failure; may retry |

---

## Error Codes

| Code | HTTP | Description |
|---|---|---|
| `IBAN_NOT_DE` | 422 | Non-German IBAN provided |
| `IBAN_INVALID_CHECKSUM` | 422 | MOD-97 checksum failed |
| `AMOUNT_BELOW_MIN` | 422 | Amount less than €0.01 |
| `AMOUNT_ABOVE_SYSTEM_LIMIT` | 422 | Amount exceeds €999,999,999.99 |
| `DAILY_LIMIT_EXCEEDED` | 403 | Customer daily limit reached |
| `DUPLICATE_REQUEST` | 409 | Idempotency key already used |
| `SCA_REQUIRED` | 401 | Missing or expired SCA token |
| `SCA_FAILED` | 403 | SCA challenge response invalid |
| `AML_HOLD` | 451 | Transfer held for AML review |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## Rate Limits

| Endpoint | Limit |
|---|---|
| `POST /transfers/validate` | 20 req / min per customer |
| `POST /transfers` | 5 req / min per customer |
| `GET /transfers/{id}` | 60 req / min per customer |
