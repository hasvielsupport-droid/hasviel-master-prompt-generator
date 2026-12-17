# Feature Master Prompt Template

Fill every `<...>` field. Delete this instruction line before pasting.

```text
Add one feature to my app. Build only what is described here — no extras.

## My app
<One line: what the app does and who uses it.>
Stack: <framework, database, auth provider, hosting — names only, no keys.>

## The feature
User story: As a <type of user>, I want <action> so that <benefit>.
Where it lives: <page/screen/route, and how the user reaches it>
Happy path:
1. <step>
2. <step>
Edge cases to handle:
- <empty state / no permission / invalid input / network failure>

## Data
- New data stored: <fields, or "none">
- Who can see or change it: <owner only / team / public — be specific>
- Existing data it touches: <tables/collections, read-only or read-write>

## Boundaries — do not change
- <existing feature/file/behaviour that must stay exactly as it is>
- Visual style: match the existing design system; do not redesign pages.

## Rules
- Follow the patterns already in the codebase (naming, folders, components).
- Enforce permissions on the server, not only by hiding UI.
- Never hard-code secrets; read them from environment variables.
- If a requirement is ambiguous, state your assumption and continue with
  the smallest reasonable version — list assumptions at the end.

## When you are done, report
1. Files created/changed, and what each does.
2. Exact steps for me to try the feature, including one edge case.
3. Assumptions you made and anything left out on purpose.
```
