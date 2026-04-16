---
description: "Show current planning status at a glance - phases, progress, and any logged errors."
---

Read task_plan.md from the current project directory and display a compact status summary.

## Arguments

- `PLAN_NAME` (optional): Name of the plan to show status for. When provided, reads from `./plan/{PLAN_NAME}/progress.md` and `./plan/{PLAN_NAME}/task_plan.md`.

## Base Path Resolution

1. If `PLAN_NAME` is provided:
   - Use `./plan/{PLAN_NAME}/` as the base path
2. If `PLAN_NAME` is not provided:
   - Check if `./plan/` directory exists with subdirectories
   - If yes, find the most recently modified subdirectory in `./plan/`
   - Use that subdirectory as the base path (e.g., `./plan/{most-recent}/`)
   - If no `./plan/` subdirectories exist, fall back to root `./`

## What to Show

1. **Current Phase**: Extract from "## Current Phase" section
2. **Phase Progress**: Count phases and their status (pending/in_progress/complete)
3. **Phase List**: Show each phase with status icon
4. **Errors**: Count entries in "## Errors Encountered" table if present
5. **Files Check**: Confirm which planning files exist at the resolved base path

## Status Icons

- `[ ]` or "pending" → ⏸️
- "in_progress" → 🔄
- `[x]` or "complete" → ✅
- "failed" or "blocked" → ❌

## Output Format

```
📋 Planning Status

Current: Phase {N} of {total} ({percent}%)
Status: {status_icon} {status_text}

  {icon} Phase 1: {name}
  {icon} Phase 2: {name} ← you are here
  {icon} Phase 3: {name}
  ...

Files: task_plan.md {✓|✗} | findings.md {✓|✗} | progress.md {✓|✗}
Errors logged: {count}
```

## If No Planning Files Exist

```
📋 No planning files found

Run /plan to start a new planning session.
```

## Keep It Brief

This is a quick status check, not a full report. Show just enough to answer "where am I?" without re-reading all the files.

(End of file - total 59 lines)
