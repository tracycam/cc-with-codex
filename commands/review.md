---
description: "Triggers code review by spawning review agent (which spawns codexcall to verify)."
argument-hint: "[file paths or description of changes]"
---

# /c2:review

This command initiates the code review process.

## Architecture

```
You (Main Agent or general agent)
    ↓ spawn
review subagent (Claude)
    ↓ creates review plan (for complex tasks)
    ↓ spawns
codexcall (Codex interface)
    ↓ calls
Codex (read-only) - verifies code
    ↓ returns findings
codexcall validates → returns to review
    ↓
review classifies issues → returns PASS/FAIL
```

Per CodeX Agent Protocol, **every code change MUST be reviewed**.

## When to Use

- **MANDATORY:** After any code modification by general agent
- **Use when:** Need to verify quality and security of changes

## Workflow

1. **Step 1: Identify Scope**
   - Determine files to review from user input or recent changes

2. **Step 2: Read AGENTS.md**
   - Get project conventions for verification

3. **Step 3: Spawn Review Agent**
   - For complex tasks: review first creates review plan
   - Review spawns codexcall (read-only) to verify code

4. **Step 4: Evaluate Verdict**
   - Review returns PASS or FAIL
   - FAIL if any P0 (Critical) or P1 (Important) issues

5. **Step 5: Handle Result**
   - **If PASS:** Report success
   - **If FAIL:** Spawn codexcall to fix → re-spawn review (max 5 rounds)

## Subagent Prompt Template

```
[DEPTH] {depth+1}/{max}
[ROLE] review
[OVERVIEW] Code review for {scope_description}

## Task
**Goal**: Verify code quality, security, correctness
**SESSION_ID**: {SESSION_ID from codexcall if continuing fix cycle}
**Modified Files**:
- {file1}
- {file2}

## AGENTS.md Context
{Paste relevant project conventions}

## Acceptance Criteria
- {Criteria from original task}
```

## Severity Levels

| Level | Name | Description | Verdict |
|-------|------|-------------|---------|
| P0 | Critical | Bugs, security vulnerabilities | FAIL |
| P1 | Important | Logic issues, performance problems | FAIL |
| P2 | Suggestion | Style, minor improvements | PASS |

## Review Loop

```
general agent
    ↓
Spawn codexcall (workspace-write) → code changed
    ↓
Spawn review subagent
    ↓
review spawns codexcall (read-only) → findings
    ↓ PASS
Return success
    ↓ FAIL
general spawns codexcall to fix (same SESSION_ID)
    ↓
Re-spawn review
    ↓
... (max 5 rounds)
```
