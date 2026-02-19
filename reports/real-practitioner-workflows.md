# Real Practitioner AI Coding Workflows

Research compiled from actual developers sharing what works vs. what doesn't. No marketing, no corporate best practices - just signal from people who ship code.

---

## Simon Willison

**Source**: [simonwillison.net](https://simonwillison.net/tags/ai-assisted-programming/)

### Core Mental Model

> "Think about AI coding assistants as if it is a junior developer that has read every textbook in the world but has 0 practical experience with your specific codebase, and is prone to forgetting anything but the most recent hour of things you've told it."

> "A language model changes you from a programmer who writes lines of code, to a programmer that manages the context the model has access to, prunes irrelevant things, adds useful material to context, and writes detailed specifications."

### What Actually Works

**Parallel Agents** ([Oct 2025](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/)):
- Run multiple terminal windows with different agents
- Tasks that work well in parallel: research, proof of concepts, documenting existing code, fixing deprecation warnings
- Key insight: "Code that started from your own specification is a lot less effort to review"

**Context Management**:
- Favors tools (ChatGPT, Claude) that make context transparent
- Avoids "LLM tools that obscure that context from me"
- Seeds conversations by "dumping in existing code to seed that context, then work with the LLM to modify it"

**Prompting Modes**:
1. **Exploration mode**: Ask open questions like "what are options for HTTP libraries in Rust? Include usage examples"
2. **Production mode**: "Treat it like a digital intern, hired to type code for me based on my detailed instructions"
   - Provide exact function signatures
   - Specify exact behavior requirements

**Verification is Non-Negotiable** ([Dec 2025](https://simonwillison.net/2025/Dec/18/code-proven-to-work/)):
> "Your job is to deliver code you have proven to work."

Willison's verification process:
1. Get system into initial state demonstrating the change
2. Exercise the change
3. Prove it has desired effect
4. Reduce verification to "a sequence of terminal commands which I can paste into a comment in the code review"
5. For complex changes: record screen capture videos as proof

### Contrarian Takes

> "If someone tells you that coding with LLMs is easy they are (probably unintentionally) misleading you."

> "It's not about getting work done faster, it's about being able to ship projects that I wouldn't have been able to justify spending time on at all."

---

## Paul Gauthier (Aider Creator)

**Source**: [GitHub/Aider-AI](https://github.com/paul-gauthier/aider), [Simon Willison quote](https://simonwillison.net/2025/Jan/26/paul-gauthier/)

### The Context Window Truth

> "Very large context windows aren't useful in practice. Every model seems to get confused when you feed them more than ~25-30k tokens. The models stop obeying their system prompts, can't correctly find/transcribe pieces of code in the context, etc."

> "It's perhaps the #1 problem users have, so I created a dedicated help page. Very large context may be useful for certain tasks with lots of 'low value' context. But for coding, it seems to lure users into a problematic regime."

### Architect Mode Pattern

Using o3-high as architect + gpt-4.1 as editor:
- Achieved 83% on polyglot benchmark
- Substantially reduced costs vs. o3-high alone
- Command: `aider --model o3 --architect`

### Git-Native Workflow

Every meaningful code change gets its own commit with a clear message. This solves the problem of AI changes ending up as "one big, messy commit."

---

## Boris Cherny (Anthropic Staff Engineer, Claude Code Builder)

**Source**: [Substack interview](https://karozieminski.substack.com/p/boris-cherny-claude-code-workflow)

### Infrastructure, Not Magic

> "Most people ask 'How do I get better outputs from AI?' while he asks 'How do I build a system where AI reliably produces what I need?'"

### Concrete Practices

**Session Management**:
- Maintains 10-15 concurrent Claude Code sessions
- 5 in terminal (tabbed, numbered, with OS notifications)
- 5-10 in browser
- Mobile sessions started in morning, checked later
- Hands off sessions between environments

**Model Selection**:
- Uses "Opus 4.5 with thinking for _everything_, even though it's bigger & slower"
- Rationale: "quality he gets that way makes the whole process faster"

**CLAUDE.md as Institutional Memory**:
- Shared file checked into git
- Rule: "when Claude does something wrong, add it so it doesn't repeat"
- Team updates it multiple times weekly
- Encodes constraints like "never touch prod" and "always run tests"

**Verification Loops ("probably the most important thing")**:
- Give Claude a way to "open a browser, test the UI, and iterate until it works"
- Improves output quality 2-3x

**Planning Before Execution**:
- Starts in Plan Mode
- Iterates until plan is good
- Then switches to auto-accept edits mode

**Permission Management**:
- Uses `/permissions` to pre-allow common safe commands
- Shared across team
- Makes safety the default

---

## Addy Osmani (Google Chrome)

**Source**: [addyosmani.com](https://addyosmani.com/blog/ai-coding-workflow/)

### Core Philosophy

> "Treat the LLM as a powerful pair programmer that requires clear direction, context and oversight rather than autonomous judgment."

### The 70% Problem

> "LLMs can produce very roughly like 70% of a working application very quickly, but they tend to struggle with that last 30%."

### Workflow Pattern: "Waterfall in 15 Minutes"

1. Brainstorm detailed specification with AI
2. Outline step-by-step plan
3. Compile into `spec.md` with requirements, architecture, data models, testing strategy
4. THEN write code

### Model Musical Chairs

Switches between Claude, Gemini, others when one gets stuck. Don't marry a model.

### What Seasoned Devs Know

> "Seasoned developers see biggest gains because they already understand system design, complexity management, and architectural decisions."

---

## METR Study: The Counterintuitive Finding

**Source**: [METR RCT](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

### Key Result

**Experienced open-source developers took 19% longer with AI tools.**

But here's the twist: developers believed AI helped them by 20%. Perception vs. reality gap.

### Why the Slowdown

1. Context window limitations with large codebases
2. High implicit quality standards (documentation, testing, formatting)
3. Integration challenges managing AI suggestions in workflows
4. Learning curve even for experienced LLM users

### Critical Caveat

This doesn't mean AI is useless. Results may not apply to:
- Junior developers
- Unfamiliar codebases
- Different usage patterns

---

## HN/Developer Community Patterns

**Sources**: [HN threads](https://news.ycombinator.com/item?id=46542036), [Stack Overflow 2025 Survey](https://survey.stackoverflow.co/2025/ai)

### What Actually Works (Developer Consensus)

**Context-heavy prompting**: One developer maintains a 15k-token markdown file documenting project's world model:
> "The codebase slowly converges to what I want... the more inferences I run, rather than becoming spaghetti."

**Small, well-defined tasks**: AI excels at:
- Bug fixes with clear scope
- Refactoring with clear intent
- Pattern-based tasks in familiar languages

**Test-driven verification**: Use test suites as feedback loops for prompt tuning.

### What Doesn't Work

**Knowledge cutoff blindness**: GPT-5 confidently stated iOS 26 "doesn't exist" months after it shipped.

**Over-reliance atrophy**:
> "Skipping 'the hard way' reduces deep knowledge acquisition, since human learning relies on struggling through unfamiliar topics."

**Blindly accepting output**:
> "Whenever I start reviewing code produced by Claude I find hundreds of ways to improve it."

### The Honest Assessment

> "AI tools work best as a typing assistant under expert direction, not as autonomous code generators."

---

## Context Window: Practical Limits

**Sources**: [Paul Gauthier](https://simonwillison.net/2025/Jan/26/paul-gauthier/), [LogRocket](https://blog.logrocket.com/fixing-ai-context-problem/), [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### The 32K Threshold

Despite million-token windows, research shows model performance drops around 32,000 tokens due to "context rot" - degradation as input grows.

### Practical Workarounds

1. **Start fresh for each task** - prevents context contamination
2. **Split large files** - create code maps with class/method signatures without full code
3. **Use compaction** - summarize conversations nearing limit, reinitiate with summary
4. **Isolate context** - use multiple agents, each handling subtasks in own window
5. **Tool loadout management** - use RAG for tool descriptions to reduce confusion

### Anthropic's Own Data

Combining memory tools with context editing improved agent performance by 39%. Context editing alone: 29% improvement.

In 100-turn web search evaluation: context editing reduced token consumption by 84%.

---

## Hard Numbers That Matter

| Metric | Finding | Source |
|--------|---------|--------|
| AI code issues | 10.83 per PR (vs 6.45 human) | CodeRabbit |
| Biggest frustration | 66% cite "almost right but not quite" | Stack Overflow 2025 |
| Debugging time | 45% say it takes longer than expected | Stack Overflow 2025 |
| Trust in AI accuracy | Dropped from 43% (2024) to 33% (2025) | Stack Overflow 2025 |
| Logic issues in AI PRs | 75% more common than human PRs | CodeRabbit |
| Excessive I/O ops | 8x more common in AI PRs | CodeRabbit |
| Experienced dev slowdown | 19% longer with AI tools | METR RCT |

---

## Patterns That Contradict Marketing

### Marketing Says: "Just describe what you want and AI builds it"
**Reality**: Spec-driven development works. Vague prompts produce garbage. Write detailed specs BEFORE code generation.

### Marketing Says: "Bigger context windows = better"
**Reality**: Paul Gauthier - models get confused past ~25-30k tokens. Quality degrades well before theoretical limits.

### Marketing Says: "AI makes everyone faster"
**Reality**: METR found experienced developers 19% slower. Gains are context-dependent.

### Marketing Says: "AI replaces junior developers"
**Reality**: Simon Willison - AI IS the junior developer. You still need seniors to direct, verify, review.

### Marketing Says: "Autonomous agents are production-ready"
**Reality**: Boris Cherny runs verification loops because without them, quality drops 2-3x.

---

## Specific Techniques (Not Vague Principles)

### When AI Gets Stuck/Loops

1. **Model musical chairs** (Osmani) - switch to different model
2. **Start fresh context** - new chat for contamination-free state
3. **Reduce scope** - break into smaller chunks
4. **Add verification** (Cherny) - give it browser access to test and iterate

### Context Limit Management

1. **CLAUDE.md file** - institutional memory survives context resets
2. **Spec.md pattern** (Harper Reed) - detailed specification persists across sessions
3. **Todo.md hack** - let code models update task list for state across interactions
4. **Multiple smaller contexts** - parallel agents with isolated scopes

### Prompt Patterns That Work

**Simon Willison's authoritarian mode**:
```
Write a Python function with this signature:
async def download_db(url, max_size_bytes=5 * 1025 * 1025): -> pathlib.Path

Behavior:
- Download file from URL
- Raise if exceeds max_size_bytes
- Return path to downloaded file
```

**Harper Reed's brainstorming prompt**:
```
Ask me one question at a time so we can develop a thorough, step-by-step spec for this idea.
```

### Multi-Model Workflows

- **Aider architect mode**: o3-high plans, gpt-4.1 executes
- **ChatGPT + Claude Code combo**: ChatGPT as "idea sculptor," Claude Code as "execution engine"

---

## The Bottom Line

From people who ship:

1. **AI is a tool, not a replacement** - direction, verification, review still required
2. **Context is everything** - manage it actively, not passively
3. **Small chunks beat big asks** - one function, one bug, one feature
4. **Verification is non-negotiable** - "your job is to deliver code you have proven to work"
5. **Institutional memory matters** - CLAUDE.md, spec.md, todo.md persist across context resets
6. **Quality over speed** - Opus 4.5 with thinking beats faster models (Cherny)
7. **Perception lies** - developers think AI helps 20% when it actually slows them 19%

The practitioners who succeed treat AI as infrastructure requiring systems thinking, not magic requiring prompting tricks.
