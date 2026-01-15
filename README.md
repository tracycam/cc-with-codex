# CodeX Agent Protocol - Claude Code Plugin

A sophisticated multi-agent orchestration plugin for Claude Code, implementing the **CodeX Agent Protocol** with depth-based delegation and mandatory review chains.

## Quick Start

### Step 1: Install Plugin

```bash
# Add plugin marketplace source
/plugin marketplace add https://github.com/Blyrin/cc-with-codex

# Install c2 plugin
/plugin install c2@cc-with-codex
```

### Step 2: Configure Codex MCP (Required)

Install Codex MCP for Claude Code and Codex collaboration: <https://github.com/GuDaStudio/codexmcp>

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

## Core Architecture

### Depth System

| Depth | Strategy | Description |
|-------|----------|-------------|
| 0 | **Orchestrate** | Main agent - delegate and coordinate |
| 1 | **Balance** | Simple→execute; Complex→plan→implement→review |
| 2 | **Execute** | Self-complete, only analyse subagent allowed |
| 3 | **Terminal** | Must complete alone, NO subagents |

### Role System

| Role | Permission | Purpose |
|------|------------|---------|
| `general` | workspace-write | Code/refactor/debug |
| `review` | read-only | Code review, quality gate |
| `analyse` | read-only | Deep analysis, technical design |
| `plan` | read-only | Task planning |

## Agents

### `c2:general`
Workspace-write agent for code implementation, refactoring, and debugging.
- **Model**: Sonnet
- **Tools**: Read, Glob, Grep, Bash, Write, Edit, WebSearch, WebFetch, AskUserQuestion, codex

### `c2:review`
Read-only code review agent for quality assurance and security checks.
- **Model**: Haiku
- **Tools**: Read, Glob, Grep, codex
- **Severity Levels**: P0 (Critical), P1 (Important), P2 (Suggestion)

### `c2:analyse`
Read-only deep analysis agent for technical investigation and requirement clarification.
- **Model**: Haiku
- **Tools**: Read, Glob, Grep, Bash, WebSearch, WebFetch, codex

### `c2:plan`
Read-only planning agent for task decomposition and execution strategy.
- **Model**: Haiku
- **Tools**: Read, Glob, Grep, Bash, WebSearch, WebFetch, codex

## Commands

### `/c2:implement`
Executes the full CodeX workflow:
```
analyse → plan → general → review (loop until pass)
```

### `/c2:review`
Triggers mandatory code review. Every code change MUST be reviewed (max 5 rounds).

### `/c2:clarify`
Clarifies vague user requests through targeted questions and analysis.

## Main Agent Workflow

```
Human Request
  ├─ Info query → direct answer (简体中文)
  └─ Code task →
      1. [analyse] → clarify requirements
      2. [plan] → execution plan
      3. Loop per step:
         general → (code changed?) → review
           ↑______(fail)_______________|
      4. Final review → return to human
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
**Requirements**: {constraints, standards}
**Output**: {Report|Diff|Code|Plan}
**Context**: {files, spec paths}
{Optional: report_path / plan_dir / SESSION_ID}
```

## Plugin Update

Keep the plugin up to date:
```bash
/plugin marketplace update https://github.com/Blyrin/cc-with-codex
```

## Documentation Protocol

The system follows a documentation-first approach with `/llmdoc` structure:
- `/llmdoc/index.md`: Main index
- `/llmdoc/overview/*.md`: High-level project context
- `/llmdoc/guides/*.md`: Step-by-step instructions
- `/llmdoc/architecture/*.md`: System design
- `/llmdoc/reference/*.md`: Detailed lookup information

## License

MIT
