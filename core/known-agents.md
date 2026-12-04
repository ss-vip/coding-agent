# Known Agents Cache（已知工具快取）

此檔是**資料快取，不是規則**：機制與規則在 `core/canonical.md` 與 `core/AGENTS.md`。
本檔記錄目前已驗證的實例，供安裝 agent 查證與對照；新增／修改一律經差異提案迴路
（使用者確認後才入檔，見 canonical 維護規則 7）。

## 自我識別訊號範例

| 訊號 | 指向 |
| --- | --- |
| `CODEX_HOME` 或 `~/.codex/`；`codex --version` | Codex |
| `~/.config/opencode/`（opencode.json）；`opencode --version` | OpenCode |
| `PI_CODING_AGENT_DIR`；`~/.deepai-code/` | DeepAI Code |
| `.freebuff/` 專案標記（如 `project-id`）；FreeBuff 安裝目錄 | FreeBuff（repo 標記僅旁證） |
| `HERMES_HOME`（含 config.yaml 的 skills 設定） | Hermes |

## 條件規則已知命中實例

- 私密 secret 輸入流程 → DeepAI Code
- push 前可驗證 branch/remote → DeepAI Code
- headless 預覽／可渲染輸出 → DeepAI Code
- app-owned 子代理呼叫（`delegate_task`） → DeepAI Code
- worktree／獨立 thread 隔離 → DeepAI Code
- 持久排程機制 → DeepAI Code
- read-only／研究模式預設開 shell → OpenCode V2 explore
- 先執行後驗證的執行器（basher/tmux-cli/browser-use） → FreeBuff
- 行為規則檔僅載 personality（`SOUL.md`） → Hermes

## 已驗證目的地快取

| 組裝來源 | 目的地 | Manual 觸發 |
| --- | --- | --- |
| core 原文（無條件命中） | `~/.codex/AGENTS.md` | — |
| Skill Body | `~/.agents/skills/workflow-plus/` | `$workflow-plus` |
| core + 條件命中規則 | `~/.config/opencode/AGENTS.md` | — |
| core + 條件命中規則 | `~/.AGENTS.md` | — |
| core + 條件命中規則 | `$PI_CODING_AGENT_DIR/AGENTS.md` | — |
| Skill Body | `$PI_CODING_AGENT_DIR/skills/workflow-plus/` | `/skill:workflow-plus` |
| core 前三段（Personality） | `$HERMES_HOME/SOUL.md` | — |
| Skill Body + personality 補載 | `$HERMES_HOME/skills/workflow-plus/` | `/workflow-plus` |

## Skill 補載實例（Hermes）

- frontmatter 加 `metadata`（tags: [workflow, safety, git, review, memory]／category: devops）。
- 開頭改為 `Follow SOUL.md`。
- `## Safety` 承接 Shared Core 的 Safety 內容（含「Before retrying writes, check outcome」）。
- 新增 `## Hermes`：Resolve HERMES_HOME; never reset live sessions to refresh memory. Concurrency: separate profiles/homes. Child context varies by backend/profile. Pass task/workspace/language/safety; parent verifies results.
- 新增 `## Memory`：`core/AGENTS.md` 的 `## Memory` 四點逐字複入。

## 啟用與觸發實例

Hermes 無自動觸發機制，故以 `auto_load` 預載（config.yaml）：

```yaml
skills:
  auto_load: [workflow-plus]
```

## 未驗證項

- FreeBuff 全域路徑 `~/.AGENTS.md` 依版本確認，安裝後需實測。
- `/skill:workflow-plus`（DeepAI Code 的 Manual 格式）尚未實測，安裝後驗證一次。
- Codex skills 舊版路徑 `~/.codex/skills/`；官方現為 `~/.agents/skills/`，舊徑若仍生效可保留。
