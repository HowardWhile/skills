# skills

[English](README.md) | 繁體中文

日常開發用的 [Agent Skills](https://github.com/vercel-labs/skills) 集合。一行指令安裝，免手動複製貼上。

## 快速開始

```bash
npx skills add HowardWhile/skills
```

安裝後直接在 Agent 中呼叫技能（例如 `/lazy-stage`）。

## 技能列表

| 技能 | 功能 | 呼叫方式 |
| --- | --- | --- |
| [`lazy-stage`](skills/lazy-stage/SKILL.md) | 安全 stage 本次變更（略過 `.env`、金鑰與無關檔案），並以對話語言草擬 Conventional Commits 訊息；絕不自動 commit。 | `/lazy-stage` |

## 進階安裝

```bash
# 列出所有技能
npx skills add HowardWhile/skills --list

# 只安裝單一技能
npx skills add HowardWhile/skills --skill lazy-stage

# 全域安裝
npx skills add HowardWhile/skills -g
```

## 授權條款

[MIT](LICENSE)
