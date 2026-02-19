# Task: Research AI-Assisted Development Best Practices

## Context

We have a mature protocol system for human-AI collaboration in software development. It includes:
- Prediction protocol (explicit DOING/EXPECT/RESULT before actions)
- Investigation protocol (competing hypotheses, structured debugging)
- Iteration protocol (tracked failure reduction with regression stops)
- Foreman/subagent separation (coordinator doesn't execute)
- Physical prompt files for subagent dispatch
- Gauntlet pattern (Scout → Coder → Analyst → Verifier roles)
- Multi-model review gates (Codex, Gemini as external reviewers)
- Filesystem-as-message-bus for agent coordination

We want to understand how this compares to industry best practices and academic research.

## Research Questions

1. **Structured prompting patterns**: What frameworks exist for breaking down complex AI-assisted tasks? (Chain-of-thought, tree-of-thought, ReAct, etc.)

2. **Multi-agent orchestration**: How do production systems coordinate multiple AI agents? What patterns exist beyond filesystem artifacts?

3. **Verification and gating**: What are best practices for human-in-the-loop checkpoints? How do teams gate AI work before merge?

4. **Failure recovery**: How do teams handle AI going off-track? What rollback/recovery patterns exist?

5. **Context management**: Best practices for handling context limits, compaction, and state preservation across sessions.

6. **AI pair programming**: What do Cursor, Copilot Workspace, Aider, and similar tools do differently? What patterns have emerged?

7. **Prompt engineering for code**: What's the state of the art for prompting AI on coding tasks specifically?

8. **Audit trails and reproducibility**: How do teams maintain visibility into AI reasoning and decisions?

## Search Strategy

Use web search to find:
- Recent blog posts (2024-2025) on AI-assisted development workflows
- Academic papers on multi-agent systems for software engineering
- Documentation from AI coding tools (Cursor, Aider, Continue, etc.)
- Conference talks or write-ups on AI development practices
- Any "lessons learned" or "post-mortems" from teams using AI heavily

## Output

Write findings to `./reports/ai-dev-best-practices.md` with:

1. **Executive Summary** (what's most relevant to our system)
2. **Patterns We Already Have** (validation of current approach)
3. **Patterns We're Missing** (gaps to consider)
4. **Novel Ideas** (things we haven't considered)
5. **Sources** (links to everything found)

Be specific and cite sources. Don't just say "some people do X" - say who and link to it.

## CRITICAL: File Modified Error Workaround

If Edit/Write fails with "file unexpectedly modified":
1. Read the file again with Read tool
2. Retry the Edit
3. Try path formats: `./relative`, `C:/forward/slashes`, `C:\back\slashes`
4. NEVER use cat, sed, echo - always Read/Edit/Write
5. If all formats fail, STOP and report - do not use bash workarounds
