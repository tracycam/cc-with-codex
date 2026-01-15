---
description: "Clarifies vague user requests through targeted questions and analysis."
argument-hint: "[optional: user's vague request]"
---

# /c2:clarify

This command helps clarify vague or ambiguous user requests by leveraging the `analyse` agent and asking targeted questions.

## When to Use

- **Use when:** User's request is too vague to act upon (e.g., "fix it", "add a thing", "make it better")
- **Goal:** Transform vague requests into concrete, actionable tasks

## Workflow

1. **Step 1: Gather Context**
   - Read `/llmdoc/index.md` and relevant documentation
   - Understand project structure and capabilities

2. **Step 2: Launch Analyse Agent**
   - Invoke `c2:analyse` with depth 1/3 to investigate the request context
   - Prompt should ask: "What aspects of the codebase might relate to this request?"

3. **Step 3: Formulate Clarifying Questions**
   - Based on analysis, create option-based questions
   - Questions should guide user toward specific outcomes
   - Example: Instead of "What do you want?", ask "Are you trying to: (a) Add new feature, (b) Fix a bug, (c) Refactor existing code?"

4. **Step 4: Ask User**
   - Use `AskUserQuestion` tool to present options
   - Maximum 4 questions, each with 2-4 options

5. **Step 5: Create Action Plan**
   - Based on user's responses, formulate concrete investigation questions
   - Invoke `c2:analyse` to gather specific technical information
   - Do NOT jump to implementation - clarify first

## Subagent Prompt Template

```
[DEPTH] 1/3
[ROLE] analyse
[OVERVIEW] Clarify user request: "{user_request}"

## Task
**Goal**: Identify what aspects of the codebase relate to this request
**Requirements**:
- Read /llmdoc for context
- Identify 3-5 possible interpretations of the request
- Suggest clarifying questions
**Output**: Analysis report with recommended questions
**Context**: /llmdoc/index.md, project documentation
```

## Output

After clarification is complete, return to the main agent with:
- Clear understanding of user intent
- Specific, actionable next steps
- Recommended agent to use (general, plan, or analyse)
