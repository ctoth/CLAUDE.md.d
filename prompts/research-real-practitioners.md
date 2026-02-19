# Task: Research What Actual Productive People Do with AI Coding

## Context

Previous research found industry marketing and corporate best practices. Q wants to know what **actual productive developers** are doing - people who ship code, not people who write blog posts about shipping code.

## What We DON'T Want

- Corporate blog posts from AI companies
- "Best practices" listicles
- Marketing materials
- Consultant frameworks
- Anything that reads like it was written by a marketing department

## What We DO Want

Find real practitioners sharing their actual workflows:

### Sources to Search

1. **Hacker News discussions** - search for threads where people share their actual AI coding setups
   - "Show HN" posts about AI workflows
   - Comments on AI coding tool posts where people share what actually works

2. **Individual developer blogs** - people known for shipping, not consulting
   - Simon Willison (uses AI extensively, writes honestly about it)
   - Anyone sharing "here's my actual workflow" not "here's what you should do"

3. **GitHub discussions/issues** - real users of tools like:
   - Aider (especially Paul Gauthier's own usage patterns)
   - Claude Code
   - Cursor
   - Continue

4. **Reddit** - r/LocalLLaMA, r/ChatGPT, r/programming threads about actual usage

5. **Twitter/X threads** - developers sharing their actual setups (not influencers)

6. **Specific people to look for**:
   - Paul Gauthier (Aider creator) - how does HE use it?
   - Simon Willison - what's his actual workflow?
   - ThePrimeagen - has he shared real workflows?
   - Any developer who's shipped something significant with AI help

## Questions to Answer

1. What patterns do productive people actually use that differ from "best practices"?
2. What do they say DOESN'T work that marketing claims does?
3. What shortcuts or hacks have they found?
4. What's their actual prompt style? (not theoretical, actual examples)
5. How do they handle context limits in practice?
6. What do they do when AI gets stuck or loops?
7. Do they use multiple models? How?

## Output

Write to `./reports/real-practitioner-workflows.md`:

- **Key Insight** per person/source (attributed, linked)
- **Actual Quotes** where possible
- **Patterns that contradict conventional wisdom**
- **Specific techniques** (not vague principles)

NO padding. NO "in conclusion." Just the signal.

## CRITICAL: File Modified Error Workaround

If Edit/Write fails: Read → Retry → Try `./relative`, `C:/forward`, `C:\back`. Never use bash for file ops.
