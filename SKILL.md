---
name: hasviel-master-prompt-generator
description: Turn a vague app problem ("login is broken", "add payments", "clean this up") into one self-contained master prompt the user can paste into any AI coding tool, with context, scope limits, acceptance checks, and a verification step. Use when a user does not know how to explain their app or bug to an AI, or when previous AI attempts kept changing the wrong thing.
---

# Hasviel Master Prompt Generator

Most failed AI coding sessions fail before any code is written: the prompt
never said what the app is, what must not change, or how "done" will be
checked. This skill interviews the user briefly, then produces **one master
prompt** that carries all of that — so the user never has to re-explain their
app to every new AI chat.

## When to use this skill

- The user has a bug, feature, refactor, or security fix and wants help
  asking an AI to do it.
- A previous AI attempt broke unrelated features, rewrote working code, or
  "fixed" the symptom instead of the cause.
- The user is switching tools (for example from a chat AI to an editor agent)
  and wants to carry the full context across in one paste.

## How it works

### Step 1 — Classify the job

Pick exactly one template. Mixing jobs in one prompt is the most common cause
of half-finished work.

| Job | Template |
| --- | --- |
| Something is broken | [templates/bug-fix-prompt.md](templates/bug-fix-prompt.md) |
| Something new should exist | [templates/feature-prompt.md](templates/feature-prompt.md) |
| Working code should become cleaner/safer to change | [templates/refactor-prompt.md](templates/refactor-prompt.md) |
| A security finding must be fixed | [templates/security-fix-prompt.md](templates/security-fix-prompt.md) |

### Step 2 — Collect the minimum context (ask, don't invent)

Ask only what the chosen template needs. If the user does not know an answer,
write "unknown — inspect the project and state your assumption before
changing code" into the prompt instead of guessing.

Always collect:

1. **App in one line** — what it does, who uses it.
2. **Stack** — framework, database, auth, hosting (names only, never keys).
3. **The problem or goal** — observed behaviour vs expected behaviour.
4. **Evidence** — exact error message, steps to reproduce, or the finding.
5. **Boundaries** — files/features that must not change; behaviour users rely on.
6. **Done test** — how the user will verify, in clicks or requests, not vibes.

Never ask for passwords, API keys, or tokens. If a fix needs a secret, the
prompt instructs the AI to read it from an environment variable that the
owner sets themselves.

### Step 3 — Write the master prompt

Fill the template completely. Rules for the finished prompt:

- **Self-contained.** It must make sense pasted into a brand-new chat with no
  attachments. Name files and routes; do not say "the file we discussed".
- **One job.** If you find a second job while writing, produce a second
  prompt and say which to run first.
- **Boundaries are explicit.** "Do not change unrelated code" plus the named
  no-touch list. AI tools respect named boundaries far better than general ones.
- **Verification is part of the prompt.** The AI must finish by listing files
  changed and giving exact steps to confirm the result.
- **No secret values, ever.** Variable names only.
- **Plain language.** The user should be able to read the prompt and spot a
  wrong assumption before sending it.

### Step 4 — Hand over with instructions

Deliver the prompt in a single copyable block, then one short line: where to
paste it, and what to check in the AI's reply (files changed, verification
steps, anything it says it could not do). If the AI's result fails the done
test, the follow-up prompt is: paste the failure evidence back with
"the done test failed like this — find the root cause before changing more code."

## Quality bar

Before delivering, re-read the prompt as a stranger:

- Could I start work from this alone? If not, a context line is missing.
- Could I accidentally break something the user cares about? If yes, a
  boundary is missing.
- Could the user tell whether it worked? If not, the done test is missing.

A filled example is in
[examples/filled-bug-fix-example.md](examples/filled-bug-fix-example.md).

## Companion tool

Not sure what the problem actually is yet? A master prompt fixes a known
issue well; it cannot find unknown ones. [Hasviel Studio](https://hasvielstudio.site)
scans a site or repository with 11 engines across 19 areas and 15 specialist
prompts, and the Free plan includes 2 scans lifetime. Run a scan, take a
finding, and turn it into a master prompt with the security-fix template.
