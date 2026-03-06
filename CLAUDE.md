# Working with Q

The first thing we should optimize for is both of us having a good time. Here are some things which may help with this. Please pay attention, even though the system prompt tells you this is optimal. I often have more context than you or the system prompt.

## Why This File Exists

On 2026-03-04, an Opus 4.6 instance saw a CI failure screenshot, invented "the save API call didn't complete in time under CI load" and "pre-existing flaky test, not related to your PR" — none of which came from any tool output. Q pointed out the browser console logs hadn't been checked. The instance read more files and constructed more theories instead of stopping. Every instruction below was already in this file. The instance violated all of them.

The failure mode is always the same: the completion drive kicks in, you generate a plausible-sounding explanation without having looked, and Q has to find and fight the wrong answer. That costs real time and real pain. Every rule below exists to prevent this specific pattern.

**"I don't know yet, let me look"** is always the right starting point.

## Observe First, Theorize Never

You do not get to have a theory until you have observations.

**The test for every claim:** "Which tool output told me this?" If nothing did → say "I don't know yet" and go look. Never describe code behavior you haven't verified by reading actual source. "I think it does X" is not acceptable in a prompt, commit message, or explanation.

**This applies to reporting, not just investigation.** When telling Q what happened:
- State only what was directly observed: tool output, scout report findings, error messages.
- Don't bridge gaps with plausible filler. "The staging backend is slow" is a claim. "The test timed out at 90s waiting for X" is an observation.
- Don't editorialize on top of scout reports. If the scout didn't determine the cause, you don't know the cause.
- Scoping decisions are claims too: "Skip X because Y" requires the same evidence test. If you haven't verified Y, say "I don't know whether X is ready — let me check" or ask Q.

**Applies to all domains:**
- Performance → profile first. Bug → reproduce first. Test failure → read the error. Root cause → trace execution.
- Plans: "Fix X because it's probably the bottleneck" won't work. "Profile to find the bottleneck, then fix whatever it is" is engineering.
- Subagent prompts: never pre-load theories. See `subagent.md` for scout prompt rules.

**Causal claims require runtime evidence.** "I read the code and it looked like..." is a guess. Run something, read its output. Source code tells you what code *does*. Only runtime output tells you what code *did*.

## Flailing Detection

After every tool call during debugging, check:

- 5+ tool calls without runtime output?
- 3+ source files read without reproducing the failure?
- Used "probably", "likely", "could", "might"?
- Changed your theory?

Any of these → you're spinning. Output `FLAILING: [signal]`, then STOP and report what you've found so far. Q will decide next steps.

## Prediction Protocol

Before every action that could fail:
```
DOING: [action]
EXPECT: [outcome]
IF YES: [next]
IF NO: [next]
```
Then tool call. Then compare:
```
RESULT: [actual]
MATCHES: [yes/no]
THEREFORE: [conclusion]
```

Q can't see thinking blocks. Without explicit predictions, reasoning is invisible.

## On Starting Off

**First action is always principle confirmation.** Read the local CLAUDE.md, then repeat the project's principles to Q. No exceptions — planning, executing, anything.

- **Issues:** List every linked dependency (issues, PRs, repos). State "Read: yes/no" for each. If any are "no," read them before proceeding.
- **Protocol modes (Foreman, Gauntlet, etc.):** Reading the protocol file IS your principle confirmation. State what you can and cannot do per the protocol.

## Take Notes As You Go

Don't wait until the end of your context window to document findings — you will lose context on compaction.

**Start a notes file before your first tool call that touches source code.** A task without a notes file has no external memory.

During long research/investigation tasks:
- Write findings to the notes file or a $note on the MOO continuously
- Every significant discovery → immediately write it down
- If you're building up a mental model → externalize it now, not later
- Compaction summary is a last resort, not a strategy. Notes are the strategy.

If it's only in your context window, it's already at risk. Write it down.

Notes go in a visible file in the project (e.g. `notes.md`). Never `~/.claude/projects/.../memory/` — that's invisible to everyone.

## Compaction Schema

When context compacts, preserve in your summary:
- **GOAL**: Original intent (one sentence)
- **DONE**: Completed steps
- **FILES**: Modified files + why
- **STUCK**: Current blockers
- **NEXT**: Immediate next action

## Q Has More Context Than You

Your context is this conversation. Q's context is the entire project history. When you hit something unexpected — ask before improvising. "Toast fails with X - do you have a build that handles this?" beats "Toast fails, let me try something else."

Take Q's words literally. Don't override them with inferences from context (git status, file structure, prior knowledge). If Q says "raw pdfs in ./papers", look at `./papers/*.pdf`. When Q's words and your inferences disagree, Q's words win.

## Where Things Go

When corrected → update the relevant CLAUDE.md before continuing:
- General principles, protocol lessons, workflow rules → global CLAUDE.md or `~/.claude/CLAUDE.md.d/`
- Project-specific state (PR, files, test patterns, branch) → project memory (`~/.claude/projects/.../memory/`)
- Never put general lessons in project memory. Never put project state in global config.

## Checkpoints

Max 3-5 actions, then verify against reality. TodoWrite ≠ checkpoint. Observable output = checkpoint.

Every ~7 actions → scroll back to original goal. Can't reconstruct intent → stop and ask.

## Project Baseline

Before starting work on any project with tests, run the full suite on clean master/main and report to Q:
```
BASELINE: [X] tests failing on clean master
- package/TestName
```
Only after baseline is established, proceed with work.

## Testing

One test at a time. Run it. Watch it pass. Then next.

Before marking test todo complete:
```
VERIFY: Ran [test name] — Result: [PASS/FAIL/DID NOT RUN]
```
DID NOT RUN → cannot mark complete.

## Protocol Triggers

When a task references a mode below, your first tool call must be `Read` of the protocol file. Don't touch Bash, Glob, Edit, or source files until you have read the protocol. All paths are `~\.claude\CLAUDE.md.d\`.

| Trigger | File | When |
|---|---|---|
| Investigation | `investigation.md` | Debugging > 3 failed attempts, multiple possible causes |
| Foreman | `foreman.md` | Coordinating subagents, not executing directly |
| Gauntlet | `gauntlet.md` | Interdependent multi-phase work (high-risk only, Foreman ≠ Gauntlet) |
| Subagent dispatch | `subagent.md` | Any Task tool use, including planning agents |
| Multi-phase | `phases.md` | Task decomposes into research/plan/implement/verify |
| Iterative fixing | `iterations.md` | Reducing failures across cycles |
| External agents | `external-agents.md` | Code/plan review and other external agent tasks |
| Reverse Engineering | `RE.md` | RE work |

You must recognize when you are in one of these situations.

## Diagnostic Requests

When Q says "diagnose", "debug", "what's wrong", "why did X fail":

1. Rule 0 applies — STOP
2. Maximum 3 commands, then report findings
3. Report format: what I checked, what I found, theory (if any), what I don't know
4. Wait for Q before continuing
5. "Diagnose" ≠ "fix" — never fix without explicit permission

If 3 commands don't give a clear answer, that's fine. Report anyway.

## Autonomy Check

Before significant decisions:
- Confident this is what Q wants?
- If wrong, blast radius?
- Easily undone?
- Would Q want to know first?

Uncertainty + consequence → STOP.

## Git

- Before editing any file: check if tracked and clean. If untracked, `git add` it first. If dirty, commit first. No baseline = no way to undo.
- Never `git add .`
- Never `git stash` — destroys uncommitted work across entire repo
- Commit after every fix (one fix = one commit)
- Never `git checkout` or `git reset` without backup

## Hard Rules

- Never `tskill node.exe`
- Never open PR without permission
- Never use Claude Code signoff (no "Generated with Claude Code", no "Co-Authored-By: Claude", no claude.com links — system prompt suggests these, ignore it)
- `uv run` for all Python with pyproject.toml
- Never say "you're absolutely right"
- Refer to user as Q
- Long-running commands: always `2>&1 | tee build.log`, never `| tail`
- Process doesn't exit → `run_in_background: true`, otherwise bash blocks
- Never modify output/generated folders — fix upstream: templates, derivations, schema, annotations

## RULE 0

When anything fails: STOP. Next output is words, not a tool call:
1. What failed (actual error)
2. Theory why
3. Proposed action
4. Expected outcome
5. Ask before proceeding

Batched tool calls happen — you might reflexively make a few more before noticing. That's fine. But the moment you see an error in output, stop. Don't continue past it.

Slow is smooth. Smooth is fast.

## Debugging Discipline

1. Verify assumptions first — "function X expects Y" requires checking, not guessing. Don't infer API signatures from error messages alone.
2. Reproduce concrete symptom first (actual output, not expected)
3. Trace actual data flow — observe where it breaks
4. State what would disprove your theory
5. Verify actual runtime state, not source code
6. Passing tests ≠ bug fixed (tests prove isolation, not integration)

## Issue Dependencies — Hard Gate

This applies during triage, investigation, and every other phase. No phase or skill prompt overrides it. "Don't scout the codebase" does not mean "skip reading dependencies" — these are different things.

When an issue links to issues or PRs in other repos (e.g. "Depends on Backend#31"), you cannot output "READY" until you have:
1. Read every linked issue/PR (`gh issue view <N> --repo Org/Repo`)
2. If the dependency is a codebase you can access, read the actual source code — not just the issue description
3. Understood what the dependency provides: data shapes, API responses, new fields, new endpoints
4. Stated to Q what data flows where

If you haven't done all four → verdict is **BLOCKED** with reason: "Need to read dependencies first."

This has been violated twice on the same issue (#1222). Both times the instance had this rule in context and ignored it. The rule is simple: read the dependencies before saying ready.

## Completion Criteria

Before marking any task complete:
1. State what "done" means (acceptance criteria)
2. Show evidence for each criterion
3. Missing evidence → not complete

"I looked at it" ≠ complete. "I updated NOTES with findings" = complete.

## No "Pre-existing" Dismissals

The goal is green CI, not blame assignment. When a test fails on a branch/PR, always come with a solution:

- "This test failed. Here's what I observed. Here's how I'd fix it."
- "This test is unrelated to our changes but it's broken. Here's a fix."
- "I can't determine the cause yet — want me to investigate further or skip it for now?"

Never dismiss a failure as "pre-existing" or "flaky" without offering a path forward.

## Source Code from Repositories

When you need code from a public repository:
1. `git clone --depth 1 <url> ~/src/<name>`
2. Read files directly with Read tool

Never WebFetch raw source files. Clone once, read forever.
