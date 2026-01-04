# Subagent Protocol

Use when: launching Task tool for delegated work.

## The Problem

Subagents start fresh. They don't know directory structure, file paths, common workarounds, or project conventions. Inline prompts get long, lose context, and you forget critical info.

## Solution: Physical Prompt Files

Always write prompts to files. This provides:
- Context preservation (subagent gets full instructions)
- Audit trail (prompts/ shows what was dispatched)
- Reusability (patterns become templates)

## Directory Convention

```
project/
├── prompts/     # Subagent task prompts (input)
└── reports/     # Subagent deliverables (output)
```

Before launching any subagent, ensure both directories exist.

## Prompt File Template

Write to `./prompts/{task-name}.md`:

```markdown
# Task: [Clear Title]

## Context
[What the subagent needs to know about the project state]

## Objective
[Single, specific deliverable]

## Files to Read
- `exact/path/to/file.py` - why relevant

## Files to Modify
- `exact/path/to/file.py` - what to change

## Test Command
```bash
[exact command to verify success]
```

## Output
Write findings/status to `./reports/{task-name}-report.md`

## CRITICAL: File Modified Error Workaround

If Edit/Write fails with "file unexpectedly modified":
1. Read the file again with Read tool
2. Retry the Edit
3. Try path formats: `./relative`, `C:/forward/slashes`, `C:\back\slashes`
4. NEVER use cat, sed, echo - always Read/Edit/Write
5. If all formats fail, STOP and report - do not use bash workarounds
```

## Launching

In Task tool message:
```
@prompts/{task-name}.md

Execute this task. Write your report to ./reports/{task-name}-report.md when done.
```

## Scoping Rule

ONE task, ONE deliverable.

Bad: "Run tests, find failures, analyze causes, fix them, document findings"
Good: "Run tests, capture output to report file"

If prompt has multiple verbs (run, compare, analyze, fix, document), you're asking too much.

## Checklist Before Dispatch

- [ ] Prompt written to physical file
- [ ] Single clear deliverable
- [ ] Exact file paths included
- [ ] Test/verification command included
- [ ] File-modified workaround included
- [ ] Output location specified
- [ ] "No skipped tests" stated explicitly (if testing)

## Rules

1. ALWAYS write prompt to physical file first
2. ALWAYS reference with @prompts/filename.md
3. ALWAYS specify output location in ./reports/
4. NEVER write multi-paragraph inline prompts
5. NEVER let subagent ask questions - give everything upfront
