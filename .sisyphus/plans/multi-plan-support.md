# Multi-Plan Support for planning-with-files

## TL;DR

> **Quick Summary**: Extend the planning-with-files skill to support multiple isolated plans stored in `./plan/{plan-name}/` directories, each with their own `task_plan.md`, `findings.md`, and `progress.md`. Commands gain an optional plan-name argument, with auto-detection of the most recent plan and full backward compatibility with existing root-level planning files.
> 
> **Deliverables**:
> - Modified `/plan` command supporting plan-name argument and `./plan/{name}/` structure
> - New `/plan:list` command showing all plans with status
> - Modified `/plan:status` command supporting plan-name argument
> - Updated hooks in SKILL.md to work with active plan directory
> - Updated scripts (session-catchup.py, check-complete.sh, init-session.sh) for multi-plan support
> 
> **Estimated Effort**: Medium
> **Parallel Execution**: YES - 2 waves
> **Critical Path**: Update templates → Update commands → Update scripts → Update hooks → Test

---

## Context

### Original Request
Extend the planner and implementation methods to support multiple plans. Plans should be stored inside `./plan` directory. Each plan should have its unique subdirectory where the three files will reside. Both planner and implementation commands should support specifying which plan to work on.

### Interview Summary
**Key Discussions**:
- Plans in `./plan/{name}/` with 3 files each
- Default: use most recently modified plan when no name specified
- Backward compatible: fallback to root files if no `./plan/` exists
- No migration of existing root files
- New `/plan:list` command for listing plans
- Silent fallback (no warning) for backward compatibility

**Research Findings**:
- Current commands: `commands/plan.md`, `start.md`, `status.md`
- Current scripts: `init-session.sh`, `check-complete.sh`, `session-catchup.py`
- Templates: `skills/planning-with-files/templates/`
- SKILL.md hooks reference files directly in project root

### Metis Review
**Identified Gaps** (addressed):
- Plan name validation: Restrict to `[a-zA-Z0-9][a-zA-Z0-9-_ ]*` pattern
- Tie-breaker for identical mtimes: alphabetical by name
- Error handling: Clear messages with suggestions
- Edge cases: spaces in names handled via quoting, max 64 char limit

---

## Work Objectives

### Core Objective
Add multi-plan support to planning-with-files skill while maintaining 100% backward compatibility with existing root-level planning.

### Concrete Deliverables
- `commands/plan.md` - Modified to accept optional plan-name, creates `./plan/{name}/` structure
- `commands/plan-list.md` - NEW command to list all plans with status
- `commands/status.md` - Modified to accept optional plan-name, falls back to root
- `skills/planning-with-files/scripts/init-session.sh` - Updated to support plan subdirectory creation
- `skills/planning-with-files/scripts/check-complete.sh` - Accept plan directory argument
- `skills/planning-with-files/scripts/session-catchup.py` - Detect plan subdirectories
- `SKILL.md` - Updated hooks to use active plan directory
- Templates remain unchanged (they're content-agnostic)

### Definition of Done
- [ ] `/plan new-feature` creates `./plan/new-feature/` with 3 files
- [ ] `/plan:list` shows all plans in `./plan/` with modification times
- [ ] `/plan:status new-feature` shows status from `./plan/new-feature/progress.md`
- [ ] `/plan:status` (no name) auto-detects most recent plan (including root for backward compat)
- [ ] `/plan existing-plan` switches to existing plan without recreating files
- [ ] Existing projects with root-level `task_plan.md` continue working unchanged

### Must Have
- Backward compatibility with existing root-level planning (SILENT fallback)
- Plan names normalized to lowercase for directory creation
- Clear error messages when plan not found
- Support for plan names with spaces (properly quoted)

### Must NOT Have (Guardrails)
- No plan templates or per-plan customization
- No inter-plan dependencies or linking
- No plan sharing/collaboration features
- No automatic archival
- No plan export/import bundles
- No plan cloning
- No modification of existing command interfaces (add new commands only)
- No breaking changes to backward compatibility

---

## Verification Strategy (MANDATORY)

> **ZERO HUMAN INTERVENTION** - ALL verification is agent-executed.
> Acceptance criteria requiring "user manually tests/confirms" are FORBIDDEN.

### Test Decision
- **Infrastructure exists**: NO (this is a skill modification, not code project)
- **Automated tests**: None - skill is markdown-based
- **Framework**: N/A
- **QA Policy**: Agent-executed QA scenarios only - every task will have scenarios

### QA Policy
Every task includes agent-executed QA scenarios. Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Foundation - templates/scripts):
├── Task 1: Update init-session.sh to support plan subdirectory
├── Task 2: Update check-complete.sh to accept plan directory arg
├── Task 3: Update session-catchup.py for plan subdirectory detection
└── Task 4: Update SKILL.md hooks to use active plan directory

Wave 2 (Commands - MAX PARALLEL):
├── Task 5: Modify commands/plan.md for multi-plan support
├── Task 6: Create commands/plan-list.md new command
└── Task 7: Modify commands/status.md for plan-name argument

Wave FINAL (Verification):
└── Task F1: Plan compliance audit + QA verification
```

### Dependency Matrix
- **Tasks 1-3**: None - independent script updates
- **Task 4**: Depends on understanding of Task 1-3 structure (can start in parallel)
- **Task 5**: None - can start immediately
- **Task 6**: None - can start immediately
- **Task 7**: None - can start immediately
- **Task F1**: After all tasks complete

---

## TODOs

- [x] 1. Update init-session.sh to support plan subdirectory creation

  **What to do**:
  - Modify `skills/planning-with-files/scripts/init-session.sh` to accept optional PLAN_NAME argument
  - When PLAN_NAME provided: Create `./plan/{PLAN_NAME}/` subdirectory and 3 files inside
  - When PLAN_NAME not provided: Fall back to current behavior (files in current directory)
  - Use `mktemp` or template expansion to populate files
  - Plan name normalization: convert to lowercase, replace spaces with hyphens for directory

  **Must NOT do**:
  - Don't change existing root-level file behavior when no plan name given
  - Don't create ./plan/ directory unless explicitly requested

  **Recommended Agent Profile**:
  > - **Category**: `quick`
  >   Reason: Simple shell script modification, straightforward logic
  > - **Skills**: []
  >   No special skills needed - standard bash scripting

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3)
  - **Blocks**: Task 4 (hooks update needs script changes understanding)
  - **Blocked By**: None

  **References**:
  - `skills/planning-with-files/scripts/init-session.sh` - Current script to modify
  - `skills/planning-with-files/templates/task_plan.md` - Template content
  - `skills/planning-with-files/templates/findings.md` - Template content
  - `skills/planning-with-files/templates/progress.md` - Template content

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Create plan with name
    Command: ./init-session.sh my-feature
    Expected: Creates ./plan/my-feature/ with task_plan.md, findings.md, progress.md

  Scenario: Create plan with spaces in name
    Command: ./init-session.sh "my feature"
    Expected: Creates ./plan/my-feature/ directory (normalized)

  Scenario: No plan name (backward compat)
    Command: ./init-session.sh
    Expected: Creates task_plan.md, findings.md, progress.md in current directory
  \`\`\`

  **Commit**: NO (will commit with final wave)

- [x] 2. Update check-complete.sh to accept plan directory argument

  **What to do**:
  - Modify `skills/planning-with-files/scripts/check-complete.sh` to accept optional PLAN_DIR argument
  - Default (no argument): Check `task_plan.md` in current directory (backward compat)
  - With argument: Check `{PLAN_DIR}/task_plan.md`
  - Keep exit 0 always - this is for status reporting only

  **Must NOT do**:
  - Don't change default behavior when called without arguments
  - Don't add any new dependencies

  **Recommended Agent Profile**:
  > - **Category**: `quick`
  >   Reason: Simple bash script modification, grep patterns already exist
  > - **Skills**: []
  >   No special skills needed

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3)
  - **Blocks**: Task 4
  - **Blocked By**: None

  **References**:
  - `skills/planning-with-files/scripts/check-complete.sh` - Current script to modify
  - Uses grep patterns for `### Phase` and `**Status:**` format

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Check plan in subdirectory
    Command: ./check-complete.sh ./plan/my-feature
    Expected: Checks ./plan/my-feature/task_plan.md and reports status

  Scenario: Default (backward compat)
    Command: ./check-complete.sh
    Expected: Checks task_plan.md in current directory
  \`\`\`

  **Commit**: NO

- [x] 3. Update session-catchup.py for plan subdirectory detection

  **What to do**:
  - Modify `skills/planning-with-files/scripts/session-catchup.py` to detect plans in `./plan/*/` subdirectories
  - When searching for most recent plan, check `./plan/*/` first, then fall back to root
  - Update PLANNING_FILES constant path resolution to handle plan subdirectories
  - Keep existing Claude Code and Codex session detection logic intact

  **Must NOT do**:
  - Don't break existing session recovery for root-level planning files
  - Don't change the JSONL parsing logic

  **Recommended Agent Profile**:
  > - **Category**: `unspecified-high`
  >   Reason: Python script modification, need to understand existing logic thoroughly
  > - **Skills**: []
  >   Standard Python, file path manipulation

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2)
  - **Blocks**: Task 4
  - **Blocked By**: None

  **References**:
  - `skills/planning-with-files/scripts/session-catchup.py` - Full file to modify
  - PLANNING_FILES constant at line 22
  - `has_planning_files` check at line 378-380
  - `get_session_candidates` function for session detection

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Detect plans in ./plan/ subdirectories
    Precondition: ./plan/my-feature/task_plan.md exists with recent modification
    Command: python session-catchup.py
    Expected: Recognizes plan in ./plan/my-feature/ as active planning session

  Scenario: Backward compat with root files
    Precondition: task_plan.md in root, no ./plan/ directory
    Command: python session-catchup.py
    Expected: Works exactly as before - recognizes root files
  \`\`\`

  **Commit**: NO

- [x] 4. Update SKILL.md hooks to use active plan directory

  **What to do**:
  - Modify hooks in `skills/planning-with-files/SKILL.md` to detect and use active plan directory
  - Add logic to detect `./plan/*/` subdirectories and use most recent
  - If no `./plan/` exists, fall back to current directory (backward compat)
  - Update PreToolUse hook to read from correct plan directory
  - Update PostToolUse hook to write to correct plan directory
  - Update Stop hook to call check-complete.sh with correct plan directory

  **Must NOT do**:
  - Don't break existing hook behavior when no ./plan/ exists
  - Don't add dependencies to external tools

  **Recommended Agent Profile**:
  > - **Category**: `unspecified-high`
  >   Reason: Must understand hook system and plan detection logic
  > - **Skills**: []
  >   Pattern matching, file system detection

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3)
  - **Blocks**: Task F1
  - **Blocked By**: None (but understanding from Tasks 1-3 helps)

  **References**:
  - `skills/planning-with-files/SKILL.md` - Lines 6-24 contain hooks
  - Hook UserPromptSubmit at line 8-10: reads task_plan.md and progress.md
  - Hook PreToolUse at line 11-15: reads task_plan.md
  - Hook PostToolUse at line 16-20: prompts to update progress.md
  - Hook Stop at line 21-24: calls check-complete.sh

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Hook reads from plan subdirectory
    Precondition: ./plan/my-feature/ exists with files
    When: Any tool is used
    Expected: Hook reads task_plan.md from ./plan/my-feature/

  Scenario: Hook writes to plan subdirectory
    Precondition: ./plan/my-feature/ is active
    When: User writes a file edit
    Expected: PostToolUse suggests updating progress.md in ./plan/my-feature/

  Scenario: Backward compat - no ./plan/
    Precondition: No ./plan/ directory exists
    When: Hooks run
    Expected: Works exactly as before - reads/writes root files
  \`\`\`

  **Commit**: NO

- [x] 5. Modify commands/plan.md for multi-plan support

  **What to do**:
  - Update `commands/plan.md` to support optional PLAN_NAME argument
  - Syntax: `/plan [plan-name]`
  - If PLAN_NAME provided:
    - Create `./plan/{PLAN_NAME}/` directory if doesn't exist
    - Initialize 3 template files inside using init-session.sh logic
    - If plan already exists, switch to it (no recreation)
  - If PLAN_NAME not provided:
    - Detect most recent plan in `./plan/*/` OR
    - Fall back to root files if no ./plan/ exists (silent, backward compat)
  - Plan name validation: `[a-zA-Z0-9][a-zA-Z0-9- _]*` pattern
  - Normalize: lowercase, spaces to hyphens for directory name

  **Must NOT do**:
  - Don't break existing `/plan` without arguments behavior
  - Don't delete or overwrite existing plan files

  **Recommended Agent Profile**:
  > - **Category**: `unspecified-high`
  >   Reason: Command file modification, needs understanding of command syntax
  > - **Skills**: []
  >   No special skills needed

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 6, 7)
  - **Blocks**: Task F1
  - **Blocked By**: Tasks 1, 4 (need init-session and hooks updated first)

  **References**:
  - `commands/plan.md` - Current command file to modify
  - `skills/planning-with-files/scripts/init-session.sh` - File creation logic
  - `skills/planning-with-files/templates/` - Template files to use

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Create new plan with name
    Command: /plan my-feature
    Expected: Creates ./plan/my-feature/ with task_plan.md, findings.md, progress.md

  Scenario: Switch to existing plan
    Command: /plan existing-feature (where ./plan/existing-feature/ exists)
    Expected: No files created, just activates that plan

  Scenario: Auto-detect most recent (no name)
    Precondition: ./plan/ has multiple plans
    Command: /plan
    Expected: Uses plan with latest modification time

  Scenario: Backward compat - no ./plan/
    Precondition: No ./plan/ directory, but task_plan.md in root exists
    Command: /plan
    Expected: Uses root files, silent fallback
  \`\`\`

  **Commit**: NO

- [x] 6. Create commands/plan-list.md new command

  **What to do**:
  - Create NEW file `commands/plan-list.md`
  - Purpose: List all available plans in `./plan/` with status summary
  - Output format:
    ```
    Plans in ./plan/:
    ├── {plan-name} (modified: YYYY-MM-DD HH:MM)
    └── {plan-name} (modified: YYYY-MM-DD HH:MM)
    
    Total: N plans
    ```
  - Each plan line shows: name, last modification time of progress.md
  - Sort by modification time (most recent first)
  - If no plans exist: "No plans found. Use /plan [name] to create one."
  - If `./plan/` doesn't exist: "No plans found. Use /plan [name] to create one."

  **Must NOT do**:
  - Don't modify any existing files
  - Don't create any files - just read and display

  **Recommended Agent Profile**:
  > - **Category**: `quick`
  >   Reason: Simple read-only command, straightforward implementation
  > - **Skills**: []
  >   No special skills needed

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 5, 7)
  - **Blocks**: Task F1
  - **Blocked By**: None

  **References**:
  - `commands/status.md` - Reference for output format styling
  - `skills/planning-with-files/scripts/init-session.sh` - Directory listing patterns

  **Acceptance Criteria**:

  \`\`\`
  Scenario: List multiple plans
    Precondition: ./plan/ contains plan-a and plan-b
    Command: /plan:list
    Expected Output:
      Plans in ./plan/:
      ├── plan-a (modified: 2026-04-15 10:30)
      └── plan-b (modified: 2026-04-16 14:22)
      
      Total: 2 plans

  Scenario: No plans exist
    Precondition: ./plan/ is empty or doesn't exist
    Command: /plan:list
    Expected Output: "No plans found. Use /plan [name] to create one."
  \`\`\`

  **Commit**: NO

- [x] 7. Modify commands/status.md for plan-name argument

  **What to do**:
  - Update `commands/status.md` to accept optional PLAN_NAME argument
  - Syntax: `/plan:status [plan-name]`
  - If PLAN_NAME provided:
    - Read status from `./plan/{PLAN_NAME}/progress.md`
    - Read phase info from `./plan/{PLAN_NAME}/task_plan.md`
  - If PLAN_NAME not provided:
    - Detect most recent plan in `./plan/*/` OR
    - Fall back to root files if no ./plan/ (silent, backward compat)
  - Keep existing status format and icons unchanged
  - Update "Files Check" to show plan-specific files

  **Must NOT do**:
  - Don't change the status display format (icons, layout)
  - Don't break existing `/plan:status` without arguments behavior

  **Recommended Agent Profile**:
  > - **Category**: `quick`
  >   Reason: Simple command modification, existing format preserved
  > - **Skills**: []
  >   No special skills needed

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 5, 6)
  - **Blocks**: Task F1
  - **Blocked By**: None

  **References**:
  - `commands/status.md` - Current command file to modify
  - Already has status extraction logic to reuse

  **Acceptance Criteria**:

  \`\`\`
  Scenario: Status with plan name
    Command: /plan:status my-feature
    Expected: Shows status from ./plan/my-feature/progress.md and task_plan.md

  Scenario: Status without name (most recent)
    Precondition: ./plan/ has multiple plans
    Command: /plan:status
    Expected: Shows status from most recently modified plan

  Scenario: Backward compat - no ./plan/
    Precondition: No ./plan/ directory, root files exist
    Command: /plan:status
    Expected: Shows status from root files, silent fallback
  \`\`\`

  **Commit**: NO

---

## Final Verification Wave (MANDATORY)

- [x] F1. **Plan Compliance Audit + QA Verification** — `unspecified-high`

  **What to do**:
  Read the plan end-to-end. For each task:
  - Verify implementation exists (read file, check content)
  - Run QA scenarios from each task
  - Verify acceptance criteria pass
  
  **Specific checks**:
  1. `init-session.sh my-plan` creates `./plan/my-plan/` with 3 files
  2. `check-complete.sh ./plan/my-plan` works with subdirectory
  3. `session-catchup.py` detects plans in `./plan/`
  4. SKILL.md hooks use active plan directory
  5. `/plan my-feature` creates plan in correct location
  6. `/plan:list` shows all plans
  7. `/plan:status my-feature` shows correct plan status
  8. Backward compatibility: commands work with root files when no ./plan/

  **Output**: 
  \`\`\`
  Must Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT
  \`\`\`

  **Commit**: YES

---

## Commit Strategy

- Single commit for all changes with message: `feat: add multi-plan support for ./plan/{name}/ structure`

---

## Success Criteria

### Verification Commands
```bash
# Create new plan
ls ./plan/my-feature/  # Should show: task_plan.md, findings.md, progress.md

# List plans
cat ./plan/  # Should show plan names with modification times

# Status with plan name
cat ./plan/my-feature/progress.md  # Should show progress for that plan

# Status without plan name (most recent)
# Should use most recently modified plan in ./plan/ OR root files if no ./plan/
```

### Final Checklist
- [ ] All commands accept optional plan-name argument
- [ ] `/plan:list` shows all plans in ./plan/ with status
- [ ] Auto-detection of most recent plan works correctly
- [ ] Silent backward compatibility fallback to root files preserved
- [ ] Plan names with spaces work correctly
- [ ] Clear error messages when plan not found