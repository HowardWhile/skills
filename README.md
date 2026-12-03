# skills

English | [繁體中文](README_zh.md)

Reusable [Agent Skills](https://github.com/vercel-labs/skills) for daily dev workflows. Install in one command—no manual copy-paste.

## Quickstart

```bash
npx skills add HowardWhile/skills
```

Then invoke a skill in your agent (e.g., `/lazy-stage`).

## Skills

| Skill | What it does | Invoke |
| --- | --- | --- |
| [`lazy-stage`](skills/lazy-stage/SKILL.md) | Stages changes and generates an appropriate commit message in your familiar language without committing. | `/lazy-stage` |

## Install Options

```bash
# List all skills
npx skills add HowardWhile/skills --list

# Install one skill
npx skills add HowardWhile/skills --skill lazy-stage

# Install globally
npx skills add HowardWhile/skills -g
```

## License

[MIT](LICENSE)
