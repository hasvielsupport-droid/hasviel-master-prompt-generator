# Refactor Master Prompt Template

Fill every `<...>` field. Delete this instruction line before pasting.
A refactor changes structure, never behaviour. If behaviour must change,
use the bug-fix or feature template instead.

```text
Refactor part of my app without changing any user-visible behaviour.

## My app
<One line: what the app does and who uses it.>
Stack: <framework, database, auth provider, hosting — names only, no keys.>

## What to refactor and why
Area: <files/folder/module>
Problem today: <duplication / tangled logic / untestable / slow to change>
Goal shape: <what "clean" means here, concretely>

## Behaviour that must not change
- <screen, route, or flow> must behave exactly as today, including
  <error messages / edge cases users may rely on>.
- Public API shapes, URLs, and database schema stay identical.

## Safety net
- Existing tests: <command to run them, or "none — write characterization
  tests for current behaviour first, then refactor">
- Do the refactor in small steps; the app must run after each step.

## Boundaries — do not change
- <unrelated module/feature>
- No new dependencies unless you explain why the current ones cannot do it.

## Rules
- Rename/move only with all call sites updated; no dead code left behind.
- Never hard-code secrets; read them from environment variables.
- If you find a real bug while refactoring, report it separately — do not
  silently fix or preserve it without telling me.

## When you are done, report
1. Before/after structure in a few lines.
2. Files changed and tests run, with results.
3. Exact steps for me to confirm behaviour is unchanged.
4. Bugs or risks you noticed but did not touch.
```
