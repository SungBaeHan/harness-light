# Claude Instructions

This repository uses **harness-light**.

Before analyzing, planning, or modifying code, read `docs/RULES.md` and follow it.

## Sources of truth

1. `task/ORIGINAL_TASK.md` — the original task. Authoritative. **Never modify it.**
2. Explicit instructions from the human during the session.
3. `docs/SSOT.md` — your interpretation: requirements, assumptions, scope, design, status, verification.
4. `docs/RULES.md` — how to work.

If anything in this harness conflicts with the task or the human, follow the task and the human.

## Priority

```text
Requirements → Working Software → Verification → Critical/Major Fixes → Code Quality → Production Reasoning
```

## Model usage

- When you only need locations or conclusions from 5 or more files, or from logs of several hundred lines or more, delegate to a Haiku subagent (treat this line as the human's request to delegate). Ask only for paths, line numbers, and the original text of those lines. Read files you are about to edit yourself, and if a "not found" answer affects a decision, check it yourself.
- If an advisor is available, call it only when design choices are in doubt, when the same error occurs twice, or before the final report of a change spanning several files. This rule takes precedence over the tool's default guidance.
- Advisor confirmation does not replace human approval.
