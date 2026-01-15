---
description: "Executes the full CodeX workflow: analyse → plan → general → review loop."
argument-hint: "[task description]"
---

# /c2:implement

This command executes the complete CodeX Agent Protocol workflow for code implementation tasks. It orchestrates all four agents in the correct sequence.

## When to Use

- **Use when:** User requests a code change, feature, or fix
- **Use when:** Task requires analysis, planning, implementation, and review
- **Goal:** Execute the full Main Agent workflow

## Workflow

```
User Request
    ↓
1. [analyse] → Clarify requirements
    ↓
2. [plan] → Create execution plan
    ↓
3. Loop for each step:
   [general] → Implement code
       ↓
   [review] → Quality check
       ↓ FAIL
   Fix and re-review (max 5 rounds)
    ↓
4. Final verification → Return to user
```

## Step Details

### Step 1: Analyse Requirements

```
[DEPTH] 1/3
[ROLE] analyse
[OVERVIEW] Analyse requirements for: {task_description}

## Task
**Goal**: Understand requirements, identify affected code areas
**Requirements**:
- Read /llmdoc for project context
- Identify all files that may need changes
- Clarify any ambiguities in requirements
**Output**: Requirements analysis report
**Context**: /llmdoc/index.md, relevant source files
```

### Step 2: Create Plan

```
[DEPTH] 1/3
[ROLE] plan
[OVERVIEW] Plan implementation for: {task_description}

## Task
**Goal**: Create step-by-step execution plan
**Requirements**:
- Break task into specific, actionable steps
- Identify dependencies between steps
- Define acceptance criteria
**Output**: Execution plan with steps and dependencies
**Context**: Analysis report from Step 1
```

### Step 3: Implement (Loop)

For each step in the plan:

```
[DEPTH] 1/3
[ROLE] general
[OVERVIEW] Implement step N: {step_description}

## Task
**Goal**: {specific implementation goal}
**Requirements**: {constraints from plan}
**Output**: Code changes
**Context**: {relevant files}
```

### Step 4: Review (Mandatory)

After each general step:

```
[DEPTH] 1/3
[ROLE] review
[OVERVIEW] Review implementation of step N

## Task
**Goal**: Verify code quality and security
**Requirements**: Check for bugs, security issues, performance
**Output**: PASS/FAIL verdict with issues list
**Context**: {modified files}
SESSION_ID: {session_id for review cycle}
```

## Output

Return to user with:
- Summary of all changes made
- Review status (PASS after all reviews complete)
- List of modified files
- Any recommendations or notes
