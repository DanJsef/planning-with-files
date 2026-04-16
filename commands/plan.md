---
description: "Start Manus-style file-based planning. Creates task_plan.md, findings.md, progress.md for complex tasks. Usage: /plan [plan-name]"
---

## Handling Plan Name Argument

When the user invokes `/plan` with an argument (e.g., `/plan my-feature` or `/plan My New Feature`):

1. **Validate and normalize the plan name**:
   - Must match pattern: `[a-zA-Z0-9][a-zA-Z0-9- _]*` (alphanumeric first character)
   - Convert to lowercase
   - Replace spaces with hyphens
   - Example: "My Feature" → "my-feature"

2. **Create or verify the plan directory**:
   - Target directory: `./plan/{normalized-name}/`
   - Create it if it doesn't exist: `mkdir -p ./plan/{normalized-name}/`
   - Run the init script to create the 3 planning files:
     ```
     {CLAUDE_PLUGIN_ROOT:-$HOME/.claude/plugins/planning-with-files}/scripts/init-session.sh "{the-plan-name}"
     ```
   - The init script only creates files if they don't exist, so existing plans are not overwritten

3. **Set working context**: The plan directory `./plan/{normalized-name}/` is now active

## When No Plan Name Provided

When the user invokes `/plan` without an argument:

1. **Check for existing plans**: Look for `./plan/*/task_plan.md`
2. **If plans exist**: Use the one with the most recent `task_plan.md` modification time
3. **If no plans exist**: Use root directory (backward compatible - creates task_plan.md, findings.md, progress.md in project root)

## Backward Compatibility

If `./plan/` doesn't exist and no plan name is given, the skill works exactly as before - creating files in the current directory.

## After Setup

Once the plan directory is determined and initialized, invoke the skill:

```
Invoke the planning-with-files:planning-with-files skill and follow it exactly as presented to you.
```

The skill's hooks will automatically find task_plan.md, progress.md, and findings.md in the active plan directory.
