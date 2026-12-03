# skills

[English](README.md) | 繁體中文

可重複使用的 Agent 技能（Skills）集合。

## 技能列表

<!-- 在此新增你的技能 -->

| 技能 | 說明 |
| --- | --- |
| [`lazy-stage`](skills/lazy-stage/SKILL.md) | 將本次變更加入 git stage，並以使用者熟悉的語言產生合適的 commit 訊息（不自動 commit）。 |

## 安裝方式

透過 [`npx skills`](https://github.com/vercel-labs/skills) 直接從此儲存庫安裝技能：

```bash
# 互動式選擇或安裝所有技能
npx skills add HowardWhile/skills

# 列出可用技能
npx skills add HowardWhile/skills --list

# 安裝指定技能
npx skills add HowardWhile/skills --skill lazy-stage

# 全域安裝
npx skills add HowardWhile/skills -g
```

## 授權條款

本專案採用 [MIT License](LICENSE) 授權。
