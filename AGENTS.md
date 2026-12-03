# AGENTS.md

Instructions for AI coding agents working in this repository.

## Repository Overview

This repository is a collection of reusable agent skills compatible with [`npx skills`](https://github.com/vercel-labs/skills), licensed under the MIT License.

## Directory Structure

All skills must live under `skills/<skill-name>/` with a `SKILL.md` entry point so `npx skills add` can automatically discover them:

```text
skills/
└── <skill-name>/
    ├── SKILL.md          # Required: skill metadata (YAML frontmatter) and instructions
    ├── scripts/          # Optional: helper scripts invoked by the skill
    ├── references/       # Optional: supporting documentation or templates
    └── assets/           # Optional: static files used by the skill
```

## Authoring Conventions

- **Skill naming**: Use lowercase `kebab-case` for skill directory names and the `name` field in frontmatter.
- **`SKILL.md` frontmatter**: Every `SKILL.md` must start with valid YAML frontmatter containing at least `name` and `description`:
  ```yaml
  ---
  name: my-skill
  description: Clear, concise description of what the skill does and when to trigger it.
  ---
  ```
- **Clarity & conciseness**: Write clear, actionable instructions in `SKILL.md`. Keep large reference materials in `references/` and link to them rather than bloating `SKILL.md`.
- **No secrets or machine-specific paths**: Never hardcode personal absolute paths, credentials, tokens, or private URLs.

## Documentation Sync

Whenever you add, rename, update, or remove a skill:

1. Update the skills table in [README.md](README.md) (English).
2. Update the matching skills table in [README_zh.md](README_zh.md) (Traditional Chinese).

## General Guidelines

- Make minimal, focused changes that directly address the task.
- Verify skill discovery locally with `npx skills add . --list` and test any scripts or examples before finishing.
- Respect the repository's [LICENSE](LICENSE) (MIT).
