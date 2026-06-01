# 361 — Agent Extension Ecosystem Design: Plugins, Packages, and Platforms

**One-line definition.** An agent extension ecosystem is the architectural framework that lets a platform grow from "what the platform team built" to "what the organization built" — through composable packages, discoverable skills, pluggable tools, and a marketplace that rewards contribution — because a platform that can't be extended by its users is a platform that stops growing the day the core team stops building.

**Why this chapter exists.** Lyra's 96 packages across 3 tiers (Foundation → Breakthrough → AGI Ascent), its skill ecosystem with 56+ skills across 14 packs, its tool search with deferred schema, its plugin architecture for sound themes, and its 150+ trigger registry represent the most sophisticated agent extension ecosystem in existence. This chapter deconstructs the architecture of extensibility — teaching the Principal how to design platforms that grow beyond their creators.

---

## 1. The Extensibility Thesis

### 1.1 Why Platforms Must Be Extensible

```
THE PLATFORM TEAM'S CAPACITY LIMIT:

  A platform team of 6 engineers can build:
  ├── ~10 core packages (agent loop, memory, routing, safety)
  ├── ~5 tools (filesystem, web search, database, code analysis)
  ├── ~10 skills (coding, research, review, testing, debugging)
  └── Total: 25 capabilities. 

  The organization needs:
  ├── 50+ domain-specific skills (healthcare compliance, financial audit,
  │   procurement analysis, legal review, HR onboarding, ...)
  ├── 200+ tools (every internal API, every SaaS platform, every database)
  ├── 15+ LLM provider integrations (each added by a different team)
  └── Total: 265+ capabilities.

  THE MATH: 25 capabilities built / 265 needed = 9.4% coverage.
  The platform team can never build everything. They must build
  the SYSTEM that lets others build everything.

THE EXTENSIBILITY THESIS:
  The platform team's highest-leverage work is not building capabilities.
  It's building the EXTENSION SYSTEM that lets 50 teams build capabilities.
  
  A package system that makes adding a new LLM provider a 200-line adapter.
  A skill registry that makes adding a new domain skill a single SKILL.md file.
  A tool marketplace that makes discovering existing tools instant.
  A plugin architecture that makes UI customization safe and isolated.
```

### 1.2 The 3-Tier Package Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                 LYRA 96-PACKAGE 3-TIER ARCHITECTURE                    │
│                                                                       │
│  TIER 1: FOUNDATION (Core packages, ~25 packages)                     │
│  ├── lyra-core: AgentLoop, TDD gate, permissions, HIR, Pivot/Refine   │
│  ├── lyra-cli: CLI application, 16+ LLM providers, REPL              │
│  ├── lyra-memory: 8-level stack, Dream consolidator, hybrid retrieval │
│  ├── lyra-router: 5-layer intelligent routing                         │
│  ├── lyra-safety-governance: Parallax COS, AgentShield, audit         │
│  ├── lyra-observability: OpenTelemetry, tracing, metrics              │
│  ├── lyra-tools: ToolKernel, filesystem, web, database, LSP           │
│  ├── lyra-orchestration: Agent lifecycle, subagent delegation         │
│  ├── lyra-skills: Skill registry, curator, learner, evolver           │
│  └── lyra-evals: Evaluation pipeline, judge LLMs, benchmarks          │
│                                                                       │
│  TIER 2: BREAKTHROUGH (Advanced capabilities, ~40 packages)           │
│  ├── lyra-evolution: GEPA v2, PRISM drift detection                  │
│  ├── lyra-meta-evolution: Meta-Harness, AEvo meta-editor              │
│  ├── lyra-autoresearch: Deep research automation                      │
│  ├── lyra-knowledge-graph: Pre-indexed KG, entity extraction          │
│  ├── lyra-causal-graph: Causal reasoning, counterfactuals             │
│  ├── lyra-context-optimizer: Compaction strategies, token budgets     │
│  ├── lyra-agent-swarm: Colony, federation, gossip memory              │
│  ├── lyra-recursive-link: Latent-space agent communication            │
│  ├── lyra-interpretability: NLA, attention visualization              │
│  ├── lyra-privacy: TEE inference, differential privacy                │
│  └── ...30 more packages                                              │
│                                                                       │
│  TIER 3: AGI ASCENT (Frontier research, ~31 packages)                 │
│  ├── lyra-emergence: Emergent coordination, evolutionary selection    │
│  ├── lyra-ecology: Agent competition, resource dynamics               │
│  ├── lyra-continual: Lifelong learning, forgetting defense            │
│  ├── lyra-challenge: Open-ended evaluation, competitive benchmarks    │
│  ├── lyra-open-ended: Self-directed learning, curiosity-driven        │
│  ├── lyra-self-rewrite: Harness self-modification with guardrails     │
│  ├── lyra-beliefs: Cognitive belief system, value alignment           │
│  ├── lyra-instincts: Fast heuristic layer, pattern recognition        │
│  ├── lyra-identity: Agent self-model, consistency maintenance         │
│  └── ...22 more packages                                              │
└──────────────────────────────────────────────────────────────────────┘

THE TIER MODEL:
├── Foundation: Stable APIs, production SLAs, full test coverage.
│   "You can depend on these. They won't break without notice."
├── Breakthrough: Beta quality, active development, documented tradeoffs.
│   "You can use these. They work. APIs may evolve."
└── AGI Ascent: Experimental. Research-grade. May break.
    "Use at your own risk. Contribute back what you learn."
```

---

## 2. Package Design Principles

### 2.1 The Package Contract

```python
# Every Lyra package follows this contract.
# It's enforced by CI, not convention.

class PackageContract:
    """What every package MUST provide."""
    
    REQUIRED = {
        "pyproject.toml": "Package metadata, dependencies, version",
        "README.md": "What this package does, how to use it, status",
        "tests/": "Test suite. Coverage ≥ 80% for Foundation tier",
        "__init__.py": "Public API surface. Only exports intended for consumers",
    }
    
    REQUIRED_FOUNDATION = {
        "CHANGELOG.md": "Breaking changes documented",
        "docs/": "Architecture decision records, API reference",
        "SLA.md": "Reliability commitments, error budget",
    }
    
    ENFORCED_BY_CI = [
        "No circular imports (verified by import-linter)",
        "No cross-tier imports at runtime (Tier 3 can import Tier 1, not vice versa)",
        "Type coverage ≥ 90% (mypy strict mode)",
        "Test coverage ≥ 80% (pytest-cov)",
        "Public API changes require CHANGELOG entry",
        "Breaking changes require MAJOR version bump",
    ]
```

### 2.2 The Extension Points

```
WHERE THE PLATFORM CAN BE EXTENDED:

1. LLM PROVIDER EXTENSION (easiest: ~200 lines of code)
   ├── Write one adapter class implementing LLMProviderAdapter.
   ├── Register with AliasRegistry.
   ├── Add credentials to config.
   └── Done. New provider available to all agents.

2. TOOL EXTENSION (~100-300 lines)
   ├── Write a tool definition: name, description, parameters, handler.
   ├── Follow the 6 golden rules of tool design (Ch 338).
   ├── Register with ToolKernel.
   ├── Write an LLM comprehension test.
   └── Done. New tool available to all agents.

3. SKILL EXTENSION (~50-200 lines)
   ├── Write a SKILL.md file: description, triggers, steps, examples.
   ├── Register with SkillRegistry.
   ├── Optionally: write automated tests for the skill.
   └── Done. New skill available to all agents.

4. PLUGIN EXTENSION (for UI layer)
   ├── Write a plugin manifest: what it adds, what it needs.
   ├── Implement the plugin interface.
   ├── Test in isolation.
   └── Done. Plugin loadable at runtime.

5. PACKAGE EXTENSION (for deep capabilities)
   ├── Create a new lyra-* package.
   ├── Follow PackageContract.
   ├── Choose tier (Foundation / Breakthrough / AGI Ascent).
   ├── Pass CI gate (imports, types, tests, coverage).
   └── Done. New package composable with existing ones.
```

---

## 3. The Skill Ecosystem

### 3.1 Skill Lifecycle Management

```python
class SkillLifecycle:
    """Full lifecycle management for skills.
    
    Based on: Ratchet (2026), SkillOS (2026)
    Lyra implementation: lyra_skills/lifecycle/
    
    A skill goes through: CREATE → VERIFY → PUBLISH → MONITOR → EVOLVE → RETIRE
    """
    
    def __init__(self):
        self.registry = SkillRegistry()
        self.curator = SkillCurator()      # GRPO-trained, composite reward
        self.learner = SkillLearner()       # Trace2Skill pipeline
        self.evolver = SkillEvolver()       # Auto-optimization
        self.monitor = SkillMonitor()       # Usage tracking, drift detection
    
    def publish(self, skill: Skill) -> bool:
        """Publish a new skill to the registry."""
        # 1. Verify: does it work?
        if not self._verify(skill):
            return False
        
        # 2. Deduplicate: does this skill already exist?
        if self.registry.find_similar(skill):
            self._suggest_merge(skill)
            return False
        
        # 3. Rate: contribution scoring
        skill.score = self.curator.evaluate(skill)
        
        # 4. Register with bounded active-cap
        if self.registry.active_count >= self.registry.MAX_ACTIVE:
            # Evict lowest-scoring skill (non-divergence guarantee)
            self.registry.evict_lowest()
        
        self.registry.register(skill)
        return True
    
    def monitor_health(self) -> dict:
        """Check all skills for staleness, drift, and usage."""
        report = {"healthy": [], "stale": [], "drifting": [], "unused": []}
        
        for skill in self.registry.all():
            # Usage check: has anyone used this in 90 days?
            if skill.days_since_last_use > 90:
                report["unused"].append(skill)
                continue
            
            # Drift check: is the skill still working?
            if self.monitor.detect_drift(skill):
                report["drifting"].append(skill)
                self.evolver.auto_repair(skill)
                continue
            
            # Staleness check: has this skill been updated in 180 days?
            if skill.days_since_update > 180:
                report["stale"].append(skill)
                continue
            
            report["healthy"].append(skill)
        
        return report
```

### 3.2 The Skill Discovery Problem

```
THE SKILL DISCOVERY PROBLEM:

  Month 1: 10 skills. Easy to browse. "Let me see what skills exist."
  Month 6: 80 skills. Need search. "Find skills about database migration."
  Month 12: 200+ skills. Need recommendation. "Based on your task, you
           might want: schema-validator, migration-tester, rollback-planner."
  Month 24: 500+ skills. Need curation. "Top 5 most reliable skills for
           this task. 3 are deprecated. 2 are experimental."

LYRA'S SKILL DISCOVERY ARCHITECTURE:

  L0: TRIGGER-BASED (automatic, no user action)
  ├── 150+ keyword/regex triggers
  ├── "database migration" → triggers: db-migration-planner,
  │   schema-diff-generator, rollback-scripter
  └── Agent doesn't need to know skills exist. Triggers match automatically.

  L1: SEMANTIC SEARCH (user asks)
  ├── "Find skills for analyzing supplier risk"
  ├── Hybrid retrieval: BM25 + Vector + RRF
  └── Returns: supplier-risk-analyzer, financial-health-checker,
      compliance-verifier, contract-analyzer

  L2: RECOMMENDATION (proactive)
  ├── Based on task classification + skill usage patterns
  ├── "Teams working on procurement tasks commonly use these 5 skills"
  └── Collaborative filtering: "Teams like yours also found X useful"

  L3: CURATION (quality-gated)
  ├── Contribution score: usage × success_rate × recency × peer_reviews
  ├── "Bounded active-cap": only top N skills are "recommended"
  └── Low-scoring skills aren't deleted — they're just not promoted
```

---

## 4. Tool Search: Deferred Schema

### 4.1 The Context Problem

```
THE TOOL CONTEXT PROBLEM:

  200 tools. Each tool has: name, description, parameters, examples.
  Average tool description: ~300 tokens.
  200 tools × 300 tokens = 60,000 tokens.

  The agent's context window is ~200K tokens. Loading all tool schemas
  consumes 30% of context BEFORE the agent starts thinking.

  But the agent only needs 2-5 tools per task.
  60,000 tokens loaded, 2,500 tokens actually used. 95.8% waste.

DEFERRED SCHEMA LOADING (Lyra: lyra_core/tools/tool_search.py):

  STEP 1: Load tool INDEX only (~50 tokens per tool → 10K total)
  ├── tool_id, name, 1-line description, category, trigger_keywords
  └── 5% of full schema size. Always loaded.

  STEP 2: Semantic tool search on task start
  ├── "I need to analyze a CSV file and send results by email"
  ├── Search index for: "csv", "analyze", "email", "send"
  └── Returns top 5 matching tools: csv-reader, data-analyzer,
      email-sender, report-formatter, file-attacher

  STEP 3: Load full schemas for matched tools only
  ├── 5 tools × 300 tokens = 1,500 tokens
  └── 97.5% context savings vs loading all 200 tools

  STEP 4: Agent can request more tools at any time
  ├── "I also need to validate the email addresses in the CSV"
  ├── Search triggered: "validate email"
  └── email-validator tool loaded
```

---

## 5. The Plugin Architecture

```yaml
# Plugin Architecture (Lyra UI layer)
plugins:
  architecture:
    isolation: "Each plugin runs in its own context. No shared state."
    lifecycle: "load → activate → deactivate → unload"
    permissions: "Declared in manifest. User must approve on first use."
    
  manifest_schema:
    name: "plugin-name"
    version: "1.0.0"
    description: "What this plugin adds"
    author: "team@company.com"
    permissions:
      - "read:theme_config"
      - "write:sound_output"
    entry_point: "plugin_name/index.js"
    dependencies:
      "lyra-ui": ">=2.0.0"
    
  extension_points:
    themes:
      description: "Visual themes for the TUI"
      interface: "ThemeProvider"
      example: "12 curated themes (Dracula, Nord, Solarized, ...)"
    
    sound_packs:
      description: "Sound effect themes for agent events"
      interface: "SoundPackProvider"
      example: "Fantasy, Sci-Fi, Office, Nature, Minimal"
    
    keybindings:
      description: "Custom keyboard shortcuts"
      interface: "KeybindingProvider"
      example: "Vim mode, Emacs mode, custom mappings"
    
    widgets:
      description: "Custom UI components for the dashboard"
      interface: "WidgetProvider"
      example: "Cost monitor, agent status, skill usage chart"
    
    commands:
      description: "Custom slash commands"
      interface: "CommandProvider"
      example: "/deploy-agent, /audit-safety, /run-benchmark"
```

---

## 6. Systems to Build

1. **Package Registry & Discovery Service** — A central registry for all Lyra packages. Shows: tier, status, dependencies, usage stats, last update. Searchable by capability, team, and dependency graph. The internal "npm/PyPI" for agent capabilities.

2. **Skill Marketplace** — A browsable, searchable catalog of all skills. Shows: description, triggers, success rate, usage count, contributor, last verified. Includes contribution guide: "Write a skill in 15 minutes." Includes curation: editor's picks, trending, most reliable.

3. **Tool Search Engine** — Semantic search across all available tools. Deferred schema loading: load full schema only when matched to a task. Context savings: 95% vs loading all tools. OpenTelemetry integration: track which tools are actually used.

4. **Contribution Analytics Dashboard** — Shows: who's contributing, what's being used, what's stagnating. Contribution leaderboard (gamification). Package health scores. Dependency freshness. "The platform's open-source health, for an internal platform."

---

## References

- Lyra SOUL.md — Innovation Lineage, Operating Principle 7 (Package Isolation)
- Lyra ARCHITECTURE.md — Skills Ecosystem (56 skills, 14 packs), Tools (200+ planned, Tool Search), Plugin Architecture
- [Ratchet (2026)](https://arxiv.org/abs/2605.22148) — Skill lifecycle management, bounded active-cap
- [SkillOS (2026)](https://arxiv.org/abs/2605.06614) — GRPO-trained skill curator
- [Trace2Skill (2026)](https://arxiv.org/abs/2605.21810) — Auto-skill extraction pipeline
- Chapter 338: Agent Skills Engineering & Tool Design — 6 golden rules, SKILL.md spec
- Chapter 330: Agent Platform Engineering — SDK design, multi-tenancy
- Chapter 348: Agent Team Topologies — platform-as-product model
