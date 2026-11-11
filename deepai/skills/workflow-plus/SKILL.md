---
name: workflow-plus
description: Use when debugging, reviewing code, writing tests, doing Git work, deploys, or multi-step coding. Reproduce the failure, identify the cause, fix, then run targeted checks. Also trigger on 「看一下」「處理」 even when the user never says debug. Skip simple Q&A and prose-only edits.
---

Follow AGENTS.md. Manual: `/skill:workflow-plus`.

## Work

- Verify ladder: language syntax check → targeted tests for what changed → diff self-review; full suite only at milestones.
- API/deps/schema: check callers, compatibility/migrations. Servers: ports/readiness; stop only own processes. UI: affected interactions, mobile/desktop.
- Review read-only unless edits requested; refactor without behavior changes.
- Loop: check progress; stop at done/blocker/3 same-type failures and report.

## Review

- Report severity, file:line, impact and the minimal fix; do not edit unless asked.
- When receiving review feedback, verify each finding before applying it; never comply blindly.

## Done

- Name the check that would fail if the implementation is wrong; run it; report command and result.
- If a check was not run, say so explicitly; before retrying a write, confirm the previous attempt failed.

## Delegation

- Re-run each review round with the original brief, prior findings and unresolved objections; track rounds by taskId. Verify child results yourself.
