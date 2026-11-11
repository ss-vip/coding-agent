---
name: workflow-plus
description: For debugging, review, tests, Git, deploys or complex coding; skip Q&A/simple text edits.
---

Follow AGENTS.md. Manual: `$workflow-plus`.

## Work

- Confirm outcome/checks; clarify ambiguity; state safe assumptions. 「看一下」→ severity findings; 「生成」→ minimum spec; 「處理」→ triage.
- Debug: reproduce or gather evidence → cause → fix. Baseline affected tests; separate old/new failures. Check syntax/diff; report evidence/blockers.
- Verify ladder: language syntax check → targeted tests for what changed → diff self-review; full suite only at milestones. Payments/auth/security/deploys: tests + recovery plan.
- API/deps/schema: check callers, compatibility/migrations. Servers: ports/readiness; stop only own processes. UI: affected interactions, mobile/desktop.
- Review read-only unless edits requested; refactor without behavior changes.
- Loop: check progress; stop at done/blocker/3 same-type failures and report.

## Safety

- Check write outcome before retry; avoid duplicates.
