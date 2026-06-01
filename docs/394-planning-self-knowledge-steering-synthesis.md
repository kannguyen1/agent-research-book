# §3.20–§3.23 Synthesis: Self-Knowledge, Planning, Economics & Human Steering

> **Master Prompt Sections:** §3.20 Self-Evaluation/Uncertainty, §3.21 Planning/Reasoning, §3.22 Economics (see also 393), §3.23 Human-Agent Interaction  
> **Lyra Workstreams:** §4.19 Self-Knowledge, §4.20 Planning, §4.21 Economics, §4.22 Steering

---

# Part A: Self-Knowledge & Uncertainty (§3.20)

## 1. LLMs Must Be Taught to Know What They Don't Know
**Paper:** [arxiv.org/abs/2406.08391](https://arxiv.org/abs/2406.08391) | NeurIPS 2024

### Core Finding
Fine-tuned uncertainty estimation produces **calibrated confidence** that generalizes across models. LLMs CAN learn to say "I don't know" reliably.

### Lyra Adoption
- **Confidence calibration:** Train confidence estimator on Lyra's task types
- **Abstention gate:** If confidence < threshold, escalate to human or stronger model
- **Calibration metric:** ECE (Expected Calibration Error) — track over time

---

## 2. LLM Honesty Survey — Self-Knowledge Taxonomy
**Paper:** [github.com/SihengLi99/LLM-Honesty-Survey](https://github.com/SihengLi99/LLM-Honesty-Survey) | TMLR 2025

### Taxonomy
- **Known-knowns:** Confident + correct → proceed
- **Known-unknowns:** Confident about uncertainty → escalate/ask
- **Unknown-knowns:** Unconfident + correct → trust issue (missed opportunity)
- **Unknown-unknowns:** Unconfident + incorrect → danger zone

### Lyra Adoption
- **Honesty quadrant tracking:** Track which quadrant Lyra operates in per task type
- **Unknown-unknown reduction:** Active learning to move from UU → KU
- **Overconfidence penalty:** KU quadrant is safe; UU quadrant is dangerous

---

## 3. Beyond "I Don't Know" — Data vs Model Uncertainty
**Paper:** [arxiv.org/abs/2604.17293](https://arxiv.org/abs/2604.17293) | 2026

### Key Distinction
- **Data uncertainty:** The question is genuinely ambiguous (multiple valid answers)
- **Model uncertainty:** The model lacks knowledge (should know but doesn't)
- Different strategies for each: data uncertainty → present options; model uncertainty → escalate

### Lyra Adoption
- **Uncertainty type classification:** Data uncertainty → "Here are 3 possible interpretations"; Model uncertainty → "I need to research this further"
- **User communication:** Explain WHY uncertain, not just THAT uncertain

---

## 4. MATU — Uncertainty Quantification for Multi-Agent Systems
**Paper:** [arxiv.org/abs/2604.08708](https://arxiv.org/abs/2604.08708) | ASU/UC Riverside, Apr 2026

### Core Innovation
UQ for the SWARM: not just single-agent confidence, but multi-agent collective uncertainty via tensor decomposition. Handles cascading multi-step uncertainty, variable comms paths, diverse topologies.

### Lyra Adoption
- **Swarm-level confidence:** When multiple agents agree, is that genuine consensus or groupthink?
- **Tensor UQ:** Stack agent outputs → decompose → extract genuine uncertainty
- **Anomaly detection:** Sudden consensus = possible collusion or sycophancy (see Lying with Truths)

---

# Part B: Planning & Reasoning (§3.21)

## 5. RAP — Reasoning via Planning with World Model
**Paper:** [arxiv.org/abs/2305.14992](https://arxiv.org/abs/2305.14992) | EMNLP 2023

### Core Idea
MCTS + LLM-as-world-model. The LLM simulates "what would happen if I took action X?" → MCTS explores action tree → selects best path.

### Lyra Adoption
- **LLM-as-simulator for planning:** Before executing, simulate outcomes internally
- **MCTS over action space:** When multiple strategies possible, search before committing
- **World model = Lyra's knowledge + memory:** Not a separate trained model — Lyra's existing knowledge

---

## 6. SWE-Search — MCTS for Repo-Level SWE
**Paper:** [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/a1e6783e4d739196cad3336f12d402bf-Paper-Conference.pdf)

### Core Innovation
MCTS + value agent for repository-level software engineering tasks. The value agent predicts "is this search path promising?" before expanding.

### Lyra Adoption
- **Value-guided search:** Train a lightweight value model to score partial solutions
- **Repo-level reasoning:** Search over files, functions, and edits as MCTS tree
- **Pruning:** Don't expand unpromising branches

---

## 7. AFlow — MCTS Over Agentic Workflows
**Paper:** [arxiv.org/abs/2410.10762](https://arxiv.org/abs/2410.10762) | ICLR 2025

### Core Innovation
MCTS where **nodes = whole workflows**, not individual actions. Search the space of "how should I structure this multi-step task?"

### Lyra Adoption
- **Workflow search:** For complex tasks, search workflow structures before executing
- **Node = sub-task + tool selection + model choice:** Each node is a complete execution unit
- **Value = task success probability × cost:** Optimize for success per token

---

## 8. MC-DML — MCTS with In-Trial & Cross-Trial Memory
**Paper:** [arxiv.org/abs/2502.13886](https://arxiv.org/abs/2502.13886) | ICLR 2025

### Core Innovation
MCTS that remembers BOTH:
- **In-trial memory:** What happened earlier in THIS search?
- **Cross-trial memory:** What happened in PAST searches on similar tasks?

### Lyra Adoption
- **Planning with memory:** Lyra's planner learns from past planning successes/failures
- **In-workflow memory:** What nodes have been explored in this workflow?
- **Cross-workflow memory:** What workflows worked for similar tasks?

---

# Part C: Human Steering & Interruptibility (§3.23)

## 9. Core Principle: Steer-by-Exception

From Anthropic's Agent View design (see master prompt §3.1 for detailed analysis):

**The user's role shifts from "talk to agent 1:1" to "dispatch and monitor a fleet."** The UX pattern:
1. Dispatch tasks to background agents
2. Monitor fleet at a glance (cheap model writes row summaries)
3. Peek at agent state without attaching (quick preview)
4. Intervene only when needed (steer, redirect, approve)
5. Attach for full conversation only for deep interaction

### Lyra Adoption (§4.22)
- **Fleet view (§4.13):** One screen showing all agent sessions with status
- **Cheap row summaries (§4.5):** Haiku-class model writes one-line status per agent, refreshed ≤15s
- **Peek panel:** Quick preview without attaching (latest output, current question, PRs)
- **Steering commands:** `/redirect <agent> "focus on X"`, `/approve <agent>`, `/stop <agent>`

---

## 10. Interrupt Semantics

### Barge-In Patterns
- **Soft interrupt:** "Hey Lyra, also consider..." → agent acknowledges and adjusts
- **Hard interrupt:** "STOP. That approach is wrong." → agent stops, reflects, replans
- **Direction change:** "Actually, focus on Y instead of X" → agent re-prioritizes

### Lyra Adoption
- **Interrupt handling:** Agent loop checks for interrupts at every turn boundary
- **Graceful state preservation:** Interrupted work is saved, not lost
- **Replan on interrupt:** Agent re-evaluates plan when redirected mid-task

---

## 11. Approval Gates

### Risk-Based Approval
- **Low-risk (reads, searches):** Auto-approve
- **Medium-risk (file writes, git commits):** Semi-auto (approve after showing diff)
- **High-risk (deployments, destructive ops):** Manual approval required
- **Critical (security, production):** Multi-party approval required

### Lyra Adoption
- **Permission modes (§4.12):** Map to risk tiers
- **Unwatched agent guard:** Background agents CANNOT use bypass/auto for high-risk without prior explicit human accept
- **Undo/rewind:** Every approved action has an undo capability

---

## 12. Trust Calibration

### The Problem
Users either:
- **Over-trust:** "The agent is always right" → don't review, miss errors
- **Under-trust:** "I need to check everything" → no time savings, defeat the purpose

### The Solution
Calibrated confidence + transparency:
- **Show confidence:** "I'm 85% confident this is correct because [reasons]"
- **Show reasoning:** Not just answer, but how agent arrived at it
- **Show alternatives:** "Alternative approaches I considered: A, B. I chose C because..."
- **Admit uncertainty:** "I'm not sure about X — you should verify this"

### Lyra Adoption
- **Confidence display in UI:** Every output shows confidence level
- **Reasoning trace visible:** User can expand to see full reasoning
- **Calibration tracking:** Track whether Lyra's confidence matches actual correctness over time

---

# Part D: Autoscientists & Skills (§3.6 + §3.7 Brief)

See also: `390-deep-research-mcp-coding-agents-synthesis.md` (deep research), `388-self-improving-self-evolving-agents-synthesis.md` (self-evolution)

## 13. AutoScientists — Self-Organizing Research Teams
**Project:** [autoscientists.openscientist.ai](https://autoscientists.openscientist.ai) | **Paper:** [arxiv.org/abs/2605.28655](https://arxiv.org/abs/2605.28655) | **Code:** [github.com/mims-harvard/AutoScientists](https://github.com/mims-harvard/AutoScientists) | Harvard

### Architecture
Decentralized teams of agents that:
- Generate hypotheses
- Design and run experiments
- Write analysis code
- Analyze failures and revise strategy
- Self-organize around most promising leads
- Keep shared success/failure log to avoid redundant work

### Key Pattern: Adversarial Critique Before Spend
Before running an expensive experiment, agents critique each other's proposals. Only the strongest proposals survive to execution.

### Lyra Adoption (§4.15)
- **Self-organizing research teams:** Lyra's research agents should dynamically form teams around promising leads
- **Shared log:** Centralized record of what's been tried, what worked, what failed
- **Critique-before-spend gate:** Adversarial review before expensive operations

---

## 14. VirSci — Virtual Scientists
**Paper:** [arxiv.org/abs/2410.09403](https://arxiv.org/abs/2410.09403) | Su et al., Oct 2024

### Core Idea
Team of agents collaboratively GENERATE, EVALUATE, and REFINE research ideas. Mimics real scientific teamwork. Beats SOTA on producing novel ideas.

### Lyra Adoption
- **Idea generation pipeline:** Generate → Evaluate → Refine → Repeat
- **Novelty assessment:** Check against existing literature before claiming novelty
- **Team diversity:** Different agent "personalities" generate more diverse ideas

---

## 15. SkillNet — "npm for AI Skills"
**Paper:** [arxiv.org/abs/2603.04448](https://arxiv.org/abs/2603.04448) | **Code:** [github.com/zjunlp/SkillNet](https://github.com/zjunlp/SkillNet) | ZJU-NLP

### Core Idea
End-to-end skill ecosystem: search, install, create, evaluate, organize:
- **Auto-generate:** Creates SKILL.md + scripts/references/assets from GitHub repos, PDFs, conversations, execution trajectories
- **5-dimension quality scoring:** Evaluates skills on correctness, efficiency, robustness, generality, readability
- **Skill graph:** Similarity, composition, dependency relationships between skills

### Lyra Adoption (§4.4)
- **Skill auto-generation:** From Lyra's own execution trajectories → extract reusable skills
- **Skill quality scoring:** Auto-evaluate before adding to library
- **Skill graph:** Navigate related skills, find compositions

---

## Implementation Priority Summary

| Priority | Component | Section | Effort | Impact |
|----------|-----------|---------|--------|--------|
| **P0** | Confidence calibration + abstention gate | §4.19 | Medium | Critical |
| **P0** | Risk-based approval gates | §4.12 | Medium | Critical |
| **P0** | Steer-by-exception UX (fleet view) | §4.22 | High | High |
| **P1** | MCTS planning with memory (MC-DML pattern) | §4.20 | High | High |
| **P1** | Swarm UQ (MATU) | §4.19 | High | High |
| **P1** | AutoScientists critique-before-spend gate | §4.15 | Medium | High |
| **P1** | Interrupt handling + state preservation | §4.22 | Medium | High |
| **P2** | AFlow workflow search | §4.20 | High | Medium |
| **P2** | SkillNet auto-skill-generation | §4.4 | High | Medium |
| **P2** | Trust calibration display in UI | §4.1 | Low | Medium |
| **P3** | LLM-as-world-model simulation (RAP) | §4.20 | High | Medium |
| **P3** | SWE-Search value-guided code search | §4.20 | High | Medium |
