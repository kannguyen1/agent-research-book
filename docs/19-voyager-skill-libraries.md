# 19 — Voyager-Style Skill Libraries

**Definition.** Voyager (Wang et al., 2023, TMLR 2024) is a lifelong learning agent for Minecraft that automatically discovers, writes, verifies, and composes executable skills. Its three innovations are: (1) an automatic curriculum that proposes progressively harder tasks, (2) iterative code generation with environment feedback, and (3) a persistent skill library — a vector-indexed database of vetted JavaScript functions the agent can retrieve and compose into new, more complex skills. The agent's capabilities grow continuously without weight updates, purely through the accumulation and combination of code. The paradigm generalizes far beyond Minecraft: any agent that writes code in a verifiable environment can benefit from a skill library.

## Paper Origins

Voyager was introduced by Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi "Jim" Fan, and Anima Anandkumar at NVIDIA, published on arXiv in May 2023 (arXiv:2305.16291) and accepted at Transactions on Machine Learning Research (TMLR) in 2024. The team built Voyager on top of MineDojo (their prior open-ended Minecraft benchmark) and Mineflayer (a JavaScript API for Minecraft bot control).

The paper's headline results were striking:

- **3.3x more unique items** collected than the previous state-of-the-art (AutoGPT baseline).
- **2.3x longer exploration distance** — the agent stayed engaged with the environment rather than looping.
- **15.3x faster tech-tree milestone unlocking** — Voyager reached wooden tools, stone tools, iron tools, and diamond at speeds far exceeding any prior Minecraft agent.
- **Skill transfer:** Voyager could transfer its learned skill library to a fresh Minecraft world and solve novel tasks from scratch. Other approaches (ReAct, Reflexion, AutoGPT) struggled to generalize.

The paper's core insight: current LLM agents are amnesiac. They solve a task, discard everything they learned, and start from scratch next time. In environments with a long tail of composable tasks — crafting, construction, exploration — this is exponentially wasteful. A skill library solves the amnesia problem at the code level: if the agent has already learned to `mine_block`, `craft_item`, and `navigate_to`, a new task like "build a house" becomes a composition problem, not a from-scratch reasoning problem.

## Architecture: Three Interacting Loops

### 1. Automatic Curriculum

The curriculum is a meta-prompt that proposes the next task given:
- The agent's current state (inventory, position, health)
- The agent's current skill library (what it already knows how to do)
- The agent's recent task history (what it just completed or failed)

The prompt instructs: "Propose a task that is achievable given the agent's current skills, but non-trivial. Prioritize tasks that unlock new capabilities. Do not repeat a task from the recent history."

This is in-context novelty search: the LLM acts as an open-ended exploration director. The curriculum avoids both plateaus (doing the same easy thing forever) and cliffs (attempting impossible tasks the agent lacks skills for). The paper's ablation showed that removing the curriculum reduced unique item discovery by ~40% — without it, the model kept mining the same block type.

### 2. Iterative Prompting with Environment Feedback

For each curriculum task, the agent enters a code-generation loop:

```
for attempt in range(max_attempts):
    context = retrieve_relevant_skills(task, skill_library, top_k=5)
    code = model.generate_code(task, state, context, errors)
    result = execute_in_minecraft(code)
    if verifier.task_complete(task, result):
        return code  # success
    errors.append(result.error_message)
    # On next iteration, errors inform the code generation
```

The loop is ReAct-style but operating at the code level: the model writes a program, runs it, gets environment feedback (Minecraft state changes + JavaScript errors), and fixes the program. The key difference from textual ReAct: the "action" is a complete program, not a single API call. This lets the model express multi-step procedures (walk to tree, equip axe, chop 3 times, pick up logs) in a single generation instead of a turn-by-turn dialogue.

### 3. Skill Library

This is the persistent knowledge store. Each entry contains:

```javascript
/*
Skill: mineWoodLog
Description: Navigate to the nearest tree, equip an axe if available
  (or use bare hands), chop the bottom log block, and pick up the dropped
  wood log. Returns true on success, false if no tree found within 32 blocks.
Dependencies: navigateTo(blockType, maxDistance), equip(itemName)
*/
async function mineWoodLog(bot) {
    const tree = bot.findBlock({ matching: block => block.name === 'oak_log',
                                  maxDistance: 32 });
    if (!tree) { bot.chat("No tree nearby"); return false; }
    await bot.lookAt(tree.position);
    const axe = bot.inventory.items().find(i => i.name.includes('axe'));
    if (axe) await bot.equip(axe, 'hand');
    await bot.dig(tree);
    await bot.waitForTicks(20); // Wait for item to drop
    return true;
}
```

Key design decisions the paper made:

- **Indexed by embedding of docstring, not function body.** The semantic search query matches the task description against skill descriptions. This prevents exact keyword matching from missing conceptually similar skills.
- **Function-level granularity.** Each skill is one function, ~10-40 lines. This is the sweet spot: fine enough for composition, coarse enough that retrieval returns meaningful building blocks.
- **Versioned and verified.** A skill is only saved after the verifier confirms the task was completed. Failed programs are never stored. This is critical: one bad skill poisons all future compositions.
- **Immutable after saving.** Skills are not edited. If `mineWoodLog` needs improvement, a new skill `mineWoodLogV2` is created. This prevents silent degradation of skills that other compositions depend on.

## Skill Composition: The Exponential Capability Curve

The power of the skill library is composition. Voyager doesn't just learn primitives — it learns how to combine them, and those combinations themselves become skills for the next level up:

```
Level 0 (primitive API calls):
  bot.dig(), bot.equip(), bot.navigate()

Level 1 (Voyager skills):
  mineWoodLog()     = navigate + dig + pickup
  craftWoodPlanks() = navigate + craft + inventory
  craftSticks()     = craft + inventory

Level 2 (composed):
  craftWoodenPickaxe() = craftSticks() + craftWoodPlanks() + craft()
  mineStone()          = mineWoodLog() adapted for stone blocks

Level 3 (further composed):
  craftFurnace()   = mineStone() + craft()
  smeltIron()      = craftFurnace() + mineStone() + navigate + smelt()

Level N... (the tree compounds)
```

This is exactly how human Minecraft players learn: you figure out how to punch a tree, then that skill becomes background for crafting a pickaxe, then the pickaxe unlocks stone, stone unlocks furnaces, furnaces unlock iron, and so on. Voyager formalizes this as code composition with a vector retrieval mechanism.

## Mermaid Flow Diagram

```mermaid
flowchart TD
    subgraph Curriculum["Automatic Curriculum"]
        S["Agent State<br/>(inventory, position, health)"] --> CP["Curriculum Proposer<br/>LLM: propose next task"]
        SL["Skill Library<br/>(vector DB)"] --> CP
        RH["Recent Task History"] --> CP
        CP --> Task["New Task:<br/>craft stone pickaxe"]
    end

    Task --> Loop{"Attempt < max?"}
    Loop -->|Yes| Retrieve["Retrieve similar skills<br/>from vector DB (top-k=5)"]
    Retrieve --> GenCode["LLM: generate JavaScript<br/>with Mineflayer API"]
    GenCode --> Execute["Execute in Minecraft"]
    Execute --> Feedback["Environment feedback:<br/>state changes, JS errors"]
    Feedback --> Verify{"Verifier:<br/>task complete?"}
    Verify -->|Yes| Save["Save skill to library<br/>with docstring embedding"]
    Verify -->|No| Err["Append errors to context"]
    Err --> Loop
    Save --> Update["Update agent state"] --> Curriculum
```

## Concrete Code: Skill Library Implementation

```python
import hashlib
import json
from dataclasses import dataclass, field
from typing import Callable

@dataclass
class Skill:
    name: str
    code: str
    docstring: str
    embedding: list[float]
    dependencies: list[str]      # skill names this depends on
    version: int = 1
    times_used: int = 0
    times_succeeded: int = 0

class SkillLibrary:
    """Vector-indexed skill library with retrieval, saving, and audit."""

    def __init__(self, embed_fn: Callable, vector_db, verifier: Callable):
        self.embed = embed_fn
        self.db = vector_db
        self.verifier = verifier

    def retrieve(self, task_description: str, k: int = 5) -> list[Skill]:
        query_embedding = self.embed(task_description)
        results = self.db.search(query_embedding, top_k=k)
        return [self._deserialize(r) for r in results
                if r.score > 0.5]  # similarity threshold

    def save(self, name: str, code: str, docstring: str,
             task_result: dict) -> Skill | None:
        # Gate: only save if verifier confirms task completion
        if not self.verifier.confirms_completion(task_result):
            return None

        # Deduplicate: check if an equivalent skill already exists
        code_hash = hashlib.sha256(code.encode()).hexdigest()
        existing = self.db.get_by_hash(code_hash)
        if existing:
            existing.times_used += 1
            return existing

        # Extract dependencies from code (function calls to other skills)
        deps = self._extract_dependencies(code)

        skill = Skill(
            name=name,
            code=code,
            docstring=docstring,
            embedding=self.embed(docstring),
            dependencies=deps,
        )
        self.db.insert(skill)
        return skill

    def compose(self, task_description: str, code_generator: Callable) -> str:
        """Retrieve relevant skills and generate a composition."""
        relevant = self.retrieve(task_description, k=5)
        context = "\n\n".join(
            f"// Skill: {s.name}\n// Description: {s.docstring}\n{s.code}"
            for s in relevant
        )
        return code_generator(
            task=task_description,
            available_skills=context,
        )

    def _extract_dependencies(self, code: str) -> list[str]:
        """Identify which existing skills this code calls."""
        # Simple heuristic: find function calls matching known skill names
        known = {s.name for s in self.db.list_all()}
        import re
        called = set(re.findall(r'\b(' + '|'.join(known) + r')\s*\(', code))
        return list(called)

    def audit(self) -> dict:
        """Return library health metrics."""
        skills = self.db.list_all()
        unused = [s for s in skills if s.times_used == 0]
        low_success = [s for s in skills
                       if s.times_used > 5 and s.times_succeeded / s.times_used < 0.5]
        return {
            "total_skills": len(skills),
            "unused_skills": len(unused),
            "low_success_rate_skills": len(low_success),
            "avg_dependencies": sum(len(s.dependencies) for s in skills) / max(len(skills), 1),
        }
```

## Failure Modes and Defenses

### Skill Library Poisoning
The most dangerous failure mode. An incorrect skill gets saved because the verifier was wrong or the environment was in a lucky state. Every future composition built on this skill inherits the error. The compound effect: 10 skills that depend on a poisoned skill are all unreliable, and debugging requires tracing the dependency chain.

Defenses:
- **Strict verification gate.** Never bypass the verifier. If the verifier is uncertain, flag the skill as "experimental" and limit its retrieval in production contexts.
- **Periodic re-validation.** Once every N cycles, re-run each skill in a fresh environment to confirm it still works. Minecraft API changes, game updates, or environment drift can break previously working skills.
- **Dependency tracking.** The library maintains an explicit dependency graph. When a skill is flagged as broken, all downstream dependents are flagged for re-validation.
- **Skill versioning.** Never edit in place. `mineWoodLog_v2` is a new entry; `mineWoodLog_v1` remains available for skills that depend on its exact behavior.

### Retrieval Failures
- **Over-retrieval:** top-k=5 returns 3 irrelevant skills that bloat context and confuse the code generator. Fix: similarity score threshold — only include skills with cosine similarity > 0.5.
- **Under-retrieval:** the agent re-implements `navigateToTree` because the query "walk toward forest" didn't match the stored docstring "Navigate to nearest tree." Fix: index on multiple paraphrases of each skill's purpose. Use hybrid search (dense embeddings + keyword BM25).

### Curriculum Collapse
The curriculum degenerates to proposing trivial tasks ("mine oak wood" repeated 50 times) because they're within the agent's capability and the curiosity prompt wasn't strong enough. Fix: a novelty score that penalizes task families seen recently; a difficulty ramp that requires each task to use at least N existing skills.

## Lyra's Skill Library Adoption

Lyra implements skill libraries in two tiers:

1. **Harness-level skills** (human-authored, see chapter 04): The equivalent of Voyager's Level 1 primitives. Skills like "run-tests", "analyze-git-diff", "deploy-staging" are written by engineers, verified, and stored with rich docstrings. The agent retrieves them by task description.

2. **Agent-discovered skills** (Voyager-style, experimental): The Lyra research agent, when executing a complex research workflow, sometimes discovers reusable sub-workflows. After a sub-workflow succeeds (e.g., "search across N databases, merge results, deduplicate by DOI"), the agent proposes saving it as a skill. A human reviewer approves or rejects the proposal. Over time, the agent accumulates a library of research patterns that were discovered, not designed.

The key difference from pure Voyager: Lyra gates skill creation on human review for safety-critical skills (file edits, deploys, external API calls), while allowing fully automatic skill creation for read-only, sandboxed operations (research, code analysis, summarization). This hybrid model balances capability accumulation with safety.

## Nested Research: Beyond Minecraft

### Voyager in Software Engineering (SWE-Agent, OpenDevin)
The SWE-Agent paper (Yang et al., 2024) adapted Voyager's "code as action" pattern to software engineering: the agent's action space is editing files, running tests, and navigating the codebase. The skill library stores patterns like "add-a-new-API-endpoint" (create route, create handler, create test, update OpenAPI spec). This reduced the average steps to fix GitHub issues by ~30% compared to agents without skill memory.

### Voyager vs. CodeAct
CodeAct (Wang et al., 2024, arXiv:2402.01030) proposes that ALL agent actions should be expressed as executable code, not as structured tool calls. Voyager prefigured this: the agent's interaction with Minecraft is entirely through JavaScript programs, not through a constrained action grammar. The difference: Voyager saves and composes those programs across tasks; CodeAct generates fresh code each time. A CodeAct + Skill Library hybrid would be a natural next step — all actions are code, and successful code patterns are stored for reuse.

### The Verification Bottleneck
The hardest part of Voyager in practice is the verifier. In Minecraft, checking "did you collect a stone pickaxe?" is easy (check inventory). In the real world, checking "did you correctly analyze this financial report?" requires an LLM judge — which may be as error-prone as the generator. The skill library is only as reliable as the verifier that gates entry. Lyra's approach: use multi-signal verification (tests + linters + LLM judge + optional human review), weight signals by reliability, and require higher verification confidence for skills with write-side effects.

## References

- Wang et al., "Voyager: An Open-Ended Embodied Agent with Large Language Models", TMLR 2024 — https://arxiv.org/abs/2305.16291
- Voyager project site and code — https://voyager.minedojo.org/
- Wang et al., "Executable Code Actions Elicit Better LLM Agents" (CodeAct), 2024 — https://arxiv.org/abs/2402.01030
- Yang et al., "SWE-Agent: Agent-Computer Interfaces Enable Automated Software Engineering", 2024 — https://arxiv.org/abs/2405.15793
- Fan et al., "MineDojo: Building Open-Ended Embodied Agents with Internet-Scale Knowledge", NeurIPS 2022 — https://arxiv.org/abs/2206.08853
- Lilian Weng, "LLM Powered Autonomous Agents" — https://lilianweng.github.io/posts/2023-06-23-agent/
