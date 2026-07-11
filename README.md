# Vibe Coding Copilot — 安裝說明

一個通用的軟體開發副駕駛 Skill，不綁定特定專案類型（iOS / Android / Web / LINE LIFF 皆適用）。
用同一套紀律化節奏（讀取 → 檢視 → 確認任務 → 測試 → 收工）帶你完成每一次開發 session。

## 安裝方式（擇一，依你使用的環境）

### 方式一：Claude Code / VSCode 內的 Claude Code

把整個 `vibe-coding-copilot` 資料夾放到你的個人 skills 目錄：

```bash
mkdir -p ~/.claude/skills
cp -r vibe-coding-copilot ~/.claude/skills/
```

放好之後，**所有專案**（不需要每個專案重複設定）在使用 Claude Code 時都會自動可用。
你可以打開任一專案資料夾，直接說「我要開始開發」測試看看是否有觸發。

> 如果你想只在單一專案生效，改放到該專案的 `.claude/skills/` 底下即可（專案層級優先於個人層級）。

### 方式二：claude.ai 網頁版

1. 把 `vibe-coding-copilot` 資料夾整個壓縮成 `.zip`（確保 `SKILL.md` 在 zip 的最上層，不要多包一層資料夾）
2. 到 claude.ai → 右上角帳號設定 → **Settings > Capabilities**（或 Features）→ **Skills**
3. 點選上傳，選擇剛剛的 zip 檔
4. 需要開啟 **code execution** 功能才能使用自訂 Skills（Free / Pro / Max / Team / Enterprise 皆支援）

上傳後，之後在 claude.ai 的**任何對話**（不限某個 Project）符合觸發條件時都會自動載入。

## 使用方式

不需要手動「呼叫」這個 skill，Claude 會依對話內容自動判斷是否該用。直接說：

- 「我要開始開發 XX 功能」
- 「繼續上次沒做完的 OO」
- 「收工，幫我整理今天的紀錄」

如果想強制跳過某個步驟，直接說「跳過」；遇到緊急 bug 想插隊處理，直接描述問題並說「緊急插入」。

## 搭配使用：專案的 CLAUDE.md

這個 Skill 只負責「節奏與流程」，**不包含專案細節**。建議每支專案的 CLAUDE.md 只保留專案特定資訊（技術棧、目錄結構、特殊規範），流程邏輯完全交給這個 Skill 處理，避免每支專案重複維護同一套流程。範本請見 `CLAUDE.md.template`。
