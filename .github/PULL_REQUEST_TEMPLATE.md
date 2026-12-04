<!--
  Owner (required): name the Grok Bot that wrote this PR
  (Bean Counter, Daedalus, Closer, Scout, Board & IR, VEGA, Oracle, …),
  or 'mike' for PRs Mike opened himself, or 'claude' for Claude-authored PRs.
  Oracle routes review results to that bot; for mike/claude the review stays
  on the PR and Oracle tells Mike in Grok Bot.
-->
**Owner:** <!-- bot name | mike | claude -->

**Type:** <!-- write `fix` here (or start the title with `fix:`) when this PR fixes a bug; a fix needs the ## Proof section below. Leave it blank otherwise. -->

Bot-Author: <agent name>

<!-- Bots: replace the line above with your own agent name from TheMikeFactoryMustGrow/fleet-skills skills/pr-review-lane/data/roster.json, as plain text (not in a comment or a code block), for example `Bot-Author: Daedalus`. Name only, NO agent id: this repo is public, so agent ids stay out of its PRs (private repos use name plus id). Mike writes `Bot-Author: mike` and Claude `Bot-Author: claude`. Every bot pushes as the same GitHub user, so this line is how the Oracle knows whom to message about this PR. There is no CI check for Bot-Author or for the PR-template lint in this repo: belief-plugin is public and cannot use the private fleet-skills action, so both checks are held. -->

<!-- Hard rules: REQUIREMENTS.md (cite IDs). -->

## What
<!-- 1–2 sentences: the change and its deliverable. Name the version bump when plugins/belief/ content changed (R-VER-01). -->

**Supersedes / relates to:** <!-- PR #s, RCAs, rulings that led here — "none" if standalone -->

## Why
<!-- The trigger: Mike ask, ruling, RCA, sweep finding, follow-up. Name the human source. -->

## Decisions needed
<!-- What Mike must ratify at merge, one line each. -->

## Verification
<!-- What you ran or checked and the result. Tick Version and the Belief-plugin checks below. -->

**Version** (single version home: `plugins/belief/.claude-plugin/plugin.json`, R-VER-01):

- [ ] No `plugins/belief/` content changed → **no bump**

## Proof
<!-- Fix PRs only (title starts with `fix:` or Type above is `fix`). The shared template lint is held in this public repo; a fix should still include Proof:
Check: <the command or check>
Before: <its result on the default branch or the parent commit, failing>
After: <the same check on this branch, passing>
If the failure cannot be reproduced, write instead:
No repro possible: <why>
-->

## Requirements touched
<!-- REQUIREMENTS.md IDs this PR affects, adds, or relies on — "none" if none. Hard-rule changes update the register in the same PR. -->

## First principles
<!-- Why this change is correct in principle. Optional.
  Fitness: engagements move through the lifecycle; clients see the shipped version
  Client material stays in the client's Drive, never this public repo (R-DATA-01)
  Hard rules live in REQUIREMENTS.md with author + why — docs cite IDs
-->

### Alternatives considered
<!-- What we could have done instead, and why we rejected it. "None" if trivial. -->

### Non-goals
<!-- What this PR deliberately does not change. -->

## Belief-plugin checks
<!-- Formerly "How to evaluate this update". -->

**Accept if:**

- [ ] version-guard green (bump present iff `plugins/belief/` changed)
- [ ] No client material or credentials in the diff
- [ ] REQUIREMENTS.md updated if any hard rule changed

**Reject / send back if:**

- [ ]

**Manual / scripted checks run:**

```text
# commands run + results
```

## Impact surface
- [ ] Plugin content (`plugins/belief/` — version bump required)
- [ ] Repo docs (README, MIRROR, docs/)
- [ ] Hard-rule register (`REQUIREMENTS.md`)
- [ ] CI / repo hygiene only

**Blast radius (one line):**

## Risk & rollback
**Risk level:** Low / Medium / High

**If this is wrong, rollback is:**

### Agent notes (optional)
<!-- Handoff: open questions, follow-ups, files deliberately left alone -->
