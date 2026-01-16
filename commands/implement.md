---
description: "Executes the full CodeX workflow: analyse → plan → general(→codexcall) → review loop."
argument-hint: "[task description]"
---

# /c2:implement

This command executes the complete CodeX Agent Protocol workflow.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  High-Level Agents (general, plan, review, analyse)     │
│  - NO direct Codex access                               │
│                                                         │
│  codexcall Agent (Codex Interface Layer)                │
│  - The ONLY agent that can call Codex                   │
│                                                         │
│  Codex (Executor)                                       │
│  - Called only by codexcall                             │
└─────────────────────────────────────────────────────────┘
```

## When to Use

- **Use when:** User requests a code change, feature, or fix
- **Use when:** Task requires analysis, planning, implementation, and review

## Workflow

```
User Request
    ↓
1. Read AGENTS.md documentation
    ↓
2. Spawn [analyse] subagent
   └─ analyse spawns codexcall (read-only)
   └─ Returns: requirements analysis
    ↓
3. Spawn [plan] subagent
   └─ plan spawns codexcall (read-only)
   └─ Returns: execution plan
    ↓
4. Spawn [general] subagent for each step
   └─ general spawns codexcall (workspace-write)
   └─ general spawns [review] subagent
      └─ review spawns codexcall (read-only) to verify
   └─ If FAIL: general spawns codexcall to fix → re-spawn review
   └─ Loop until PASS (max 5 rounds)
    ↓
5. Return to user (简体中文)
```

## Step Details

### Step 1: Read AGENTS.md

Before spawning any subagent:
- Read `AGENTS.md` in project root
- Read `AGENTS.md` in relevant subdirectories
- Pass documentation to subagents

### Step 2: Analyse Requirements

```
[DEPTH] 1/3
[ROLE] analyse
[OVERVIEW] Analyse requirements for: {task_description}

## Task
**Goal**: Understand requirements, identify affected code areas
**Requirements**:
- Spawn codexcall (read-only) to investigate codebase
- Identify all files that may need changes
**Output**: Requirements analysis report

## AGENTS.md Context
{Paste relevant project conventions}
```

### Step 3: Create Plan

```
[DEPTH] 1/3
[ROLE] plan
[OVERVIEW] Plan implementation for: {task_description}

## Task
**Goal**: Create step-by-step execution plan
**Requirements**:
- Spawn codexcall (read-only) to analyse codebase
- Break task into specific, actionable steps
**Output**: Execution plan with steps and dependencies

## AGENTS.md Context
{Paste relevant project conventions}
```

### Step 4: Implement (with Review Loop)

For each step in the plan:

```
[DEPTH] 1/3
[ROLE] general
[OVERVIEW] Implement step N: {step_description}

## Task
**Goal**: {specific implementation goal}
**Requirements**: {constraints from plan}
**Output**: Code changes (verified by review)

## AGENTS.md Context
{Paste relevant project conventions}

## Execution
1. Spawn codexcall (workspace-write) to implement
2. Spawn review subagent to verify
3. If review FAILS: Spawn codexcall to fix → re-spawn review
4. Loop until PASS (max 5 rounds)
```

## Output

Return to user (in 简体中文) with:
- Summary of all changes made
- Review status (PASS after all reviews complete)
- List of modified files
- SESSION_IDs used (for reference)
