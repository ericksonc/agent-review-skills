---
name: cr-review
description: Triage CodeRabbit's review on a pull request — gather the complete review state, classify every finding into should-fix / nice-to-have / won't-fix, propose a plan, get the user's call, then apply fixes and reply to what you're declining. Use when the user says "check the CR comments", "triage CodeRabbit", "review the CR feedback on PR N", or hands you a PR URL after a push and expects the review dealt with.
---

# CR Review — triaging CodeRabbit feedback

CodeRabbit posts a lot on a PR. Most of it is fine, some of it is wrong, and a
little of it is genuinely important. A review is a set of opinions to weigh, not
a work order to execute — this skill is the judgement layer that does the
weighing.

Step 1 gathers the complete picture, which takes a little care because CR spreads
its output across two places. Steps 2–4 are the actual job: sort, propose, apply,
and answer back where you disagree.

---

## Step 1 — Gather the complete review state

### Fetching

**If you already have GitHub tooling or project instructions for reading PR
comments — an MCP server, a house script, standing guidance — use those.** This
skill doesn't override them. The `gh` CLI recipes below are a working fallback if
you don't, and they double as a precise statement of *what to ask for* whatever
your tooling is.

You need three things off the PR: the review **body**, the **inline comments**,
and the **sha CR reviewed**.

### Pick the review object that carries the findings

GitHub creates a review object for every batch of inline comments, and those come
back with empty bodies — only CR's *summary* reviews carry one. So select the
newest CR review **with a non-empty body**, and you'll land on the real summary
every time:

```bash
gh api repos/<owner>/<repo>/pulls/<N>/reviews --paginate \
  --jq '[.[] | select(.user.login=="coderabbitai[bot]") | select(.body != "")] | last'
```

(For scale: on one real PR, 9 of 11 CR review objects had empty bodies —
including the newest. Taking "the latest review" without the body filter returns
an empty string, which reads like a clean review.)

Keep two fields off it: `.body`, and `.commit_id` — **the sha CR actually
reviewed.** That sha, not your local HEAD, anchors everything below.

### The two sources of findings

1. **Inline review comments** — pinned to a file and line, returned by
   `GET /repos/{owner}/{repo}/pulls/{n}/comments`.
2. **Outside-diff-range findings** — prose inside the review **body**, in a
   `<details>` block titled `⚠️ Outside diff range comments (N)`, nested inside a
   `> [!CAUTION]` blockquote with one inner `<details>` per file. The comments
   endpoint does not return these.

Source 2 is uncommon — roughly 1 PR in 30 — and reading the body every time is
what makes it a non-issue. Equally: **its absence is normal**, not a sign of a bad
fetch. Most reviews simply won't have one.

Two other things live in that body:

- **`Actionable comments posted: N`** — the count check, below.
- **A `🪄 Autofix` block** with checkboxes ("Push a commit to this branch",
  "Create a new PR with the fixes"). Ticking the first makes CodeRabbit push its
  own commits to the branch you're editing. Leave it alone — you're the one
  applying fixes, and a CR push mid-triage collides with your working tree.

### Filtering to the current round

After a push you usually want "what's new this round." `original_commit_id` on an
inline comment stays pinned to the commit it was written against, so that's the
field to filter on — **matched against the review's `commit_id`, not your local
HEAD.** By triage time HEAD has usually moved past what CR reviewed, so anchoring
on the review's sha is what keeps the filter meaningful.

```bash
SHA=<commit_id from the newest non-empty CR review>
gh api repos/<owner>/<repo>/pulls/<N>/comments --paginate --jq "
  .[] | select(.user.login==\"coderabbitai[bot]\")
      | select(.in_reply_to_id == null)
      | select(.original_commit_id == \"$SHA\")
      | \"\(.path):\(.line // .original_line) [\(.id)]\n\(.body)\n\"
"
```

Three details in that query, each doing real work:

- `in_reply_to_id == null` keeps CR's own threaded replies out of the count —
  they're inline comments too, and on one real PR they were 10 of 18.
- `.line // .original_line` — `line` is null for a comment against an outdated
  diff position, so the fallback is what keeps `file.py:null` out of your triage
  list.
- Filter on `original_commit_id`, not `commit_id`. The latter is sometimes
  rebased forward to HEAD and sometimes not, so it isn't a reliable round marker.

Drop the round filter entirely for a first review, or when you want everything.

### Confirm the count

Compare **like with like**: the `Actionable comments posted: N` line from *that
review's* body, against the number of **top-level** inline comments pinned to
*that review's* sha. Done that way it matches exactly — verified on two separate
PRs (8 vs 8, and 2 vs 2), which makes it a quick, reliable green light that your
gather is complete.

Reading a mismatch:

- **More than N** → usually benign. Outside-diff-range findings aren't counted in
  N, and neither are some nitpicks.
- **Fewer than N** → you're missing findings; something in the fetch or parse
  came up short.

**Say so if the gather looks thin.** A short result and a clean review look
identical from the outside, so if anything about the fetch was incomplete or you
fell back to a narrower method, tell the user plainly rather than reporting a
triage built on a partial pull. Getting this right up front is what lets you say
"that's all of it" with confidence later.

---

## Step 2 — Triage every finding

Sort **every** finding — inline *and* outside-diff-range — into one of three
buckets:

### Should fix

Clearly correct. Fix it. No reply needed — the fix is the feedback.

### Nice to have

A spectrum, from "good idea with no downside, just do it" to "technically correct
but adds complexity whose juice isn't worth the squeeze." Use your judgement, and
**always say where on that spectrum each one falls.** An undifferentiated
nice-to-have pile is useless to the user; your read on which ones are worth it is
the value you're adding.

### Won't fix

You disagree with CR's conclusion. Either it's wrong, or it's right in the
abstract but wrong given context CR doesn't have: a project convention, a
deliberate trade-off already made, a deployment reality that makes the concern
inapplicable. That last one holds only if you can state *why* it doesn't apply —
"we're not multi-tenant" is an argument; "security nit, skip it" is a shrug.

Reply on the thread explaining your reasoning, so CR learns and a human reader
sees why it was dropped. And if CR flagged a real problem that's simply **out of
scope for this PR**, file an issue and reference it in the reply — *"Filed as
#\<issue\> for follow-up."* That's a won't-fix *here*, not a won't-fix forever.

### Filter the known noise

Some CR checks aren't actionable for a given project — a docstring-coverage
threshold on a codebase that doesn't want one, a style rule the team rejected.
Suppress these at the source rather than re-deciding them every session: turn
them off in `.coderabbit.yaml`, or write the list into whichever file carries
your project's standing agent instructions (`AGENTS.md`, `CLAUDE.md`, or
equivalent) so the next run reads it back. If neither exists yet, surface the
candidates once and ask the user to pin the decision somewhere. After that, skip
them silently.

---

## Step 3 — Present and get the user's call

Default is human-in-the-loop: **classify and propose, then wait.**

Present a **numbered list of all findings, grouped by bucket**, and:

- For **nice-to-have** items, say which you recommend and which you'd skip, with
  a phrase of reasoning each.
- For **won't-fix** items, include a one-liner summarizing the reply you'd leave
  — *"Will reply: pre-existing, not introduced by this PR — filing an issue."*
  The user wants the gist of what you're about to tell CR so they can approve or
  adjust before it posts. The posted reply will usually be more detailed.
- Close with a concrete proposal: *"Shall I tackle 1–3 (should fix) and 5 (nice
  to have)?"* — then stop. The user often has a different read on which
  nice-to-haves are worth it, and that's the point of asking.

---

## Step 4 — Apply, and reply

Fix what was approved. Then answer each **won't-fix** finding — *how* depends on
which source it came from:

- **Inline comment** → a threaded reply, using the comment's numeric id:
  ```bash
  gh api repos/<owner>/<repo>/pulls/<N>/comments/<comment_id>/replies -f body="..."
  ```
- **Outside-diff-range finding** → these live in the review body and have no
  comment id, so there's no thread to reply to. Answer as a top-level PR comment
  (`gh pr comment <N> --body "..."`), quoting the file and finding so it stays
  legible.

Two rules about the replies themselves:

**Identify yourself.** If your tooling posts under the *user's* GitHub account
(typical for the `gh` CLI), CR and any human reading the thread should know an AI
agent wrote it, not the developer. Open every reply with a short marker naming
**whichever tool or harness you actually are** — `[Claude Code]`, `[Codex]`,
`[OpenCode]`, whatever applies. If the user has standing instruction to identify
yourself some other way, follow that instead; this is a default, not an override.
The marker costs nothing even if you're already posting under a bot account.

If the user's direction shaped your response, say so — *"[<you>] The developer
indicated this is out of scope for this PR because…"* This matters most in
unattended mode, where nobody reviewed the wording before it posted.

**Know what `@coderabbitai` does.** Tagging `@coderabbitai` in a reply prompts CR
to respond; without the tag it usually stays quiet. Tag it on won't-fix replies
when a second opinion is worth having, or when CR appears to have misread the
code — that puts both sides of the disagreement on the thread for the user.

---

## Unattended mode

When the user has explicitly said "just handle it," the triage is identical but
step 3 changes:

- **Should fix + recommended nice-to-haves** → fix them directly.
- **Skipped nice-to-haves** → note them in the summary with your reasoning.
- **Won't fix** → post the reply and **always tag `@coderabbitai`** so CR
  responds. The user reads the exchange after the fact and needs both sides of
  every disagreement on the record. (For outside-diff findings, that's the
  PR-level comment from step 4.)
- **Then report** the same numbered, grouped list — as "here's what I did and
  didn't fix, and why," not as a proposal.

One safety valve: before pushing, look at the diff. Are all the changes actually
responses to CR feedback? Did a formatter touch unrelated files? Is anything
coupled in a way you'd want a human to see first? If it looks clean, push. If
something feels off, hold it and surface the concern instead.

---

## Re-review and rate limits

- **Whether CR re-reviews on push is a repo setting:**
  `reviews.auto_review.auto_incremental_review` in `.coderabbit.yaml` (note the
  top-level `reviews:` key — it's not at the root). If it's off, pushing triggers
  nothing, and a fresh pass comes from a PR comment whose body is exactly
  `@coderabbitai review`. If the repo has **no** `.coderabbit.yaml`, CodeRabbit's
  own defaults apply — don't assume the opt-out.
- Separately, `reviews.auto_review.enabled` controls the one automatic review
  when the PR opens. With incremental review off, that first pass is free and
  every later pass is one you asked for.
- CodeRabbit rate-limits reviews (a small number per hour; check their current
  docs for the figure). Each explicit re-review request spends one, so
  consolidate a round of fixes into a single push.
- Whether to spend one is a budget call, so **make it visibly**: on a busy repo
  sharing the cap across several PRs, ask first. On a quiet one, offering a
  re-review after a fix round is reasonable — just don't fire it off silently.

---

## Good to know

- **Resolved state is a hint, not a fact.** Thread resolution lives in GitHub's
  GraphQL API, not REST. If you're inferring it from a CR reply containing
  something like "✅ Confirmed as addressed", treat it as a hint and re-read
  anything that matters.
- **CR's markdown format drifts.** Severity headers have changed shape more than
  once (a type-tag style, then a category · severity · effort triple). Regex
  parsing tends to come up empty rather than error, so if a review looks
  surprisingly clean, read the raw body to confirm it.
- **Re-gather before saying "all CR comments are addressed."** That claim is only
  as good as your last fetch — one more pull makes it solid.
