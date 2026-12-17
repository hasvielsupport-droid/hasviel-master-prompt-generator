# Security-Fix Master Prompt Template

Fill every `<...>` field. Delete this instruction line before pasting.
Never paste a real secret value into this prompt — names and locations only.

```text
Fix one security issue in my app. Do not change unrelated code.

## My app
<One line: what the app does and who uses it.>
Stack: <framework, database, auth provider, hosting — names only, no keys.>

## The issue
Finding: <short title, for example "any user can edit another user's record">
Evidence: <file/route/header observed — no secret values>
Severity: <Critical / High / Medium / Low, and why in one line>

## Required change
<The specific fix. If unsure, write: "Propose the fix first, explain the
trade-off in plain language, and wait for my approval before editing.">

## Boundaries — do not change
- <feature/file/behaviour that must stay exactly as it is>
- Existing routes and UI, unless the fix is impossible without it
  (explain first if so).

## Rules
- Enforce the fix on the server; hiding UI is not a security fix.
- Never hard-code secrets; read them from environment variables.
  I will set/rotate any secret values myself in the host dashboard —
  do not ask me to paste them.
- Add or update a test that fails before the fix and passes after,
  where the project has tests.

## When you are done, report
1. Files changed, and what changed in each.
2. Exact verification: the request/action that used to succeed and must
   now be refused (expected status/response), plus the legitimate flow
   that must still work.
3. Anything related you noticed but did not change.
```
