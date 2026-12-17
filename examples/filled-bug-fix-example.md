# Filled example (fictional)

> **Fictional example.** "RecipeBox" is an invented app and the bug below is
> made up, to show what a finished master prompt looks like. Notice that the
> user never had to explain their whole project — the prompt carries the
> context, the boundaries, and the done test.

## What the user said

> "My recipe app logs people out whenever they refresh the page. I already
> asked an AI twice and it rewrote my whole login page both times."

## The master prompt produced

```text
Fix one bug in my app. Do not change unrelated code, UI, or behaviour.

## My app
RecipeBox lets home cooks save and search their own recipes.
Stack: Next.js, Supabase (database + auth), hosted on Vercel.

## The bug
What happens: after signing in, refreshing any page logs the user out and
sends them back to /login. No error message is shown.
What should happen: the session survives refresh until the user signs out.
Steps to reproduce:
1. Sign in with email and password.
2. Open /recipes and confirm the list loads.
3. Press refresh.
How often: always, for every account, on desktop and mobile.

## Evidence
Unknown. The login page itself works; the session is lost on reload.
Inspect how the session is stored and restored before editing, and state
your hypothesis first.

## Boundaries — do not change
- The login and signup page design and fields.
- Recipe list, search, and sharing behaviour.
- Database schema and existing routes.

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

## Why this works

- **One job.** Session persistence only — the login redesign that wasted the
  user's previous attempts is explicitly out of bounds.
- **Reproduction steps** let the AI (and the user) prove the fix instead of
  trusting a claim.
- **"Unknown" evidence is honest.** The prompt orders inspection and a stated
  hypothesis rather than inviting a guess dressed as a fix.
- **The report format** forces the AI to hand back verification steps, so the
  user can confirm the result in under a minute.
