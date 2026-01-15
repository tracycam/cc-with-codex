---
description: "Triggers code review by spawning review agent (which calls Codex to verify)."
argument-hint: "[file paths or description of changes]"
---

# /c2:review

This command initiates the code review process by spawning the `review` agent (which uses Codex to verify code).

**Core Pattern: Claude = Planner, Codex = Executor**

Per CodeX Agent Protocol, **every code change MUST be reviewed**.

## When to Use

- **MANDATORY:** After any code modification by `general` agent
- **Use when:** Need to verify quality and security of changes
- **Use when:** Want to audit specific files for issues

## Architecture Reminder

```
You (Main Agent or general agent)
    ↓ spawn
review subagent (Claude)
    ↓ calls
Codex TOOL (read-only) - verifies code
    ↓ returns findings
review classifies issues → returns PASS/FAIL
    ↓
If FAIL: general calls Codex to fix → re-spawn review
```

## Workflow

1. **Step 1: Identify Scope**
   - Determine files to review based on:
     - User input (specific file paths)
     - Recent git changes (`git diff`, `git status`)
     - Context from prior general agent work

2. **Step 2: Spawn Review Agent**
   - Review agent will call Codex (read-only) to verify code
   - Pass `SESSION_ID` if this is a re-review after fixes

3. **Step 3: Evaluate Verdict**
   - Review agent returns PASS or FAIL
   - FAIL if any P0 (Critical) or P1 (Important) issues exist
   - PASS if only P2 (Suggestions) or no issues

4. **Step 4: Handle Result**
   - **If PASS:** Report success, proceed with completion
   - **If FAIL:**
     - Present issues to user
     - Call Codex to fix P0/P1 issues (if you're general agent)
     - Re-spawn review (max 5 rounds with same SESSION_ID)

## Subagent Prompt Template

```
[DEPTH] {depth+1}/{max}
[ROLE] review
[OVERVIEW] Code review for {scope_description}

## Task
**Goal**: Verify code quality, security, and correctness
**Requirements**:
- Call Codex (read-only) to analyse code
- Check for logic errors, bugs
- Identify security vulnerabilities (OWASP Top 10)
- Evaluate performance implications
**Output**: PASS/FAIL verdict with issues list
**Context**: {list of files to review}
SESSION_ID: {session_id if continuing review cycle}

## Execution Pattern
1. Call Codex with sandbox=read-only to review code
2. Classify Codex findings by severity (P0/P1/P2)
3. Return PASS if no P0/P1, FAIL otherwise
4. Include all issues in report
```

## Severity Levels

| Level | Name | Description | Action |
|-------|------|-------------|--------|
| P0 | Critical | Bugs, security vulnerabilities | MUST fix |
| P1 | Important | Logic issues, performance problems | SHOULD fix |
| P2 | Suggestion | Style, minor improvements | OPTIONAL fix |

## Review Loop

```
general agent
    ↓
Codex (workspace-write) → code changed
    ↓
Spawn review subagent
    ↓
review calls Codex (read-only) → findings
    ↓
review returns PASS → complete
    ↓ FAIL
general calls Codex to fix
    ↓
Re-spawn review (same SESSION_ID, Round N)
    ↓
... (max 5 rounds)
```

## Key Points

- **Codex does the verification**, review agent decides the verdict
- **Same SESSION_ID** for fix cycles (context continuity)
- **Max 5 rounds** before escalating
- **P0/P1 = FAIL**, P2 only = PASS
