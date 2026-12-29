# AI Handoff｜AI 對話存檔與讀檔

AI 聊久了會忘記規則、重複犯錯。這個 Skill 把進度整理成一份 `HANDOFF.md`，讓你換新對話，或換另一個 AI，都能接著做。

> **English:** A portable Agent Skill that saves a long AI conversation into a one-page `HANDOFF.md`, so a new chat or a different AI can pick up the work. Say "save handoff" in the old chat and "resume handoff" in the new one. Instructions are in Traditional Chinese; the skill replies in your language.

## 怎麼用

1. 在舊對話說：**幫我存檔交接**
2. 檢查 AI 整理出的紀錄，並複製或存成 `HANDOFF.md`
3. 開新對話，貼上紀錄，說：**讀取交接進度**
4. AI 會先說出它的理解，你確認後才開始做

建議每完成一個階段就存一次，不要等 AI 已經混亂才存。

## 安裝

| 你用的工具 | 做法 |
|---|---|
| Claude | 下載 `ai-handoff.zip`，在 Skills 頁面上傳 |
| Gemini | 在網頁版的 Skills 頁面上傳 `SKILL.md` 或 `ai-handoff.zip` |
| ChatGPT | 帳號有 Skills 上傳功能時，上傳 `ai-handoff.zip`；沒有就用純文字版 |
| Claude Code | 把 `skills/ai-handoff` 資料夾放進 `~/.claude/skills/` |
| Codex CLI | 把 `skills/ai-handoff` 資料夾放進 `~/.codex/skills/` |
| 其他 AI | 複製 [PROMPT.md](PROMPT.md) 的文字貼進對話 |

各平台的選單位置和開放方案可能會變，以你帳號裡看到的為準。

## 檔案

- [`skills/ai-handoff/SKILL.md`](skills/ai-handoff/SKILL.md)：Skill 本體
- [`PROMPT.md`](PROMPT.md)：純文字版
- [`examples/HANDOFF.md`](examples/HANDOFF.md)：交接紀錄範例
- `ai-handoff.zip`：上傳用的安裝檔

## 注意

- 它不會增加 AI 的記憶上限，也無法修好 App 本身的當機。
- 摘要可能遺漏或寫錯，換對話前請看一遍。
- 公開 `HANDOFF.md` 前，先確認裡面沒有密碼、金鑰或個人資料。

## 授權

[MIT](LICENSE)：任何人都能免費使用、修改和分享，保留授權聲明即可。
