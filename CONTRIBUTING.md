# Contributing

- Hard rules live in `REQUIREMENTS.md` (id / requirement / author / why /
  enforcement). Docs cite IDs; they do not restate the register.
- PRs use the shared What / Why / Decisions needed / Verification template (`.github/PULL_REQUEST_TEMPLATE.md`), plus the ## Belief-plugin checks section. This repo is public, so the shared template lint and Bot-Author CI checks are held; authors still fill the template, and Bot-Author is name-only (no agent id).
- **Submit discipline (R-PR-01): draft = still working; ready-for-review is
  the done-signal, flipped by the authoring session itself the moment the
  Accept-if checks pass (CI green where CI applies) — never left to a human.**
- Any `plugins/belief/` change bumps the plugin version in the same PR
  (R-VER-01); client material never enters this repo (R-DATA-01).
