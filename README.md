# agent-review-skills

## TL;DR

Two skills I actually use to keep an agent honest, one at each end of the work:

- **`thagg`** reviews the **plan**, before any code exists, and argues for
  building less of it.
- **`cr-review`** reviews the **review**, after the PR is up, and sorts a bot's
  findings into what's actually worth doing.

They're independent — take either one on its own.

Read on to understand how they work, or just ask your agent of choice to
*"install these and tell me how they work."*

## What they get you

### `thagg` — before the code, on the plan

Agents love to be "clever" and design new ways to do things, when what you really
want is for them to just use the existing way that already works fine. Thagg is a
"caveman"-voiced agent good at making sure your agents *focus on main buffalo,
main hunt* — not crafting a *brand new spear when good spear already in cave* —
and that they don't overbuild capabilities your project doesn't need.

Say **"have Thagg review it before you show me the plan"** and your agent runs
him over the plan first, coming back with **CUT** (here's what to drop, here's
what already exists) or **FINE**. He only ever pulls one direction, which is the
point of him: every other reviewer you have argues for more code, more hardening,
more edge cases.

He belongs in the planning loop, not the code-review one — the cheapest time to
delete work is before it's written. (He'll take a diff or a design doc just as
happily; it's just a worse trade by then.) And don't run him as your *only*
reviewer: his prompt explicitly declines the "does it work?" axis, and that
narrowness is exactly what keeps him sharp next to something that doesn't.

### `cr-review` — after the PR, on a bot's review

When a bot reviews your PR, this skill makes it treat the review like a senior
engineer would; accepting valid feedback, but pushing back against inaccurate
findings or scope creep; it tackles the judgement involved in triage, while still
giving you the final say.

Concretely: every finding gets sorted into **should fix** / **nice to have** /
**won't fix**, with an explicit read on which nice-to-haves are actually worth
it, and a reply left on the thread wherever the reviewer is wrong or missing
context you have and it doesn't. You get the plan before the diff.

It's written against CodeRabbit specifically (its API has some sharp edges, and
the skill has the verified recipes for them), but **the triage stance is the part
that transfers** — it works the same against Codex or any other automated
reviewer that generates more opinions than a PR deserves.

## Install

Copy the ones you want to wherever your harness loads skills from — for Claude
Code that's `~/.claude/skills/`, or `.claude/skills/` inside a project:

```bash
git clone https://github.com/ericksonc/agent-review-skills.git
cp -r agent-review-skills/skills/* ~/.claude/skills/     # or name just the ones you want
```

## Adapting them

`cr-review` doesn't dictate how to fetch a PR's comments — if you already have
GitHub tooling or standing instructions it defers to them, and if you don't,
there are `gh` recipes in the file that work as-is. No script to install, nothing
to run but `gh`. `thagg` needs nothing at all.

## License

MIT — do what you want with them.
