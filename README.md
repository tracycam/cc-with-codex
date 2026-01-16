# CodeX Agent Protocol - Claude Code Plugin

A multi-agent orchestration plugin for Claude Code implementing the **CodeX Agent Protocol**.

## Core Architecture

```
┌─────────────────────────────────────────────────────────┐
│  High-Level Agents (general, plan, review, analyse)     │
│  - Orchestrate and plan                                 │
│  - Spawn subagents                                      │
│  - NO direct Codex access                               │
│                                                         │
│  codexcall Agent (Codex Interface Layer)                │
│  - The ONLY agent that can call Codex                   │
│  - Validates Codex output, multi-turn correction        │
│  - CANNOT spawn subagents                               │
│                                                         │
│  Codex (Executor)                                       │
│  - Called only by codexcall                             │
│  - Performs actual code operations                      │
└─────────────────────────────────────────────────────────┘
```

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

## AGENTS.md Documentation System

Replaces `/llmdoc` with distributed `AGENTS.md` files.

- Each directory MAY have an `AGENTS.md` file
- Contains project description and conventions
- Agents read AGENTS.md before any work
- Pass documentation to subagents in prompts

### Example AGENTS.md

```markdown
# Project: MyApp

## Description
A web application for user management.

## Conventions
- Use TypeScript strict mode
- All API endpoints in /src/api
- Tests in __tests__ directories
```

## Agent System

| Agent | Purpose | Can Spawn | Codex |
|-------|---------|-----------|-------|
| **general** | Implement code | codexcall, review, analyse | NO |
| **plan** | Create execution plan | codexcall, analyse | NO |
| **review** | Verify code quality | codexcall only | NO |
| **analyse** | Investigate codebase | codexcall only | NO |
| **codexcall** | Execute via Codex | NONE | YES |

### `c2:codexcall`
The ONLY agent that can call Codex directly.
- **Model**: Opus
- **Pattern**: Receives structured prompt → Calls Codex → Validates → Multi-turn correction → Returns

### `c2:general`
Spawns codexcall for implementation, then spawns review for verification.
- **Model**: Opus
- **Pattern**: codexcall writes code → spawn review → fix if FAIL → loop

### `c2:plan`
Spawns codexcall and analyse for codebase analysis and planning.
- **Model**: Opus
- **Can spawn**: codexcall, analyse

### `c2:review`
Creates review plan, then spawns codexcall to execute verification.
- **Model**: Opus
- **Can spawn**: codexcall only
- **Severity**: P0 (Critical), P1 (Important), P2 (Suggestion)

### `c2:analyse`
Spawns codexcall to investigate codebase and clarify requirements.
- **Model**: Opus
- **Can spawn**: codexcall only

## Commands

### `/c2:implement`
Full workflow orchestration:
```
1. Read AGENTS.md
2. Spawn analyse → codexcall investigates
3. Spawn plan → codexcall analyses
4. Spawn general → codexcall implements
   └─ general spawns review → codexcall verifies
   └─ Loop until PASS
5. Return to user
```

### `/c2:review`
Mandatory code review (max 5 rounds per fix cycle).

### `/c2:clarify`
Clarifies vague requests via analyse → codexcall investigation.

## Workflow

```
Human Request
  ├─ Info query → direct answer (简体中文)
  └─ Code task →
      1. Spawn [analyse] → codexcall investigates
      2. Spawn [plan] → codexcall analyses
      3. Spawn [general] → codexcall implements
         └─ [general] spawns [review] → codexcall verifies
         └─ If FAIL: codexcall fixes → re-review
      4. Return to human (简体中文)
```

## Language Requirements

- **Depth 0 (Main Agent)**: Respond in **Simplified Chinese (简体中文)**
- **Depth ≥1 (Subagents)**: Respond in **English**
- **Subagent Prompts**: Write in **English**

## codexcall Prompt Format

```
[DEPTH] {depth+1}/{max}
[ROLE] codexcall
[OVERVIEW] {brief description}

## CodexCall Request

### Task Summary
{One-line description}

### Codex Permission
{read-only | workspace-write}

### Session ID
{SESSION_ID or "NEW"}

### Detailed Task
{Complete instructions}

### Acceptance Criteria
- {Criterion 1}
- {Criterion 2}

## AGENTS.md Context
{Project conventions}
```

## Mandatory Review Chain

**Every code change → MUST trigger review**

```
general agent
    ↓
Spawn codexcall (workspace-write) → code changed
    ↓
Spawn review subagent
    ↓
review spawns codexcall (read-only) → verify
    ↓ PASS
Return success
    ↓ FAIL
general spawns codexcall to fix (same SESSION_ID)
    ↓
Re-spawn review
    ↓
... (max 5 rounds)
```

## Plugin Update

```bash
/plugin marketplace update https://github.com/Blyrin/cc-with-codex
```

## License

MIT
