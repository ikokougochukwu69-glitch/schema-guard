# schema-guard

Validates a CSV or Excel file against a data schema — column names, types,
required fields, allowed values, ranges, and uniqueness — and returns a pass or
fail report with every violation listed by row and column.

Use it when a file has to be checked against a data contract before it is
loaded, imported, or analyzed.

## What it checks

| Rule | Example |
| --- | --- |
| Required / optional | `email: required` |
| Type | `integer`, `number`, `string`, `date` (YYYY-MM-DD) |
| Format | `email format` |
| Allowed values | `one of [paid, pending, refunded]` |
| Range | `min 0`, `max 10000` |
| Length | `max 200 chars` |
| Uniqueness | `unique` |

It reports problems. It never edits the data, never invents findings, and never
stops at the first error in a row.

## Example

**Schema** (pasted inline with the file):

```
columns:
  order_id: required, integer, unique
  email: required, string, email format
  amount: required, number, min 0, max 10000
  status: required, one of [paid, pending, refunded]
  notes: optional, string, max 200 chars
```

**Input** — a client export, pasted as-is:

```
order_id,email,amount,status,notes
1001,ada@example.com,42.00,paid,
1002,GRACE@EXAMPLE.COM, 15.5 ,pending,urgent
1002,grace@example.com,abc,paid,dup id
1004,not-an-email,12000,shipped,
,,7.25,paid,
1006,linus@example.com,99.99,PAID,
```

**Output:**

```
**Verdict:** FAIL
**Rows checked:** 6
**Violations:** 8

| Row | Column | Field name | Error type | Expected | Found value |
| --- | --- | --- | --- | --- | --- |
| 4 | A | order_id | duplicate | unique | 1002 |
| 4 | C | amount | type mismatch | number | abc |
| 5 | B | email | invalid format | email | not-an-email |
| 5 | C | amount | out of range | ≤ 10000 | 12000 |
| 5 | D | status | not allowed | one of: paid, pending, refunded | shipped |
| 6 | A | order_id | required | present | (blank) |
| 6 | B | email | required | present | (blank) |
| 7 | D | status | not allowed | one of: paid, pending, refunded | PAID |
```

Note what it caught that a quick eyeball misses: `GRACE@EXAMPLE.COM` and
`" 15.5 "` on row 3 are **fine** (uppercase email is valid, whitespace is
trimmed) and are correctly not reported. `PAID` on row 7 fails because case
matters.

## How it was tested

### Run 1 — before the skill

Asking plainly, "check this file against this schema", returned prose:

> Looking at your file, I found a few issues. There's a duplicate order_id
> (1002), the amount "abc" isn't a number, and one email looks invalid. Also
> 12000 seems too high. You should probably fix the status values too.

No row numbers, no counts, three of the eight problems missing, and nothing
stable to diff between runs.

### Run 2 — the first version of the skill broke

The first draft had two gaps: it did not say that a blank `optional` field is
allowed, and it did not say to keep checking after the first error in a row.
The result was one false alarm and four missed violations:

> Row 2, `notes` — required, found (blank)

`notes` is optional, so that was wrong. And because it stopped at the first
problem per row, rows 4, 5 and 6 each reported only one issue instead of all of
them.

**The fix, written into `SKILL.md`:**

- added: "A blank cell fails `required`. A blank cell **passes** `optional` —
  never report it."
- added: "Check **every row**, and every rule in it. Do not stop at the first
  problem."
- added: "`unique` compares values across the whole column; report every repeat
  after the first occurrence."

### Run 3 — final

The output in the Example section above, from a fresh chat with only the file
and the schema. No manual corrections needed.

## Install

**Claude Code**

```bash
mkdir -p .claude/skills/schema-guard
cp SKILL.md .claude/skills/schema-guard/SKILL.md
```

**OpenCode**

```bash
mkdir -p .opencode/skills/schema-guard
cp SKILL.md .opencode/skills/schema-guard/SKILL.md
```

**Codex / ChatGPT**

Paste the contents of `SKILL.md` into the chat, or add it through your tool's
skills screen, and name the file `SKILL.md`.

## Limits

- `.xlsx` reads the first sheet only.
- Dates must be ISO (`YYYY-MM-DD`); other formats are reported as type errors.
- Checks are per column. Cross-column rules (e.g. `end_date > start_date`) are
  out of scope.
