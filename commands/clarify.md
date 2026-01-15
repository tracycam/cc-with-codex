---
description: "Clarifies vague user requests through analyse agent (which calls Codex to investigate)."
argument-hint: "[optional: user's vague request]"
---

# /c2:clarify

This command helps clarify vague or ambiguous user requests by leveraging the `analyse` agent (which uses Codex to investigate).

**Core Pattern: Claude = Planner, Codex = Executor**

## When to Use

- **Use when:** User's request is too vague to act upon
- **Goal:** Transform vague requests into concrete, actionable tasks

## Architecture Reminder

```
Main Agent (you)
    ↓ spawn
analyse subagent (Claude)
    ↓ calls
Codex TOOL (investigates codebase)
    ↓ returns findings
analyse synthesizes → returns to you
    ↓
You ask user clarifying questions
```

## Workflow

1. **Step 1: Gather Context**
   - Read `/llmdoc/index.md` and relevant documentation
   - Understand project structure and capabilities

2. **Step 2: Spawn Analyse Agent**
   - Analyse agent will call Codex (read-only) to investigate
   - Codex investigates what aspects of codebase relate to request

3. **Step 3: Formulate Clarifying Questions**
   - Based on Codex findings (via analyse agent), create option-based questions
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
- Call Codex (read-only) to investigate codebase
- Identify 3-5 possible interpretations of the request
- Suggest clarifying questions
**Output**: Analysis report with recommended questions
**Context**: /llmdoc/index.md, project documentation

## Execution Pattern
1. Read /llmdoc for project context
2. Call Codex with sandbox=read-only to investigate
3. Based on Codex findings, identify interpretations
4. Return analysis with suggested questions
```

## Output

After clarification is complete, return with:
- Clear understanding of user intent
- Specific, actionable next steps
- Recommended agent to spawn (general, plan, or analyse)
