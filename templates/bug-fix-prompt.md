# Bug-Fix Master Prompt Template

Fill every `<...>` field. Delete this instruction line before pasting.

```text
Fix one bug in my app. Do not change unrelated code, UI, or behaviour.

## My app
<One line: what the app does and who uses it.>
Stack: <framework, database, auth provider, hosting — names only, no keys.>

## The bug
What happens: <observed behaviour, exact error message if any>
What should happen: <expected behaviour>
Steps to reproduce:
1. <step>
2. <step>
How often: <always / sometimes / only for some users — and which>

## Evidence
<Error text, failing route, or file you suspect. Write "unknown" if unsure —
then the AI must inspect and state its hypothesis before editing.>

## Boundaries — do not change
- <feature/file/behaviour that must stay exactly as it is>
- Existing routes, database schema, and public API shapes, unless the bug
  is proven to live there (explain first if so).

## Rules
- Find the root cause before editing; do not patch the symptom.
- Smallest change that fixes the cause. No drive-by refactors.
- Never hard-code secrets; read them from environment variables.
- If you need information only I have, ask — do not guess.

## When you are done, report
1. Root cause in two sentences.
2. Files changed, and what changed in each.
3. Exact steps for me to verify the fix, including the original
   reproduction steps now passing.
4. Anything you could not verify yourself.
```
