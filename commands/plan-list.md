---
description: "List all available plans in ./plan/ with status summary."
---

Read all plan directories in `./plan/` and display a compact list with modification times.

## What to Show

1. **Plan Name**: Directory name of each plan in `./plan/`
2. **Modification Time**: Last modification time of the plan's `progress.md` file
3. **Sort Order**: By modification time (most recent first)

## Output Format

```
Plans in ./plan/:
├── {plan-name} (modified: YYYY-MM-DD HH:MM)
└── {plan-name} (modified: YYYY-MM-DD HH:MM)

Total: N plans
```

## If No Plans Exist

```
No plans found. Use /plan [name] to create one.
```

## Implementation Notes

- Each plan directory in `./plan/` represents a single plan
- Get modification time from the `progress.md` file inside each plan directory
- If `./plan/` directory does not exist, show the "No plans found" message
- If a plan directory has no `progress.md`, skip that plan or show "N/A" for time
- Use filesystem modification time (stat), not content parsing
