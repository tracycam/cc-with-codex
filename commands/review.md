---
description: "Triggers mandatory code review for quality and security assurance."
argument-hint: "[file paths or description of changes]"
---

# /c2:review

This command initiates the mandatory code review process using the `review` agent. Per CodeX Agent Protocol, **every code change MUST be reviewed**.

## When to Use

- **MANDATORY:** After any code modification by `general` agent
- **Use when:** Need to verify quality and security of changes
- **Use when:** Want to audit specific files for issues

## Workflow

1. **Step 1: Identify Scope**
   - Determine files to review based on:
     - User input (specific file paths)
     - Recent git changes (`git diff`, `git status`)
     - Context from prior general agent work

2. **Step 2: Launch Review Agent**
   - Invoke `c2:review` agent with identified scope
   - Include any specific focus areas (security, performance, etc.)
   - Pass `SESSION_ID` if this is a re-review after fixes

3. **Step 3: Evaluate Verdict**
   - Review agent returns PASS or FAIL
   - FAIL if any P0 (Critical) or P1 (Important) issues exist
   - PASS if only P2 (Suggestions) or no issues

4. **Step 4: Handle Result**
   - **If PASS:** Report success to user, proceed with completion
   - **If FAIL:**
     - Present issues to user
     - Invoke `c2:general` to fix P0/P1 issues
     - Re-invoke review (max 5 rounds with same SESSION_ID)

## Subagent Prompt Template

```
[DEPTH] 1/3
[ROLE] review
[OVERVIEW] Code review for {scope_description}

## Task
**Goal**: Review code changes for quality, security, and correctness
**Requirements**:
- Check for logic errors, bugs
- Identify security vulnerabilities (OWASP Top 10)
- Evaluate performance implications
- Assess code style and maintainability
**Output**: Review report with PASS/FAIL verdict
**Context**: {list of files to review}
SESSION_ID: {session_id if continuing review cycle}
```

## Severity Levels

| Level | Name | Description | Action |
|-------|------|-------------|--------|
| P0 | Critical | Bugs, security vulnerabilities | MUST fix |
| P1 | Important | Logic issues, performance problems | SHOULD fix |
| P2 | Suggestion | Style, minor improvements | OPTIONAL fix |

## Review Loop

```
general (code change)
    ↓
review → PASS → complete
    ↓ FAIL
fix issues (general)
    ↓
review (same SESSION_ID, Round N)
    ↓
... (max 5 rounds)
```
