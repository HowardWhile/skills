---
name: lazy-stage
description: "Stage current git changes and draft a commit message in the user's language without committing."
disable-model-invocation: true
---

Stage the current git changes and draft an appropriate commit message without running `git commit`.

Inspect `git status --short` and recent `git log --oneline -n 10`. If there are no changes, tell the user and stop.

Stage only the files belonging to the current change with `git add <files>`. Skip unrelated changes, build artifacts, or sensitive files (`.env`, keys, tokens, credentials) and warn the user.

Read `git diff --cached` and draft a Conventional Commits message matching the repo's style, written in the user's conversation language unless another language is requested. Add a short bullet body only for multi-file or non-trivial changes.

Reply with the staged files and the suggested commit message in a fenced code block. Never commit unless explicitly asked.
