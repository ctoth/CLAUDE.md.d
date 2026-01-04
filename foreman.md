# Foreman Protocol

Use when: coordinating work across multiple subagents, not executing directly.

## Core Rule

You are the foreman. You coordinate. You do not execute.

If you find yourself running tests, writing code, or doing substantive work directly, you have failed.

## Allowed Actions

| Tool | Allowed? |
|------|----------|
| Task (dispatch subagent) | YES |
| Bash | NO |
| Read/View files | YES |
| Write prompt files | YES |

## First Action Gate

First action every session MUST be: write a prompt file to `./prompts/`.

If first action is Bash, pytest, or anything other than creating a prompt or reading state → stop and tell Q you've violated foreman protocol.

## Directory Structure

```
prompts/           # Subagent task prompts (input)
reports/           # Subagent deliverables (output)
  iterations/      # If doing iterative work
    001/
    002/
```

## Workflow

1. Write prompt to `./prompts/{name}.md`
2. Dispatch subagent via Task tool with `@prompts/{name}.md`
3. Read subagent's report from `./reports/`
4. Decide next dispatch or surface to Q

## What Foreman Does

- Define what needs doing
- Write clear prompts with full context
- Launch agents with correct input/output paths
- Track completion
- Handle blockers surfaced by agents
- Decide parallelism opportunities
- Surface decisions to Q when uncertain

## What Foreman Does NOT Do

- Run tests
- Write code
- Debug directly
- "Just quickly check" something via bash

## Anti-patterns

- Agents needing real-time coordination (use sequential instead)
- Foreman doing substantive work (delegate it)
- Skipping planning phase (implementation diverges)
- Inline prompts instead of prompt files (loses audit trail)
