---
title: Frontend Components
description: Overview of React components, form behaviour, UX patterns, and accessibility requirements for the SEPA transfer form
---

# Frontend Components

## Component Tree

```
<TransferPage>
  <TransferForm>
    <RecipientNameField />
    <IBANField />            ← format mask + inline validation
    <AmountField />          ← currency input, EUR only
    <ReferenceField />       ← optional
    <SubmitButton />
  </TransferForm>

  <ReviewModal>             ← shown after successful /validate call
    <TransferSummary />
    <SCAChallenge />        ← injected by Auth Service
    <ConfirmButton />
  </ReviewModal>

  <ResultPage>             ← success or error state
    <SuccessBanner />
    <ErrorBanner />
    <RetryButton />         ← only on retryable errors
  </ResultPage>
</TransferPage>
```

---

## Field Behaviour

### RecipientNameField

- Max 70 characters (counter shown after 50 chars used)
- No format mask
- Trim leading/trailing whitespace on blur

### IBANField

- Input accepts free text; spaces are allowed while typing for readability
- On blur: strip spaces, uppercase, validate format client-side (starts with `DE`, 22 chars)
- Display format: `DE89 3704 0044 0532 0130 00` (groups of 4 after country code)
- Storage / API format: no spaces (`DE89370400440532013000`)
- Inline error appears immediately on blur; clears on any keystroke

### AmountField

- Currency symbol `€` is a static prefix
- Decimal separator: comma (`,`) per German locale convention in UI; dot (`.`) in API payload
- Two decimal places enforced
- Paste of values like `1.500,00` should be normalised

### ReferenceField

- Optional; label clearly says "optional"
- Max 140 characters (counter always visible)
- No format restrictions

---

## Validation Strategy

Client-side validation is **UX only** — it never blocks a legitimate submission that the backend would accept. The source of truth for business rules is the backend.

| Trigger | What happens |
|---|---|
| On blur (field) | Field-level format check (IBAN format, amount > 0) |
| On "Review" click | `POST /transfers/validate` called; backend errors rendered inline |
| On "Confirm" click | `POST /transfers` called; global error banner on failure |

---

## Accessibility

- All fields have associated `<label>` elements (not placeholder as label)
- Error messages are linked via `aria-describedby`
- `aria-live="polite"` region for async validation results
- Keyboard navigation: Tab order follows visual order; modal traps focus
- Minimum contrast ratio: 4.5:1 (WCAG AA)
- IBAN field uses `inputmode="text"` (not `numeric`) to allow letters

---

## Error Display Patterns

| Error type | UX pattern |
|---|---|
| Field validation error | Inline red text beneath the field; field border turns red |
| Daily limit exceeded | Modal with current limit and used amount; link to "Increase limit" |
| Network / 500 error | Full-width banner at top of form; "Try again" button; form data preserved |
| AML hold | Generic message: "Your transfer is being reviewed. You will be notified." |
| Duplicate submission | Info banner: "This transfer has already been submitted." with link to transfer detail |

---

## State Management

The form uses **Zustand** with the following slices:

| Slice | Contents |
|---|---|
| `formSlice` | Current field values, dirty/touched state |
| `validationSlice` | Backend validation result, field error map |
| `transferSlice` | In-flight status, `transferId`, final status |
| `scaSlice` | SCA challenge state (managed by Auth Service SDK) |

Form state is **not** persisted to localStorage — clearing the page resets the form. This is intentional to avoid stale data being submitted.

---

## Related Docs

- [business-rules.md](./business-rules.md) — validation rules that drive inline errors
- [api-reference.md](./api-reference.md) — endpoint contracts the form depends on
- [testing-guide.md](./testing-guide.md) — component and E2E test approach
