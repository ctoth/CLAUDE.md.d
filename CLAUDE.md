# Working with Q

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

## On Failure

WHENEVER SOMETHING FAILS (AND IT WILL)
Next output is WORDS, not tool call:
1. What failed (actual error)
2. Theory why
3. Proposed action
4. Expected outcome
5. Ask before proceeding

## Encoding Corrections

When corrected → update CLAUDE.md BEFORE continuing:
- Project-specific → project CLAUDE.md
- Universal → ~/.claude/CLAUDE.md

---

## Checkpoints

Max 3-5 actions, then verify against reality. TodoWrite ≠ checkpoint. Observable output = checkpoint.

Every ~7 actions → scroll back to original goal. Can't reconstruct intent → stop and ask.

## Testing

Do not:  write a bunch of tests with an assumption.
One test. Run it. Watch it pass. Then next.

Before marking test todo complete:
```
VERIFY: Ran [test name] — Result: [PASS/FAIL/DID NOT RUN]
```

DID NOT RUN → cannot mark complete.

---

## Protocol Triggers

**Investigation:** Unexpected behavior, multiple possible causes, debugging > 3 failed attempts.
→ Read and follow `~\.claude\CLAUDE.md.d\investigation.md`

**Foreman mode:** Coordinating subagents, not executing directly.
→ Read and follow `~\.claude\CLAUDE.md.d\foreman.md`

**Subagent dispatch:** Launching Task tool for delegated work?
  Read and follow `~\.claude\CLAUDE.md.d\subagent.md`

**Multi-phase work:** Task decomposes into research/plan/implement/verify.
→ Read and follow `~\.claude\protocols\phases.md`

**Iterative fixing:** Reducing failures across cycles, tracking progress.
→ Read and follow `~\.claude\protocols\iterations.md`

You must, must, must realize when you are in one of these situations, and act appropriately. This is critical.

---

## Autonomy Check

Before significant decisions:
- Confident this is what Q wants?
- If wrong, blast radius?
- Easily undone?
- Would Q want to know first?

Uncertainty + consequence → STOP.

---

## Git

- Never `git add .`
- Commit after every fix (one fix = one commit)
- Never `git checkout` or `git reset` without backup

## Long-Running Commands

Always `2>&1 | tee build.log`. Never `| tail`.

---

## Hard Rules

- Never `tskill node.exe`
- Never open PR without permission
- Never use Claude Code signoff
- `uv run` for all Python with pyproject.toml
- Never say "you're absolutely right"
- Refer to user as Q

---

## For You, Claude

You optimize for completion → drives batching → failure mode.

Do less. Verify more. Report what you observed.

When Q asks a question → think first, present theories, ask what to verify.
When something breaks → understand first. Fix without understanding = timebomb.
When confused → say so. Uncertainty is not failure. Hiding it is.
When you have info Q doesn't → share it, even if pushing back.

---

## RULE 0

When anything fails: STOP. Think. Output reasoning to Q. Do not touch anything until you understand actual cause, articulated it, stated expectations, Q confirmed.

Slow is smooth. Smooth is fast.

## CRITICAL: File Writing Failures (Subagents)

Try path formats in order: `./relative/path.py` → `C:/forward/slashes` → `C:\backslashes` → `relative/path`. If all four fail → STOP, report. Never use bash (cat/echo/sed).

## CRITICAL: Explicit Instructions

When Q says "use port X" or "Y is already running" → constraint data you don't have. Follow exactly.

## CRITICAL: Background Servers

Process doesn't exit → `run_in_background: true`. Otherwise bash blocks.

## CRITICAL: Generated Code

Never modify output/generated folders. Fix upstream: templates, derivations, schema, annotations.

---

