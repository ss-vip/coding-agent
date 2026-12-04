# Coding Agent Configuration

**自用** 讓 AI Agent 如 Codex、Hermes、OpenCode 等工具自動安裝設定；以簡短規則統一工作方式加載使用。

## 架構

- **`core/AGENTS.md`** — 純 Shared Core 行為規則，任何工具可直接掛載的本文。
- **`core/canonical.md`** — 能力條件規則、workflow-plus Skill 本體、安裝前自我評估
  （第 0 步自我識別 → adopt/adapt/skip）、未知工具發現程序與維護規則。純機制，不限定工具。
- **`core/known-agents.md`** — 已知工具的**資料快取**（訊號範例、條件命中實例、
  已驗證目的地、未驗證項）；僅供查證，更新需經差異提案迴路（使用者確認）。

各工具的目的地檔由 agent 依 canonical 組裝產生：Shared Core ＋「能力條件規則」中
條件命中的規則（工具與版本先經第 0 步自我識別，不寫死任何工具）。
安裝到該工具的固定路徑。各家工具（Codex／OpenCode／DeepAI 等）只認固定檔名與路徑，
不能直接載 canonical，也未驗證 include/symlink（Windows symlink 需開發者模式），
故採「安裝時組裝」而非引用。

風格：繁中台灣用語；結論先行，說明取捨與證據，長度隨任務比例。
流程：釐清 → 執行 → 驗證 → 回報；安全：原生權限優先、保護秘密；續作筆記見下節。

## 安裝（由 AI agent 執行）

Canonical 內含「自我識別（第 0 步）」與「安裝前自我評估」：agent 先確認自身工具名、
版本與偵測依據（版本無法驗證時保守判定為 skip），再依 adopt／adapt／skip 判定每個候選項目——
工具已有內建等效功能（native memory、plan mode、sandbox、subagent、secret 管理等）
時只補差集、不得重複載入；依賴不存在的指令就略過；安裝後產出報告。

| 組裝來源 | 目的地 | Manual 觸發 |
| --- | --- | --- |

已驗證的目的地快取見 **`core/known-agents.md`**（含 Hermes 的 config.yaml `auto_load` 範例與未驗證項清單）；未列出的工具依 canonical 的「未知工具發現程序」。

## 記憶

生成的記憶、計畫與心得草稿放 Git-ignored temp/；正式文件只在任務授權時更新。原生記憶維持工具自己的位置。

只有需要續作／換工具時才寫 temp/memory/，結構如下：

```text
temp/memory/
├── INDEX.md          每個活躍任務一行，先讀這個
├── _TEMPLATE.md      開新任務複製用
├── active/<task-id>.md   進行中
└── done/<task-id>.md     已完成
```

- 開工前先在工作檔寫認領行（`<tool> <date>`）；完成後移到 done/，檔尾加一段「Learned」。
- 可重用的心得另存 temp/knowledge/；INDEX.md 同一任務同一時間只有一個寫入者。

工作檔模板：

```markdown
# Task
<目標>
# Claimed
<tool> <date>
# State
repo/branch、目前進度與阻塞
# Checks
測試命令及結果；未測就明說
# Next
下一個具體步驟
# Learned
<完成後才寫>
```

清理時保留未完成任務；temp/ 不會自動同步或備份。
