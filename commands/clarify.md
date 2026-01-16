---
description: "Clarifies vague user requests through analyse agent (which spawns codexcall to investigate)."
argument-hint: "[optional: user's vague request]"
---

# /c2:clarify

This command helps clarify vague or ambiguous user requests.

## Architecture

```
Main Agent (you)
    ↓ spawn
analyse subagent (Claude)
    ↓ spawns
codexcall (Codex interface)
    ↓ calls
Codex (investigates codebase)
    ↓ returns findings
codexcall validates → returns to analyse
    ↓
analyse synthesizes → returns to you
    ↓
You ask user clarifying questions
```

## When to Use

- **Use when:** User's request is too vague to act upon
- **Goal:** Transform vague requests into concrete, actionable tasks

## Workflow

1. **Step 1: Read AGENTS.md**
   - Read `AGENTS.md` in project root
   - Understand project structure and capabilities

2. **Step 2: Spawn Analyse Agent**
   - Analyse will spawn codexcall (read-only) to investigate
   - codexcall calls Codex to examine codebase

3. **Step 3: Formulate Clarifying Questions**
   - Based on analyse findings, create option-based questions
   - Questions should guide user toward specific outcomes

4. **Step 4: Ask User**
   - Use `AskUserQuestion` tool to present options
   - Maximum 4 questions, each with 2-4 options

5. **Step 5: Create Action Plan**
   - Based on user's responses, determine next agent to spawn
   - Do NOT jump to implementation - clarify first

## Subagent Prompt Template

```
[DEPTH] 1/3
[ROLE] analyse
[OVERVIEW] Clarify user request: "{user_request}"

## Task
**Goal**: Identify what aspects of the codebase relate to this request
**Requirements**:
- Spawn codexcall (read-only) to investigate codebase
- Identify 3-5 possible interpretations of the request
- Suggest clarifying questions
**Output**: Analysis report with recommended questions

## AGENTS.md Context
{Paste relevant project conventions}
```

## Output

After clarification is complete, return with:
- Clear understanding of user intent
- Specific, actionable next steps
- Recommended agent to spawn (general, plan, or analyse)
