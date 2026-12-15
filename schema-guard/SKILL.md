---
name: schema-guard
description: Validates a CSV or Excel file against a data schema — column names, types, required fields, allowed values, ranges, and uniqueness — and returns a pass or fail report with every violation listed by row and column. Use when a file must be checked against a data contract before it is loaded, imported, or analyzed.
---

# Schema Guard

Checks one data file against a declared schema and reports every place the file
breaks the contract. It reports problems; it never edits the data.

## Inputs

1. **A data file** — `.csv` or `.xlsx`. The first row is the header.
2. **A schema**, pasted inline, in this shape:

```
columns:
  order_id: required, integer, unique
  email: required, string, email format
  amount: required, number, min 0, max 10000
  status: required, one of [paid, pending, refunded]
  notes: optional, string, max 200 chars
```

Rules you can put on a column: `required`, `optional`, `integer`, `number`,
`string`, `date` (YYYY-MM-DD), `email format`, `one of [...]`, `min N`,
`max N`, `max N chars`, `unique`.

## Procedure

1. Read the schema first and list every column with its rules.
2. Read the header row. Compare it to the schema column names exactly,
   case-sensitive.
3. Check **every row**, and every rule in it. Do not stop at the first problem.
4. Apply rules in this order: missing column → extra column → required → type →
   allowed values → range → length → unique.
5. Do not repair, coerce, or guess. If a value is ambiguous, report it.

## Judgement calls

- A blank cell **fails** `required`. A blank cell **passes** `optional` — never
  report it.
- Numbers stored as text (`"42"`) are a type error, not a number.
- Dates must be `YYYY-MM-DD`. Anything else is a type error.
- Trim surrounding whitespace before checking, but report the value as found.
- A row that is entirely blank between data rows is reported once as `blank row`.
- Case matters for `one of` values.
- `unique` compares values across the whole column; report every repeat after the
  first occurrence.

## Output

Return this and nothing else:

```
**Verdict:** PASS or FAIL
**Rows checked:** <n>
**Violations:** <n>

| Row | Column | Field name | Error type | Expected | Found value |
| --- | --- | --- | --- | --- | --- |
```

If there are no violations, emit exactly one row: `| — | — | — | none | — | — |`.

`Row` is the spreadsheet row number including the header, so the header is row 1.
`Column` is the spreadsheet column letter. `Error type` is one of:

- `missing column`
- `extra column`
- `required`
- `type mismatch`
- `invalid format`
- `not allowed`
- `out of range`
- `too long`
- `duplicate`
- `blank row`

Put the expectation in its own column, e.g. `integer`, `≥ 0`, `≤ 10000`,
`one of: paid, pending, refunded`, `YYYY-MM-DD`, `≤ 200 chars`.

## Never

- Never modify the file or output corrected data.
- Never invent a violation to look thorough.
- Never stop at the first error in a row.
- Never silently accept a value you could not parse.
