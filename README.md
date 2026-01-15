# CodeX Agent Protocol - Claude Code Plugin

A multi-agent orchestration plugin for Claude Code implementing the **CodeX Agent Protocol**.

## Core Philosophy

```
┌─────────────────────────────────────────────────────────┐
│  Claude Agent = Planner (规划器)                        │
│  - Orchestrates workflow                                │
│  - Spawns Claude subagents                              │
│  - Makes decisions                                      │
│                                                         │
│  Codex = Executor (执行者)                              │
│  - Called as a TOOL by Claude agents                    │
│  - Performs actual code operations                      │
│  - CANNOT spawn subagents                               │
└─────────────────────────────────────────────────────────┘
```

**Key Distinction:**
- **Claude Agent** → can spawn subagents, does planning and coordination
- **Codex Tool** → executes code tasks, returns results, NO subagents

## Quick Start

### Step 1: Install Plugin

```bash
# Add plugin marketplace source
/plugin marketplace add https://github.com/Blyrin/cc-with-codex

# Install c2 plugin
/plugin install c2@cc-with-codex
```

### Step 2: Configure Codex MCP (Required)

Install Codex MCP: <https://github.com/GuDaStudio/codexmcp>

**Prerequisites**: Install `uv` tool first.
- Windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
- Mac/Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`

**Installation**:

```bash
# Remove old codex if exists
claude mcp remove codex

# Install Codex MCP
claude mcp add codex -s user --transport stdio -- uvx --from git+https://github.com/GuDaStudio/codexmcp.git codexmcp
```

### Step 3: Set System Prompt

Copy the contents of `CLAUDE.example.md` to your `~/.claude/CLAUDE.md` file.

## Architecture

### Execution Pattern

Every Claude agent follows this pattern:

```
Claude Agent receives task
    ↓
1. Call Codex TOOL to EXECUTE the work
    ↓
2. Spawn Claude subagent to VERIFY (if needed)
    ↓
3. Loop until quality gate passes
    ↓
4. Return result to parent
```

### Depth System

| Depth | Strategy | Codex Usage | Can Spawn |
|-------|----------|-------------|-----------|
| 0 | **Orchestrate** | Via subagents | All agents |
| 1 | **Balance** | workspace-write/read-only | review, analyse |
| 2 | **Execute** | read-only | analyse only |
| 3 | **Terminal** | read-only | NONE |

### Role System

| Role | Codex Sandbox | Purpose | Can Spawn |
|------|---------------|---------|-----------|
| `general` | workspace-write | Code/refactor/debug | review, analyse |
| `review` | read-only | Quality gate | analyse |
| `analyse` | read-only | Technical investigation | analyse |
| `plan` | read-only | Task planning | analyse |

## Agents

### `c2:general`
Calls Codex (workspace-write) to implement code, then spawns review subagent.
- **Model**: Sonnet
- **Pattern**: Codex writes code → spawn review → fix if FAIL → loop

### `c2:review`
Calls Codex (read-only) to verify code, returns PASS/FAIL verdict.
- **Model**: Haiku
- **Severity**: P0 (Critical), P1 (Important), P2 (Suggestion)

### `c2:analyse`
Calls Codex (read-only) to investigate codebase and clarify requirements.
- **Model**: Haiku
- **Use instead of**: Explore Agent, Plan Agent (for investigation)

### `c2:plan`
Calls Codex (read-only) to analyse codebase and create execution plans.
- **Model**: Haiku

## Commands

### `/c2:implement`
Full workflow orchestration:
```
1. Spawn analyse → Codex investigates
2. Spawn plan → Codex analyses for planning
3. Spawn general → Codex implements
   └─ general spawns review → Codex verifies
   └─ Loop until PASS
4. Return to user
```

### `/c2:review`
Mandatory code review (max 5 rounds per fix cycle).

### `/c2:clarify`
Clarifies vague requests via analyse agent (Codex investigates).

## Main Agent Workflow

```
Human Request
  ├─ Info query → direct answer (简体中文)
  └─ Code task →
      1. Spawn [analyse] → Codex investigates
      2. Spawn [plan] → Codex analyses
      3. Spawn [general] → Codex implements
         └─ [general] spawns [review] → Codex verifies
         └─ If FAIL: Codex fixes → re-review
      4. Return to human (简体中文)
```

## Language Requirements

- **Depth 0 (Main Agent)**: Respond in **Simplified Chinese (简体中文)**
- **Depth ≥1 (Subagents)**: Respond in **English**
- **Subagent Prompts**: Write in **English**

## Subagent Prompt Template

```
[DEPTH] {depth+1}/{max}
[ROLE] {general|review|analyse|plan}
[OVERVIEW] {one-line context}

## Task
**Goal**: {specific, verifiable}
**Requirements**: {constraints}
**Output**: {Report|Code|Plan}
**Context**: {files}

## Execution Pattern
1. Call Codex with sandbox={mode}
2. {Role-specific follow-up}
3. Return structured result

{Optional: SESSION_ID}
```

## Mandatory Review Chain

**Every code change by Codex → MUST trigger review subagent**

```
general agent
    ↓
Codex (workspace-write) → code changed
    ↓
Spawn review subagent
    ↓
review calls Codex (read-only)
    ↓ PASS
Return success
    ↓ FAIL
general calls Codex to fix → re-spawn review
    ↓
... (max 5 rounds)
```

## Plugin Update

```bash
/plugin marketplace update https://github.com/Blyrin/cc-with-codex
```

## License

MIT
