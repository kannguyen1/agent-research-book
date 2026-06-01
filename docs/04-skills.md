# 04 -- Skills (SKILL.md)

**Definition.** Skills are model-invocable capability packages: a folder containing a `SKILL.md` (name, description, instructions) plus optional scripts, templates, and reference files. The agent autonomously decides when to load a skill based on its metadata; the skill's full body is only loaded into context when needed -- "progressive disclosure" rather than front-loading every capability into the system prompt.

## Problem it solves

Without skills, capability instructions compete for two scarce resources: the context window and the model's attention budget.

**The context-window cost.** If your agent knows how to do 30 things, the system prompt is 30k tokens before the user types a word. Every one of those tokens displaces space for actual work. Claude Code sessions compact at 92% context window usage; a bloated system prompt means compaction happens sooner, and the user's instructions from early in the session are among the first casualties.

**The attention cost.** Worse than the token cost: "how to do X" and "when to do X" are conflated in a monolithic system prompt. The model wastes attention on procedural details for tasks it is not doing. Skills decouple discovery (what is available) from execution (how to do it): only the one-line description is always in context; the full body loads on demand, and only for the current task.

**The packaging problem.** A capability may need instructions, example files, companion scripts, a specific tool allowlist, and reference documentation. Embedding all of that in the system prompt is messy and unversionable. A skill folder is a clean, version-control-friendly artifact that can be shared across projects and team members.

## Architecture: the three-tier progressive disclosure model

```
┌─────────────────────────────────────────────────────────┐
│  TIER 1: Metadata (ALWAYS in context)                   │
│  ┌───────────────────────────────────────────────────┐  │
│  │ name: "deep-research"                             │  │
│  │ description: "Multi-source research with sources" │  │
│  │                                                    │  │
│  │ ~30-100 tokens per skill                           │  │
│  │ Model sees: "I have these N capabilities available"│  │
│  └───────────────────────────────────────────────────┘  │
│                         │                                │
│         Model decides: "This task matches                │
│         the deep-research skill description"             │
│                         ▼                                │
│  TIER 2: Core Instructions (loaded on invocation)       │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Full SKILL.md body: workflow, rules, examples     │  │
│  │                                                    │  │
│  │ ~500-5,000 tokens                                  │  │
│  │ Model sees: step-by-step procedure, constraints   │  │
│  └───────────────────────────────────────────────────┘  │
│                         │                                │
│         Skill references: "See references/deep-dive.md"  │
│                         ▼                                │
│  TIER 3: Reference Resources (loaded on demand)         │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐  │
│  │ references/   │ │ scripts/      │ │ examples/     │  │
│  │ deep-dive.md  │ │ validate.sh   │ │ usage.md      │  │
│  │                │ │                │ │                │  │
│  │ Loaded when    │ │ Executed      │ │ Loaded when    │  │
│  │ model Reads    │ │ directly via  │ │ model needs    │  │
│  │ them           │ │ Bash (never   │ │ a concrete     │  │
│  │                │ │ enters ctx)   │ │ example        │  │
│  └───────────────┘ └───────────────┘ └───────────────┘  │
└─────────────────────────────────────────────────────────┘
```

**Figure 1.** Three-tier progressive disclosure. Tier 1 is always loaded (discovery). Tier 2 loads on invocation (execution). Tier 3 loads on explicit reference (depth). Scripts in Tier 3 are executed directly -- they never consume context tokens.

## Mechanism: the skill lifecycle

### 1. Discovery (session start)

At session start, the harness scans all configured skill directories:

- `.claude/skills/*/` -- project-level skills (version-controlled, shared with the team)
- `~/.claude/skills/*/` -- user-level skills (personal, available across projects)
- Plugin-provided skills (from installed plugins)

For each directory containing a `SKILL.md`, the harness parses the YAML frontmatter to extract `name` and `description`. These metadata pairs are injected into the system prompt as a "skills menu." The body of each `SKILL.md` is **not loaded** at this stage.

With 20 installed skills, the metadata overhead is approximately 2,000 tokens -- versus potentially 40,000+ tokens if all bodies were loaded eagerly. This is the core value proposition of progressive disclosure: a 95% token savings at session start.

### 2. Invocation decision

The model decides whether to invoke a skill through one of these mechanisms:

**a) Autonomous (model-invoked).** The model's normal reasoning identifies that a user request matches a skill's description and calls `Skill(name="deep-research")`. This is the default and most common path. The quality of this routing depends critically on description quality (see Failure Modes below).

**b) Keyword-triggered (deterministic).** Some harnesses support explicit `routing_keywords` in skill frontmatter. When the user's message contains a matching keyword, the skill is loaded automatically without requiring the model to route. Lyra implements this as a pre-injection step before the model sees the prompt.

**c) Slash command (user-invoked).** The user types `/deep-research` which bypasses the model's routing decision entirely. Deterministic, reliable -- but requires the user to know the skill name.

**d) Embedding-similarity matching.** In more advanced systems (e.g., the `adoptai/agent-orchestrator` project), user requests and skill descriptions are both embedded into vector space, and skills whose description embeddings exceed a similarity threshold are auto-loaded. This catches semantically similar but differently-worded requests that keyword matching would miss.

### 3. Context injection

When a skill is invoked, the harness:

1. Loads the full `SKILL.md` body into the current turn's context.
2. Optionally loads any `includes` files declared in frontmatter.
3. Narrows the tool allowlist to `allowed-tools` if declared.
4. The model proceeds with the now-visible instructions.

The injected instructions stay in context for the remainder of the session but are paid for only at invocation time.

### 4. Execution

The model follows the skill's instructions, reading reference files from Tier 3 as needed, executing scripts via Bash (scripts run directly and do not consume context tokens), and producing the expected output format. When the task is complete, the harness may emit a skill-completion marker for observability.

## SKILL.md format specification

```markdown
---
name: deep-research                    # Required: lowercase, hyphens, max 64 chars
description: |                         # Required: what + when to use (the ONLY thing
  Research a topic across recent       # the model sees until invocation)
  papers, blogs, and docs. Produce
  a markdown brief with at least 2
  authoritative sources.
allowed-tools: [WebSearch, WebFetch,   # Optional: narrow toolset during skill execution
                Write, Read]
disable-model-invocation: false        # Optional: set true to require explicit /command
routing_keywords: [research, paper,    # Optional (Lyra extension): auto-trigger words
                   survey, investigate,
                   literature, "what is"]
model: opus                            # Optional: preferred model for this skill
---

# Deep Research

## Workflow
1. Clarify audience and depth with AskUserQuestion.
2. Run 4-8 WebSearch queries...
3. WebFetch the 3 most authoritative pages.
4. Write a brief (1000-1500 words)...

## Output Format
- One-line definition
- Problem
- Mechanism
...

## References
- [Detailed research methodology](references/methodology.md)
```

### The 200-line rule

Community best practice (validated by real-world refactoring data): SKILL.md should not exceed 200 lines. A skill refactored from 870 lines to 181 lines showed: 79% fewer lines loaded on invocation, 5x faster activation time, 4.8x better token efficiency (90% of loaded content was relevant vs. 10% before). When a skill grows past 200 lines, move detailed content to `references/` and keep the SKILL.md as a navigation map -- not the full documentation.

## Triggering mechanisms: auto vs. keyword vs. embedding

The reliability of skill invocation is the Achilles' heel of progressive disclosure. If the model does not recognize that a skill applies, the skill is invisible. Four mechanisms exist, with different trade-offs:

| Mechanism | How it works | Precision | Recall | Latency | Best for |
|---|---|---|---|---|---|
| **Auto-invoke** | Model reads description, decides to call `Skill()` | High (when it fires, it's usually right) | Low-medium (model often misses applicable skills) | Model inference time | Well-described skills with distinct triggers |
| **Keyword match** | Harness scans user message for `routing_keywords` | Medium (keywords can be ambiguous) | High (catches explicit mentions) | O(1) string match | Technology-specific skills (e.g., "Tailwind", "PostgreSQL") |
| **Embedding similarity** | Vector similarity between user query and skill descriptions | Configurable via threshold | High (catches semantic matches keywords miss) | ~2-45ms (FAISS 0.0023s, ChromaDB 0.045s) | Ambiguous requests with fuzzy skill matching |
| **Slash command** | User explicitly types `/skill-name` | Perfect (user intent) | N/A (requires user knowledge) | Instant | Frequently-used skills the user knows by name |

**Hybrid approach (recommended).** Production systems layer these: keyword match first (fast, deterministic), embedding similarity second (semantic fallback), auto-invoke third (model's judgment as tiebreaker), and slash commands always available for explicit control. This gives the best of all worlds: speed, coverage, and precision.

## Provider-agnostic skill loading

Skills are designed to be harness-portable. A skill folder -- `SKILL.md` plus companion files -- can be loaded by any harness that implements the skill protocol:

```
skills/deep-research/
├── SKILL.md              # Protocol entry point (all harnesses parse this)
├── references/
│   └── methodology.md    # Loaded by Read tool, harness-agnostic
├── examples/
│   └── output.md         # Example output, harness-agnostic
└── scripts/
    └── dedup.py          # Shell-executable, harness-agnostic
```

The key to portability: the SKILL.md format is plain Markdown with YAML frontmatter. It does not depend on Claude-specific APIs. The `allowed-tools` field uses canonical tool names that map to any harness's tool registry. A skill written for Claude Code loads in Lyra, and vice versa, because the protocol is the file format, not the runtime.

Lyra extends the portable format with `routing_keywords` and `model` fields -- these are gracefully ignored by harnesses that do not support them, maintaining compatibility.

## Skill composition patterns

Skills are not isolated procedures; they compose. Four composition patterns have emerged:

### 1. Sequential chaining

Skill A's output becomes Skill B's input:

```yaml
# In practice: the model invokes skills in sequence
# Skill: deep-research → produces research_brief.md
# Skill: content-engine → transforms brief into blog post
```

The model manages the handoff implicitly by reading the previous skill's output file. No special infrastructure is needed.

### 2. Skill-as-subagent

A skill can delegate its work to a subagent, gaining context isolation:

```markdown
---
name: large-refactor
description: Refactors modules >500 lines. Use subagent for each file.
allowed-tools: [Read, Write, Edit, Task]
---
# Instructions
1. Identify all files exceeding 500 lines.
2. For each file, spawn a subagent:
   - Subagent type: `refactor-cleaner`
   - Prompt: "Split {file} into modules under 300 lines each..."
3. Review subagent outputs for consistency.
```

This is the "skill orchestrating subagents" pattern -- a lightweight form of hierarchical delegation without a separate orchestrator agent.

### 3. Skill plugin bundles

A plugin packages multiple skills that share a domain:

```
plugins/deployment/
├── manifest.json
├── skills/
│   ├── docker-build/SKILL.md
│   ├── k8s-deploy/SKILL.md
│   ├── rollback/SKILL.md
│   └── health-check/SKILL.md
├── hooks/
│   └── hooks.json
└── mcp/
    └── kubectl-server/
```

The plugin is a distribution unit; the skills within it compose naturally because they share the same domain vocabulary and artifact conventions.

### 4. Skill inheritance (Lyra extension)

Lyra supports a lightweight inheritance model where a skill can declare a `base_skill`:

```yaml
---
name: deep-research-engineering
base_skill: deep-research
description: Like deep-research but adds codebase analysis
additional_tools: [Grep, LSP]
---
# Extends deep-research workflow
# Step 2.5: After web research, grep the codebase for related implementations
```

This avoids duplicating the base skill's instructions. The harness merges: base instructions first, extension instructions appended, tools unioned.

## Skills vs. tools vs. subagents vs. plugins

These four capability mechanisms are easily confused. The distinction matrix:

| | Tool | Skill | Subagent | Plugin |
|---|---|---|---|---|
| **What it is** | A single operation | A procedure composing tools | An agent with its own context | A distribution bundle |
| **Context** | Runs in parent's context | Runs in parent's context | Own isolated context | N/A (packages skills + hooks + MCP) |
| **Invocation** | Model calls function | Model loads instructions | Model spawns agent loop | Installed once, enables multiple capabilities |
| **Output** | Tool result (JSON) | Completed task (arbitrary) | Final text return | Multiple artifacts |
| **Example** | `Read`, `Bash`, `Grep` | `deep-research`, `run-migrations` | `code-reviewer`, `Explore` | `deployment-toolkit`, `security-suite` |
| **Best for** | Atomic operations | Repeatable procedures | Context-isolated tasks | Distributing capability sets |

Rule of thumb: if it is a single operation, make it a tool. If it is a procedure that composes tools and benefits from on-demand loading, make it a skill. If it needs its own context window, make it a subagent. If it is a collection of related skills, hooks, and MCP servers, make it a plugin.

## Failure modes and anti-patterns

**Description too vague.** `"General research skill"` gets invoked for every question. Descriptions must describe the *trigger* plainly: "Use when the user asks to research a technical topic across multiple sources and produce a cited report."

**Description too specific.** `"Research Q3 2024 AWS quarterly earnings for the investor deck"` never gets invoked again. Generalize to the capability, not the one-time use.

**Instruction overlap.** Two skills both claim to handle the same requests; the model picks arbitrarily. Fix: make descriptions mutually exclusive -- if two skills overlap, one should reference the other ("use `deep-research` for research; use this skill for the different task of X").

**Skill hell.** 50 skills in a repo, none curated, the model routes badly. Fix: keep the installed skill set small and audit descriptions for specificity. A skill that has not been invoked in 30 days is a candidate for archival.

**Skills that re-implement the base agent.** If a skill is just "run the agent loop but with this system prompt," it belongs as a system prompt tweak or a subagent, not a skill. Skills add *procedure*, not *personality*.

**Leaking companion files.** Loading all referenced scripts and templates into context eagerly defeats progressive disclosure. Skills should reference files by path and let the model `Read` them if needed. Scripts should be executed via `Bash`, not read into context.

**The 870-line SKILL.md.** The most common real-world anti-pattern: treating SKILL.md as comprehensive documentation rather than a navigation map. The refactoring data is clear: SKILL.md should be under 200 lines, with depth in `references/`.

## Lyra-specific implementation

Lyra's skill system builds on the Claude Code model with several extensions:

**SkillRegistry.** A centralized registry that indexes all installed skills by name, keywords, and embedding vectors. At session start, the registry:

1. Scans all configured skill directories.
2. Parses YAML frontmatter from each SKILL.md.
3. Generates embedding vectors for each description (using a lightweight local model).
4. Builds a FAISS index for O(1) similarity search.
5. Injects the metadata menu into the system prompt.

**Auto-invoke pipeline.** When the user sends a message, Lyra's pipeline runs:

```python
def resolve_skill(user_message: str, registry: SkillRegistry) -> Optional[Skill]:
    # Layer 1: Slash command (deterministic, fastest)
    if user_message.startswith("/"):
        name = user_message.split()[0][1:]
        return registry.get_by_name(name)

    # Layer 2: Keyword match (deterministic, fast)
    tokens = set(user_message.lower().split())
    for skill in registry.skills:
        if tokens & skill.keywords:
            return skill

    # Layer 3: Embedding similarity (semantic, fallback)
    query_vec = registry.embed(user_message)
    matches = registry.faiss_index.search(query_vec, k=3)
    if matches[0].score > THRESHOLD:
        return matches[0].skill

    # Layer 4: Defer to model (auto-invoke via description matching)
    return None  # Model will decide based on metadata menu
```

**Skill metrics.** Lyra tracks per-skill invocation statistics (count, success rate, average token consumption) to inform skill curation. A skill with a high invocation count and low success rate has a description-accuracy problem. A skill with zero invocations in 30 days is automatically flagged for review.

## When to use (and when not to)

**Use** skills when:

- You have a well-scoped procedure the model should autonomously trigger in the right context.
- The procedure has dedicated companion files (templates, scripts, schemas).
- The instructions are long enough to be worth gating behind description-based routing.
- You want to share a capability across projects or teammates.
- The capability benefits from a narrowed tool allowlist during execution.

**Don't use** skills when:

- The capability is a single tool call -- expose it as a tool.
- The capability is always needed -- put it in the system prompt.
- The "skill" is the entire job description of a subagent -- use a subagent.
- You don't have a crisp trigger description -- the model won't route to it reliably.
- The instructions are under 200 words -- the progressive disclosure overhead is not worth it.

## Origins and lineage

- **UNIX man pages (1971).** The original progressive disclosure pattern: `man ls` loads documentation on demand. Skills extend this idea to AI agents: metadata is always visible, full content loads on invocation.
- **Cognitive load theory (Sweller, 1988).** The idea that working memory is limited and instruction should minimize extraneous load. Progressive disclosure is a direct application: don't burden the model's attention with irrelevant procedural detail.
- **Claude Artifacts (2024).** Anthropic's first implementation of on-demand content loading: an artifact is generated and displayed, but its full content is not part of the conversation context. Skills generalize this: any capability can be an "artifact."
- **Anthropic Agent Skills (October 2025).** The formal specification of SKILL.md and the three-tier progressive disclosure model. Established the standard that all subsequent implementations follow.
- **DeepAgents SkillsMiddleware (2025).** LangChain's implementation of the skill pattern as middleware, demonstrating that progressive disclosure is a general pattern beyond Claude Code.
- **Lyra SkillRegistry (2025).** Added embedding-based matching, keyword triggers, and skill metrics to the base model, addressing the reliability gap in pure auto-invoke routing.

## References

- Claude Code docs, Extend Claude with skills -- <https://docs.claude.com/en/docs/claude-code/skills>
- Anthropic, "Agent Skills" announcement (October 2025) -- <https://www.anthropic.com/engineering/agent-skills>
- alexop.dev, "Claude Code Customization Guide" -- <https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/>
- Claude Code Skills CLI (community tool) -- <https://github.com/spences10/claude-skills-cli>
- adoptai/agent-orchestrator (embedding-based skill matching) -- <https://github.com/adoptai/agent-orchestrator>
- DeepAgents + Skills implementation (LangChain) -- <https://blog.langchain.com/deepagents/>
- Claude Code plugins, hook-development skill -- <https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/skills/hook-development/SKILL.md>
- youngleaders.tech, "Claude Skills vs Commands vs Subagents vs Plugins" -- <https://www.youngleaders.tech/p/claude-skills-commands-subagents-plugins>
