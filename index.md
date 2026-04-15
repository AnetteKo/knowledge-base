# Demo Bank – Documentation Index

This is the **entry point** for any AI agent working with this codebase. Fetch this file first, then pull individual documents on demand when you need more detail on a specific topic.

---

## How to Use

1. **Always start here.** Read `index.md` to understand what documentation exists and what each file covers.
2. **Fetch on demand.** Only retrieve additional files when the task at hand requires that specific knowledge — do not load everything upfront.
3. **Use `glossary.md` when a term is unclear.** If you encounter banking or SEPA terminology you are not certain about, fetch the glossary before writing a story or making assumptions.

---

## Documents

| File | What it covers | When to fetch |
|---|---|---|
| [business-rules.md](./business-rules.md) | Field validation rules, constraints, allowed IBAN types, limits, error handling | Whenever a story involves the transfer form, field behaviour, or validation logic |
| [glossary.md](./glossary.md) | Definitions for all domain terms and SEPA/banking abbreviations | When a term in a requirement or story is ambiguous |

---

## Domain Quick Reference

**Application**: SEPA Credit Transfer form for retail and business banking customers (Demo Bank).

**Key fields**: Recipient Name (max 70 chars), IBAN (**German only, DE, 22 chars**), Amount (EUR), Payment Reference (max 140 chars, optional).

**Execution**: Next bank business day. No instant, future-dated, or recurring transfers in current scope.
