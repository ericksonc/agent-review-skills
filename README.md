# Two agent review skills

Two I actually use, pulled out of my repo and de-personalized so they drop into
yours. They're plain markdown with a name/description header — nothing in either
one is tied to a particular agent, so Claude Code, Codex, OpenCode or anything
else with a skill loader and a shell can run them.

## What they get you

**`cr-review`** — when a bot reviews your PR, your agent stops treating the
review as a work order. It sorts every finding into **should fix** / **nice to
have** / **won't fix**, tells you which nice-to-haves are actually worth it, and
argues back — in a reply on the thread — where the reviewer is wrong or missing
context you have and it doesn't. Then it proposes and waits, so you're approving
a plan instead of discovering a diff.

It's written against CodeRabbit specifically (its API has some sharp edges, and
the skill has the verified recipes for them), but **the triage stance is the part
that transfers** — it works the same against Codex or any other automated
reviewer that generates more opinions than a PR deserves.

**`thagg`** — a caveman-voiced reviewer with exactly one question: *does this
need to exist, can fewer pieces do the same job?* Say **"have Thagg review it
before you show me the plan"** and your agent runs him over the plan first, then
comes back with **CUT** (here's what to drop, here's what already exists) or
**FINE**. He's a counterweight: every other reviewer you have pushes toward more
code, hardening, edge cases. He only ever pushes toward less.

Don't run him as your *only* reviewer — his prompt explicitly declines the "does
it work?" axis, which is what makes him useful next to something that doesn't.

## Install

Each skill is a directory under `skills/` containing one `SKILL.md`. Copy the
ones you want into wherever your harness loads skills from — for Claude Code
that's `~/.claude/skills/` globally or `.claude/skills/` inside a project:

```bash
git clone https://github.com/ericksonc/agent-review-skills.git
cp -r agent-review-skills/skills/{thagg,cr-review} ~/.claude/skills/
```

Keep the directory name matching the `name:` in the file's frontmatter, since
most loaders key on that. If your setup doesn't do skills at all, the files still
work as plain context — point your agent at one and tell it to follow it.

**What it costs you in context:** almost nothing until it fires. A skill loader
keeps only the one-line `description` resident and pulls the body in when the
work matches, or when you invoke it by name.

## Adapting them

`cr-review` deliberately does not dictate how to fetch a PR's comments. If you
already have GitHub tooling or standing instructions, it defers to them; if you
don't, there are `gh` recipes in the file that work as-is. There's no script to
install and nothing to run but `gh`. Everything else in it is judgment rather
than plumbing, so it should port unchanged.

`thagg` is one self-contained file — the top half tells your agent how to deploy
him, the fenced block at the bottom is the persona prompt it hands the subagent.
Nothing to configure.

If you'd rather not read either one: point your agent at this repo and say *"a
friend sent me these two skills — install them and tell me what they do."*

## License

MIT — do what you want with them.
