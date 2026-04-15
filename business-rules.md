---
title: Business Rules & Validation
description: Business rules and field constraints for the Demo Bank SEPA transfer form
---

# Business Rules & Validation

## Recipient Name

- Required
- Max 70 characters
- Alphanumeric, spaces, `-`, `.`, `,`, `'`, `/`, `+` only

## IBAN

- Required
- **Only German IBANs accepted** (must start with `DE`; exactly 22 characters)
- Modulo-97 checksum must be valid
- Displayed with spaces in groups of 4 (cosmetic); stored and transmitted without spaces
- Non-German or invalid IBANs are rejected with an inline error

## Amount

- Required; currency is always EUR
- Minimum: €0.01
- Maximum: €999,999,999.99 (system limit; individual daily limits may be lower)
- Default daily limit for retail customers: €10,000
- No negative values, zero, or non-numeric input

## Payment Reference

- Optional
- Max 140 characters
- Common use: invoice numbers, rent, order references

## Execution Date

- Always the next bank business day after submission
- No future-dating or backdating supported

## Error & Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Non-DE IBAN | Inline error: "Only German IBANs (DE) are supported" |
| Invalid IBAN checksum | Inline error; block submission |
| Amount above daily limit | Error: "Transfer amount exceeds your daily limit of €X,XXX" |
| Network/API error | Error banner shown; form data preserved; retry allowed |
| Double submission | Disable submit button during in-flight request |
