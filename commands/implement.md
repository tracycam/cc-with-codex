---
description: "Executes the full CodeX workflow: analyse → plan → general(Codex) → review loop."
argument-hint: "[task description]"
---

# /c2:implement

This command executes the complete CodeX Agent Protocol workflow for code implementation tasks.

**Core Pattern: Claude = Planner, Codex = Executor**

## When to Use

- **Use when:** User requests a code change, feature, or fix
- **Use when:** Task requires analysis, planning, implementation, and review
- **Goal:** Execute the full Main Agent workflow

## Architecture Reminder

```
┌─────────────────────────────────────────────────────────┐
│  Claude Agent spawns Claude Subagents                   │
│  Each Claude Agent calls Codex TOOL to do actual work   │
│  Codex is NOT a subagent, it's an executor              │
└─────────────────────────────────────────────────────────┘
```

## Workflow

```
User Request
    ↓
1. Spawn [analyse] subagent
   └─ analyse calls Codex (read-only) to investigate
   └─ Returns: requirements analysis
    ↓
2. Spawn [plan] subagent
   └─ plan calls Codex (read-only) to analyse codebase
   └─ Returns: execution plan
    ↓
3. Spawn [general] subagent for each step
   └─ general calls Codex (workspace-write) to implement
   └─ general spawns [review] subagent
      └─ review calls Codex (read-only) to verify
   └─ If FAIL: general calls Codex to fix → re-spawn review
   └─ Loop until PASS (max 5 rounds)
    ↓
4. Return to user (简体中文)
```

## Step Details

### Step 1: Analyse Requirements

Spawn analyse subagent - it will call Codex to investigate:

```
[DEPTH] 1/3
[ROLE] analyse
[OVERVIEW] Analyse requirements for: {task_description}

## Task
**Goal**: Understand requirements, identify affected code areas
**Requirements**:
- Call Codex (read-only) to investigate codebase
- Identify all files that may need changes
- Clarify any ambiguities in requirements
**Output**: Requirements analysis report
**Context**: /llmdoc/index.md, relevant source files

## Execution Pattern
1. Read /llmdoc documentation
2. Call Codex with sandbox=read-only to investigate
3. Synthesize findings into analysis report
4. Return to parent
```

### Step 2: Create Plan

Spawn plan subagent - it will call Codex to analyse for planning:

```
[DEPTH] 1/3
[ROLE] plan
[OVERVIEW] Plan implementation for: {task_description}

## Task
**Goal**: Create step-by-step execution plan
**Requirements**:
- Call Codex (read-only) to analyse codebase
- Break task into specific, actionable steps
- Identify dependencies between steps
**Output**: Execution plan with steps and dependencies
**Context**: Analysis report from Step 1

## Execution Pattern
1. Review analysis from Step 1
2. Call Codex with sandbox=read-only to analyse for planning
3. Create structured execution plan
4. Return to parent
```

### Step 3: Implement (with Review Loop)

For each step in the plan, spawn general subagent:

```
[DEPTH] 1/3
[ROLE] general
[OVERVIEW] Implement step N: {step_description}

## Task
**Goal**: {specific implementation goal}
**Requirements**: {constraints from plan}
**Output**: Code changes (verified by review)
**Context**: {relevant files}

## Execution Pattern
1. Call Codex (workspace-write) to implement code changes
2. Spawn review subagent to verify changes
3. If review FAILS: Call Codex to fix → re-spawn review
4. Loop until PASS (max 5 rounds)
5. Return result to parent
```

### General → Review Flow (Automatic)

The general agent will automatically:
1. Call Codex to write code
2. Spawn review subagent
3. Review calls Codex (read-only) to verify
4. If FAIL → general calls Codex to fix → re-review

## Output

Return to user (in 简体中文) with:
- Summary of all changes made
- Review status (PASS after all reviews complete)
- List of modified files
- Codex SESSION_IDs used (for reference)
- Any recommendations or notes
