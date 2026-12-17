![Hasviel Master Prompt Generator](assets/banner.svg)

# Hasviel Master Prompt Generator

Turn "my app is broken, fix it" into **one self-contained master prompt** any
AI coding tool can execute — with your app's context, clear boundaries on
what must not change, and a done test you can actually verify.

Built by [Hasviel Studio](https://hasvielstudio.site) for vibe coders who are
tired of re-explaining their whole project to every new AI chat, and of
watching an AI "fix" a bug by rewriting three working features.

## The problem it solves

Most failed AI coding sessions fail before any code is written. The prompt
never said what the app is, what must stay untouched, or how "done" will be
checked — so the AI guesses, and the guess breaks something else. This skill
collects the minimum context once and bakes it into a single paste-ready
prompt.

## What you get

- **Four job templates**, one per kind of work — mixing jobs in one prompt is
  the most common cause of half-finished results:
  - [`templates/bug-fix-prompt.md`](templates/bug-fix-prompt.md) — root cause
    first, reproduction steps, smallest change.
  - [`templates/feature-prompt.md`](templates/feature-prompt.md) — user story,
    edge cases, who may see the data, server-side permissions.
  - [`templates/refactor-prompt.md`](templates/refactor-prompt.md) — structure
    changes only, behaviour frozen, safety net required.
  - [`templates/security-fix-prompt.md`](templates/security-fix-prompt.md) —
    evidence without secret values, server-side enforcement, refusal test.
- **A short interview, not a form.** The skill asks only what the chosen
  template needs, and writes "unknown — inspect and state your assumption"
  instead of inventing details.
- **Boundaries that work.** Named no-touch files and behaviours, which AI
  tools respect far better than a general "be careful".
- **Verification built in.** Every prompt ends by requiring the AI to list
  files changed and give exact steps to confirm the result.
- **Secret-safe by rule.** Variable names only; you set and rotate secret
  values yourself in your host dashboard.

## Repository layout

| Path | Contents |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill: classify the job, collect context, write and hand over the prompt |
| [`templates/`](templates/) | The four fill-in master prompt templates |
| [`examples/filled-bug-fix-example.md`](examples/filled-bug-fix-example.md) | A complete fictional example, from vague complaint to finished prompt |

## Install / use

This is a plain-Markdown skill. There is nothing to build and no dependency
to install.

**Agent skills folders (Claude Code and compatible tools):** copy this
repository into your skills directory, keeping the folder name:

```bash
git clone https://github.com/hasvielsupport-droid/hasviel-master-prompt-generator.git
cp -r hasviel-master-prompt-generator ~/.claude/skills/
```

Then say: *"Use the hasviel-master-prompt-generator skill — my login breaks
on refresh."* The agent interviews you briefly and returns one copyable
master prompt.

**Cursor / other AI editors:** add `SKILL.md` as a project rule or reference
file, or open the matching template from `templates/` and fill it in yourself.

**Any chat AI:** paste `SKILL.md`, describe your problem in your own words,
answer its questions, and copy the finished prompt into whichever AI will do
the coding — including a different tool than the one that wrote the prompt.

## Example

User: *"My recipe app logs people out whenever they refresh. An AI already
rewrote my login page twice."*

The skill returns a bug-fix master prompt that names the stack, gives exact
reproduction steps, puts the login page design explicitly out of bounds, and
requires root-cause-first fixing plus verification steps. See the full
[fictional filled example](examples/filled-bug-fix-example.md).

## Don't know what the problem is yet?

A master prompt fixes a known issue well; it cannot find unknown ones.
[Hasviel Studio](https://hasvielstudio.site) scans a site or repository with
**11 engines** across **19 areas** and **15 specialist prompts**, and the
Free plan includes **2 scans lifetime**. Run a scan, pick a finding, and turn
it into a master prompt with the security-fix template.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Shorter, clearer, harder-to-misread
templates are welcome; copied prompt text and real secrets are not.

## License

[MIT](LICENSE) © 2026 Hasviel Studio. Use it, fork it, prompt better with it.
