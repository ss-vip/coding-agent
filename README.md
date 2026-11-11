# Coding Agent Configuration

**自用** Codex、DeepAI、OpenCode V2、FreeBuff、Hermes prompt 設定；以簡短規則統一工作方式，供不同工具及模型使用。

## 功能

- **風格**：繁中台灣用語；結論先行，說明取捨與證據，長度隨任務比例。
- **流程**：釐清 → 執行 → 驗證 → 回報；重用、最小修改、相關測試。
- **安全**：依工具原生權限執法、保護秘密；續作筆記見下節。

## 安裝

| 來源 | 目的地 |
| --- | --- |
| `codex/AGENTS.md` | `~/.codex/AGENTS.md` |
| `codex/skills/workflow-plus/` | `~/.codex/skills/workflow-plus/`（`$CODEX_HOME/skills`；舊 host 若用 `~/.agents/skills/` 保留可載入者） |
| `opencode/AGENTS.md` | `~/.config/opencode/AGENTS.md` |
| `freebuff/.AGENTS.md` | `~/.AGENTS.md`（Freebuff 保證載入專案內 `AGENTS.md`，全域路徑依版本確認） |
| `deepai/AGENTS.md` | `$PI_CODING_AGENT_DIR/AGENTS.md`（DeepAI Code 為 `~/.deepai-code/userdata/deepai/pi/deepai/AGENTS.md`；亦可在 Settings 貼入） |
| `deepai/skills/workflow-plus/` | `$PI_CODING_AGENT_DIR/skills/workflow-plus/`（同上的 DeepAI Code agent 目錄） |
| `hermes/SOUL.md` | `$HERMES_HOME/SOUL.md` |
| `hermes/skills/workflow-plus/` | `$HERMES_HOME/skills/workflow-plus/` |

- `other/AGENTS.md` 供其他工具使用，目的地依該工具規定。
- Hermes 的 HERMES_HOME 使用實際資料目錄（Windows 常見 `%LOCALAPPDATA%\hermes`）；在 config.yaml 啟用 skill：

```yaml
skills:
  auto_load: [workflow-plus]
```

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
