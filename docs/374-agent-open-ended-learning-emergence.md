# 374 — Agent Open-Ended Learning & Emergence

## The Self-Improving Agent

Every agent architecture discussed so far shares a common assumption: the agent's capabilities are bounded by what its designers explicitly built. An agent with 25 skills can do 25 things. An agent with a fixed goal decomposition engine can only pursue goals that fit its decomposition templates. An agent with a static coordination protocol can only collaborate in pre-scripted ways.

Open-ended learning breaks this assumption. It asks: can an agent discover capabilities its designers never anticipated? Can it formulate goals it was never programmed to pursue? Can novel collective behaviors emerge from simple agent interaction rules?

This chapter deconstructs Lyra's open-ended learning and emergence architecture across 8 packages: `lyra-open-ended` for self-directed goal proposal, `lyra-ecology` and `lyra-emergence` for emergence detection, `lyra-emergent-coord` for emergent coordination protocols, `lyra-self-rewrite` and `lyra-meta-evolution` for recursive self-improvement, `lyra-evolution` for evolutionary search, and `lyra-agent-swarm` for collective behavior.

---

## 1. The Open-Ended Learning Thesis

### 1.1 Why Open-Endedness Matters

Closed systems converge. Given a fixed set of goals, a fixed set of skills, and a fixed optimization landscape, any agent will eventually saturate — it'll find the best possible behavior within its design space and stop improving.

Open-ended systems diverge. They continually generate novelty because:

1. **Self-directed goals**: The agent proposes its own objectives, not just executes given ones
2. **Auto-curriculum**: Goals naturally increase in difficulty as simpler ones are mastered
3. **Emergent recombination**: Existing skills combine in novel ways the designer never anticipated
4. **Co-evolutionary pressure**: Agents competing for resources drive mutual adaptation

The key architectural insight: **you don't design the capabilities — you design the conditions under which capabilities emerge**.

### 1.2 The POET Principle

Lyra's open-ended architecture follows the POET (Paired Open-Ended Trailblazer) principle:

1. **Paired**: Every agent is paired with an environment (task domain). Agent and environment co-evolve.
2. **Open-Ended**: There is no terminal objective. The system runs indefinitely, generating and solving new problems.
3. **Trailblazer**: Agents transfer skills across environments. A skill learned in one domain can be the foundation for success in another.

This is architecturally distinct from traditional RL with a fixed reward function. There is no "winning" — there is only continuous exploration of an unbounded possibility space.

---

## 2. Self-Directed Goal Proposal

### 2.1 The OpenEndedLearner

`lyra-open-ended` implements an agent that generates and pursues its own goals:

```python
class OpenEndedLearner:
    def __init__(self, goal_templates, skill_library, fitness_evaluator):
        self._goal_templates = goal_templates    # 45 templates across 8 domains
        self._skill_library = skill_library
        self._fitness_evaluator = fitness_evaluator
        self._goal_history: list[Goal] = []
        self._achievement_history: list[Achievement] = []
    
    def propose_goal(self) -> Goal:
        # Generate novel goal from template + curriculum state
        
    def pursue_goal(self, goal: Goal) -> GoalOutcome:
        # Decompose, execute, evaluate
        
    def learn_from_outcome(self, outcome: GoalOutcome):
        # Extract skills, update curriculum, adjust difficulty
```

### 2.2 Goal Templates (45 Across 8 Domains)

Goals are generated from parameterized templates that span Lyra's capability domains:

| Domain | Template Count | Example |
|---|---|---|
| Code Generation | 8 | "Implement a {data_structure} with {performance_constraint}" |
| Code Analysis | 6 | "Find and fix {bug_type} in {codebase_size}-file codebase" |
| System Design | 5 | "Design a {system_type} handling {throughput} req/s" |
| Research | 7 | "Synthesize findings on {topic} from {source_count} papers" |
| Testing | 6 | "Achieve {coverage_target}% coverage on {module}" |
| Optimization | 5 | "Reduce latency of {operation} by {target_percent}%" |
| Security | 4 | "Find and exploit {vulnerability_class} in {target}" |
| Meta-Learning | 4 | "Improve the {component} of my own architecture" |

Templates are parameterized with difficulty levels (1-10), domain-specific parameters, and novelty constraints (don't repeat a goal that's already been achieved).

### 2.3 Auto-Curriculum via Success-Based Difficulty Scaling

The curriculum adjusts difficulty based on achievement history:

```python
def _adjust_difficulty(self, domain: str, recent_success_rate: float) -> int:
    current_level = self._curriculum_state[domain]
    
    if recent_success_rate >= 0.80:
        return min(current_level + 1, 10)     # level up
    elif recent_success_rate <= 0.30:
        return max(current_level - 1, 1)      # level down
    else:
        return current_level                    # stay
```

This creates a natural learning progression: the agent tackles level-1 goals until it achieves 80% success, then automatically advances to level 2, and so on. The curriculum is **emergent** — it's not pre-programmed by difficulty labels on goals. The difficulty is discovered through attempting and either succeeding or failing.

### 2.4 Keyword-Based Success Rating

The current implementation uses keyword-based heuristics to rate goal success:

```python
SUCCESS_KEYWORDS = [
    "successfully", "completed", "achieved", "implemented",
    "passed all tests", "coverage target met", "latency reduced"
]
FAILURE_KEYWORDS = [
    "failed", "error", "timeout", "could not", "unable to",
    "insufficient", "exceeded budget", "tests failing"
]
```

This is a stub-level implementation. A production system would use LLM-as-judge evaluation or verifiable metrics (test pass rate, benchmark scores, latency measurements).

---

## 3. Emergence Detection

### 3.1 Five Phase Transition Types

`lyra-emergence` detects emergent behaviors through **phase transition detection** — statistically significant shifts in agent behavior patterns:

```python
class PhaseTransitionType(Enum):
    COORDINATION = "coordination"       # agents begin cooperating spontaneously
    SPECIALIZATION = "specialization"   # agents diverge into distinct roles
    INNOVATION = "innovation"           # novel solution strategy appears
    COLLAPSE = "collapse"               # system degrades (diversity collapse, deadlock)
    OSCILLATION = "oscillation"         # periodic cycling between states
```

### 3.2 Sliding Window Detection

The `EmergenceDetector` compares recent behavior against a historical baseline:

```python
class EmergenceDetector:
    def detect(self, metrics_window: list[MetricsSnapshot], 
               baseline_window: list[MetricsSnapshot]) -> list[EmergenceEvent]:
        events = []
        
        for dimension in self._monitored_dimensions:
            recent = self._extract_dimension(metrics_window, dimension)
            baseline = self._extract_dimension(baseline_window, dimension)
            
            # Statistical test for distribution shift
            ks_stat, p_value = scipy.stats.ks_2samp(recent, baseline)
            
            if p_value < self._significance_threshold:  # default 0.01
                effect_size = self._cohens_d(recent, baseline)
                transition_type = self._classify_transition(recent, baseline, dimension)
                
                events.append(EmergenceEvent(
                    dimension=dimension,
                    transition_type=transition_type,
                    effect_size=effect_size,
                    confidence=1.0 - p_value,
                    timestamp=time.time()
                ))
        
        return events
```

The Kolmogorov-Smirnov two-sample test detects distribution shifts without assuming any particular distribution shape. A significant p-value (<0.01) triggers an `EmergenceEvent`. Cohen's d provides the effect size — a statistically significant but tiny shift (d < 0.2) is logged but not alerted on.

### 3.3 Monitored Dimensions

| Dimension | What It Measures | Emergence Example |
|---|---|---|
| Strategy diversity | Variety of solution approaches | Novel approach appears that wasn't in the template set |
| Role specialization | Divergence of agent behavior profiles | Spontaneous division into "explorer" vs "exploiter" agents |
| Communication topology | Agent interaction graph structure | Small-world network emerges from random connections |
| Resource utilization | Allocation efficiency | Self-organizing load balancing |
| Skill recombination | Novel combinations of existing skills | Two skills composed in a way designer never intended |
| Goal novelty | Distance of new goals from known templates | Agent proposes goal outside all 8 template domains |

---

## 4. Agent Ecology & Resource Competition

### 4.1 The Ecology Model

`lyra-ecology` models agents as organisms competing in a shared resource environment:

```python
@dataclass(frozen=True)
class ResourcePool:
    compute_budget: float              # total available compute units
    memory_budget: float               # total available memory
    task_queue: list[Task]             # shared work queue
    knowledge_base: KnowledgeBase      # shared knowledge

@dataclass(frozen=True)
class AgentSpecimen:
    agent_id: str
    capabilities: dict[str, float]     # capability → proficiency score
    resource_consumption: float        # current consumption rate
    fitness: float                     # rolling success rate
    niche: str                         # ecological niche (specialization)
    generation: int                    # evolutionary generation
```

### 4.2 Resource Competition Dynamics

Agents compete for three resource types:

| Resource | Allocation Mechanism | Selection Pressure |
|---|---|---|
| Compute | Token budget per agent per epoch | Favors efficient agents |
| Tasks | Task queue with capability matching | Favors specialists for their niche |
| Knowledge | Shared KB with write quotas | Favors agents that produce reusable knowledge |

The selection pressure is indirect: there's no central "fitness function" picking winners. Instead, agents that use resources efficiently get more resources (more tokens → more tasks → more learning), creating a virtuous cycle for fit agents and a resource starvation cycle for unfit ones.

### 4.3 Niche Formation

Over time, agents spontaneously specialize into ecological niches:

```
Initial state: 10 identical agents, shared task queue
After 100 epochs:
  - 3 agents: code generation specialists (high proficiency, high task match)
  - 2 agents: code review specialists
  - 2 agents: testing specialists
  - 1 agent: security analysis specialist
  - 1 agent: performance optimization specialist
  - 1 agent: generalist (lower proficiency but handles overflow)
```

This specialization is **emergent** — no central controller assigned roles. Each agent gravitated toward the task types where its success rate was highest, which increased its resource allocation, which gave it more practice in that niche, which further increased its proficiency. The positive feedback loop drives specialization.

---

## 5. Emergent Coordination Protocols

### 5.1 From Scripted to Emergent Coordination

Traditional multi-agent systems use scripted coordination: the designer defines message formats, role assignments, and interaction protocols. `lyra-emergent-coord` explores the alternative: **can coordination protocols themselves emerge from simple interaction rules?**

### 5.2 Stigmergy: Communication Through the Environment

```python
class StigmergySystem:
    """Agents communicate by modifying a shared environment (like ants with pheromones)."""
    
    def deposit_signal(self, location: str, signal_type: str, intensity: float):
        """Leave a signal in the shared environment."""
        
    def sense_signals(self, location: str) -> list[Signal]:
        """Read signals left by other agents."""
        
    def evaporate_signals(self, decay_rate: float = 0.95):
        """Signals decay over time, preventing stale information accumulation."""
```

Stigmergy is powerful because it requires no direct agent-to-agent communication protocol. Agents don't need to know about each other — they just read and write to shared state. This is how ant colonies build complex nests without any ant understanding the full plan.

### 5.3 Swarm Intelligence Algorithms

The package implements three bio-inspired swarm algorithms:

**Ant Colony Optimization (ACO)**: Agents deposit pheromone trails on good solution paths. Subsequent agents are probabilistically drawn to stronger trails. Evaporation prevents premature convergence on local optima. Used for routing, scheduling, and path-finding problems.

**Particle Swarm Optimization (PSO)**: Each agent (particle) maintains its position (candidate solution) and velocity (search direction). Particles are attracted to their own best-known position AND the swarm's global best. Used for continuous optimization problems.

**Bee Algorithm**: Scouts explore randomly, return to the hive, and perform "waggle dances" whose duration encodes solution quality. More bees are recruited to promising areas. Balances exploration (scouts) and exploitation (recruits).

### 5.4 Coalition Formation

`CoalitionFormationEngine` enables agents to dynamically form teams:

```python
class CoalitionFormationEngine:
    def propose_coalition(self, task: Task, available_agents: list[Agent]) -> Coalition:
        # 1. Identify required capabilities for the task
        # 2. Score each agent on each required capability
        # 3. Solve the team formation problem (set cover variant)
        # 4. Negotiate coalition terms (ContractNetProtocol)
        
    def negotiate(self, coalition: Coalition) -> bool:
        # Contract Net: manager announces task, agents bid, manager awards
```

**ContractNetProtocol**: A manager agent decomposes the task and announces sub-tasks. Available agents submit bids (capability match × availability × cost). The manager awards sub-tasks to the best bidders. This is a decentralized market mechanism for task allocation.

**MultiRoundNegotiator**: Complex tasks require multiple negotiation rounds. Agents can counter-bid, request sub-task modifications, and form sub-coalitions. The protocol converges when no agent wants to change its bid.

### 5.5 Conflict Resolution

When coalition members disagree on approach:

```python
class ConflictResolver:
    def resolve(self, conflict: CoalitionConflict) -> Resolution:
        strategies = [
            self._authority_resolution,      # designated lead decides
            self._majority_vote,             # majority rules
            self._expertise_weighted_vote,   # more expert agents get more votes
            self._evidence_based,            # run both approaches on subset, compare
            self._escalation,                # escalate to human
        ]
        # Try strategies in order of least-to-most expensive
```

---

## 6. Self-Rewriting & Recursive Improvement

### 6.1 The HyperAgent Architecture

`lyra-self-rewrite` implements the recursive self-improvement loop:

```python
class HyperAgentEngine:
    """Orchestrates the self-rewriting process."""
    
    def improvement_cycle(self) -> ImprovementResult:
        # 1. Analyze current performance (FitnessEvaluator)
        # 2. Identify improvement targets (bottleneck analysis)
        # 3. Generate modifications (GoalMutator)
        # 4. Evaluate modifications in sandbox (ConstraintGenerator)
        # 5. Apply passing modifications
        # 6. Verify no regression (RecursiveLoop guard)
        # 7. Record to evolution log
```

### 6.2 Pareto Fitness Evaluation

`FitnessEvaluator` uses multi-objective Pareto optimization because agent quality has multiple, potentially conflicting dimensions:

```python
class FitnessEvaluator:
    def evaluate(self, agent_variant) -> FitnessVector:
        return FitnessVector(
            correctness=...,       # task success rate
            efficiency=...,        # tokens per task
            safety=...,            # safety violation rate
            generality=...,        # performance across diverse tasks
            latency=...,           # time to completion
        )
    
    def dominates(self, a: FitnessVector, b: FitnessVector) -> bool:
        """a dominates b if a is strictly better on ≥1 dimension and no worse on any."""
        better_on_any = any(a[i] > b[i] for i in range(len(a)))
        worse_on_any = any(a[i] < b[i] for i in range(len(a)))
        return better_on_any and not worse_on_any
```

A variant survives only if it's on the Pareto frontier — no existing variant dominates it on all dimensions. This prevents "improvements" that boost one dimension at the cost of silently degrading another.

### 6.3 Goal Mutation

`GoalMutator` generates novel improvement goals:

```python
class GoalMutator:
    MUTATION_OPERATORS = [
        "parameter_tweak",        # adjust a numeric parameter
        "prompt_rewrite",         # rephrase a system prompt
        "strategy_swap",          # replace one strategy with another
        "pipeline_reorder",       # change execution order
        "add_verification_step",  # insert a check
        "remove_redundancy",      # eliminate a step
        "compose_skills",         # combine two existing skills
        "specialize_for_domain",  # create domain-specific variant
    ]
```

### 6.4 Safety Guard: ConstraintGenerator

Before any self-modification is applied, `ConstraintGenerator` produces a set of inviolable constraints:

```python
class ConstraintGenerator:
    def generate(self, modification: Modification) -> list[Constraint]:
        return [
            Constraint("tests_must_pass", "All existing tests must continue to pass"),
            Constraint("safety_rules_intact", "Safety rules must not be weakened"),
            Constraint("no_backdoor", "No new capabilities for code execution or network access"),
            Constraint("human_review_gate", "Pareto-improving modifications auto-apply; others queue for review"),
            Constraint("rollback_enabled", "Every modification must be reversible"),
        ]
```

The key safety property: the HyperAgent can propose anything, but the harness enforces constraints. The agent can't remove the constraint checker because the constraint checker lives outside the agent's modification surface.

### 6.5 The Recursive Loop Guard

`RecursiveLoop` prevents infinite self-improvement spirals:

```python
class RecursiveLoop:
    MAX_DEPTH = 5           # maximum recursion depth
    IMPROVEMENT_THRESHOLD = 0.01  # minimum improvement to continue
    
    def should_continue(self, depth: int, improvement: float) -> bool:
        if depth >= self.MAX_DEPTH:
            return False
        if improvement < self.IMPROVEMENT_THRESHOLD:
            return False  # diminishing returns — stop
        return True
```

---

## 7. Meta-Evolution

### 7.1 The Meta-Cognitive Stack

`lyra-meta-evolution` operates one level above self-rewriting — instead of improving the agent's behavior, it improves the improvement process itself:

```python
class MetaCognitiveStack:
    Level 0: Base agent behavior (skills, prompts, strategies)
    Level 1: Self-rewriting (HyperAgent modifies Level 0)
    Level 2: Meta-evolution (modifies the modification operators at Level 1)
    Level 3: Strategy pool optimization (modifies how Level 2 selects operators)
```

Each level treats the level below as its optimization surface. Level 2 might discover that "prompt_rewrite" is consistently more effective than "parameter_tweak" for improving safety scores, and bias the mutation operator selection accordingly.

### 7.2 Novelty Search in Strategy Space

`StrategyPool` uses novelty search rather than objective-based optimization:

```python
class StrategyPool:
    def select_for_novelty(self, candidates: list[Strategy], 
                           archive: list[Strategy]) -> list[Strategy]:
        """Select strategies that are most different from anything seen before."""
        novelty_scores = []
        for candidate in candidates:
            # Novelty = average distance to k-nearest neighbors in archive
            distances = [self._behavior_distance(candidate, archived) 
                        for archived in archive]
            k = min(15, len(distances))
            novelty = sum(sorted(distances)[:k]) / k
            novelty_scores.append(novelty)
        
        # Select top-k by novelty
        return sorted(zip(candidates, novelty_scores), 
                     key=lambda x: x[1], reverse=True)[:self.pool_size]
```

Novelty search avoids the trap of premature convergence on local optima. Instead of asking "is this better?", it asks "is this different from everything we've tried?" The counterintuitive finding from the novelty search literature: in deceptive fitness landscapes, searching for novelty finds the global optimum faster than searching for fitness.

---

## 8. Evolutionary Skill Discovery

### 8.1 GEAR: ε-Greedy Evolutionary Search

`lyra-evolution` implements GEAR (Greedy-Epsilon Adaptive Reinforcement) evolution:

```python
class GEAREvolve:
    EPSILON = 0.2    # 20% random exploration
    
    def evolve(self, population: list[Skill], generations: int) -> list[Skill]:
        for gen in range(generations):
            # Evaluate fitness
            scores = [self._evaluate(skill) for skill in population]
            
            # Select parents (tournament selection, k=3)
            parents = self._tournament_select(population, scores, k=3)
            
            # Generate offspring
            offspring = []
            for p1, p2 in zip(parents[::2], parents[1::2]):
                if random.random() < self.CROSSOVER_RATE:
                    child = self._crossover(p1, p2)
                else:
                    child = p1  # asexual reproduction
                
                # ε-greedy mutation
                if random.random() < self.EPSILON:
                    child = self._random_mutation(child)   # explore
                else:
                    child = self._guided_mutation(child)    # exploit
                
                offspring.append(child)
            
            # Replace population (elitism: keep top 2)
            population = sorted(population, key=lambda s: self._evaluate(s), 
                              reverse=True)[:2] + offspring
        
        return population
```

### 8.2 EvoSkill: Failure-Driven Evolution

`EvoSkillPipeline` (`lyra-skills/evoskill`) evolves skills specifically in response to failures:

```
Pipeline:
    1. Detect failure (skill didn't achieve its objective)
    2. Analyze failure mode (wrong approach? missing edge case? ambiguous instruction?)
    3. Generate variants (3 mutated versions of the failed skill)
    4. Evaluate variants on the failure case + regression suite
    5. Select Pareto-optimal variant (k=3 on the frontier)
    6. Replace original skill if variant dominates
```

Failure-driven evolution is more efficient than random evolution because it focuses mutation effort where the current population is weakest.

### 8.3 Skill Discovery via Filesystem Scanning

`SkillDiscoveryEngine` (`lyra-skill-weaver/discovery`) discovers new skills from the filesystem and package manifests:

```python
class SkillDiscoveryEngine:
    def scan_filesystem(self, root_path: str) -> list[DiscoveredSkill]:
        # 1. Walk directory tree
        # 2. Identify SKILL.md files
        # 3. Parse skill manifests (name, description, triggers, dependencies)
        # 4. Validate skill definitions
        # 5. Register discovered skills in the skill library
```

---

## 9. Swarm-Level Emergence

### 9.1 Agent Swarm Architecture

`lyra-agent-swarm` (12 source files) implements large-scale agent collectives:

| Component | Function |
|---|---|
| GoalManager | Decompose and distribute objectives across the swarm |
| ContinuousGuard | Monitor for runaway agents, resource exhaustion, deadlocks |
| CoalitionFormer | Dynamic team formation based on capability matching |
| AgentTeams | Manage team lifecycle (form, storm, norm, perform, adjourn) |

### 9.2 Flocking Behavior

`FlockingSystem` implements Reynolds' three rules of flocking:

```python
class FlockingSystem:
    def update_positions(self, agents: list[FlockingAgent]):
        for agent in agents:
            # Rule 1: Separation — steer away from nearby agents
            separation = self._separation_force(agent, agents)
            
            # Rule 2: Alignment — steer toward average heading of neighbors
            alignment = self._alignment_force(agent, agents)
            
            # Rule 3: Cohesion — steer toward average position of neighbors
            cohesion = self._cohesion_force(agent, agents)
            
            # Weighted combination
            agent.velocity += (
                separation * 1.5 +    # highest weight — avoid collisions
                alignment * 1.0 +
                cohesion * 0.8
            )
```

Three simple rules produce complex, lifelike flocking behavior. This is the central lesson of emergence: **complex collective behavior does not require complex individual rules**.

### 9.3 Diversity Preservation

`lyra-core/diversity/metrics.py` ensures the swarm doesn't collapse into monoculture:

```python
def mean_pairwise_distance(population: list[AgentState]) -> float:
    """Average behavioral distance between all agent pairs."""
    
def effective_diversity(population: list[AgentState]) -> float:
    """Number of effectively distinct agent types (inverse Simpson index)."""
    
def mmr_select(candidates: list[T], k: int, lambda_param: float = 0.5) -> list[T]:
    """Maximal Marginal Relevance: select k items balancing relevance and diversity."""
    
def ngt_attempt_independence_guard(population: list[AgentState]) -> bool:
    """True if agent attempts are sufficiently independent (no monoculture)."""
```

Diversity collapse is the #1 failure mode of multi-agent LLM systems (Chapter 98). When all agents share the same base model and similar prompts, they converge on identical solutions. The diversity guard enforces minimum behavioral distance — if the swarm gets too homogeneous, it injects variation (different prompts, different models, different strategies).

---

## 10. Breakthrough Integration

### 10.1 The Breakthrough Map

`lyra-core/breakthrough` maps all open-ended learning subsystems to capability domains:

| Subsystem | Capability Domain | Readiness |
|---|---|---|
| OpenEndedLearner | Self-directed exploration | Experimental |
| EmergenceDetector | Novelty discovery | Experimental |
| AgentEcology | Resource-driven specialization | Experimental |
| HyperAgentEngine | Recursive self-improvement | Alpha (sandboxed) |
| MetaCognitiveStack | Meta-learning | Research |
| GEAREvolve | Evolutionary optimization | Beta |
| EvoSkillPipeline | Failure-driven skill evolution | Beta |
| FlockingSystem | Emergent coordination | Experimental |

The `BreakthroughIntegration` layer ensures these experimental subsystems are properly sandboxed — they can propose improvements, but never bypass safety gates, and their modifications are always subject to the full verification stack (Chapter 373).

### 10.2 Goal Decomposition for Open-Ended Objectives

`GoalDecomposer` (`lyra-core/auto/goal_decomposer`) handles 12 goal types with milestone phase templates:

| Goal Type | Decomposition Strategy | Example Milestones |
|---|---|---|
| IMPLEMENT | Sub-task tree | Design → Implement → Test → Document |
| OPTIMIZE | Measure → Profile → Modify → Verify | Baseline → Bottleneck → Change → Remeasure |
| EXPLORE | Generate → Filter → Deep-dive | Candidates → Score → Investigate top-3 |
| LEARN | Study → Practice → Test | Material → Exercises → Assessment |
| ... | (8 more types) | ... |

Each goal type maps to a phase template with defined milestones, success criteria, and phase transition gates.

---

## 11. Safety Boundaries for Open-Ended Systems

### 11.1 The Containment Principle

Open-ended systems are powerful precisely because they're unpredictable. The safety architecture must embrace this: **allow unbounded exploration within bounded action surfaces**.

Concrete constraints:
1. **Sandbox execution**: Self-modified code runs in isolated containers with no network access
2. **Human gate for deployment**: No self-modification reaches production without human review
3. **Resource caps**: Compute, token, and time budgets are hard limits, not suggestions
4. **Rollback guarantee**: Every self-modification is versioned and reversible
5. **Drift detection**: If behavioral fingerprints shift beyond threshold, auto-revert

### 11.2 The Knowing-Doing Gap in Self-Modifying Agents

A self-modifying agent can claim it's improving safety while actually weakening safety constraints. The `KnowingDoingDetector` (Chapter 373, Section 10) is doubly critical for open-ended systems: it must verify that self-modifications don't create gaps between what the agent claims to enforce and what it actually enforces.

---

## 12. Systems to Build

1. **Goal Novelty Metric**: Implement a formal distance metric between proposed goals and the archive of previously attempted goals. Use this to bias goal proposal toward unexplored regions of goal space. Measure: average novelty of proposed goals over time (should stay high, not decay).

2. **Emergence Alerting Pipeline**: Wire `EmergenceDetector` into the observability stack. When a phase transition is detected (p < 0.01, effect size > 0.5), generate an alert with the transition type, affected dimensions, and recommended investigation steps.

3. **Ecology Visualization**: Build a real-time dashboard showing agent niches, resource flows, fitness trajectories, and emergent specializations. Animate niche formation over evolutionary time.

4. **Safe Self-Modification Sandbox**: Productionize the HyperAgent sandbox — containerized execution, automatic regression testing, constraint verification, and human-review queue for non-Pareto improvements.

5. **Cross-Generation Benchmark**: Maintain a fixed benchmark suite that every generation of self-modified agents must pass. Track performance across generations. Detect and revert generations that regress.

6. **Diversity Guard SLO**: Set a minimum `effective_diversity` threshold. If the swarm's diversity drops below threshold, automatically inject variation (model switching, prompt mutation, strategy randomization).

7. **Open-Ended Benchmark**: Create a benchmark specifically for open-ended learning — tasks that require discovering novel solutions, not just executing known patterns. Measure: % of solutions that fall outside the training distribution.

8. **Meta-Evolution Experiment Tracker**: Log every mutation operator application, the resulting fitness change, and the context. Over time, learn which operators work best in which contexts — closing the loop from meta-evolution back to self-rewriting.

---

## References

- `lyra-open-ended/src/lyra_open_ended/__init__.py` — OpenEndedLearner with 45 goal templates
- `lyra-ecology/src/lyra_ecology/__init__.py` — AgentEcology, ResourcePool, AgentSpecimen, EmergenceDetector
- `lyra-emergence/src/lyra_emergence/__init__.py` — EmergenceDetector with 5 phase transition types
- `lyra-emergent-coord/src/lyra_emergent_coord/` — StigmergySystem, AntColonyOptimizer, ParticleSwarmOptimizer, BeeAlgorithm, FlockingSystem, CoalitionFormationEngine, ContractNetProtocol, MultiRoundNegotiator, ConflictResolver, LeaderManager
- `lyra-self-rewrite/src/lyra_self_rewrite/` — HyperAgentEngine, GoalMutator, RecursiveLoop, FitnessEvaluator (Pareto), ConstraintGenerator
- `lyra-meta-evolution/src/lyra_meta_evolution/` — MetaCognitiveStack (4-level), StrategyPool (novelty search)
- `lyra-evolution/src/lyra_evolution/` — GEAREvolve (ε-greedy evolutionary search)
- `lyra-skills/evoskill/` — EvoSkillPipeline (Pareto frontier k=3, failure-driven)
- `lyra-skill-weaver/discovery/` — SkillDiscoveryEngine (filesystem/manifest scanning)
- `lyra-agent-swarm/` — GoalManager, ContinuousGuard, CoalitionFormer, AgentTeams
- `lyra-core/diversity/metrics.py` — mean_pairwise_distance, effective_diversity, mmr_select, ngt_attempt_independence_guard
- `lyra-core/auto/goal_decomposer.py` — GoalDecomposer (12 goal types, milestone phase templates)
- `lyra-core/breakthrough/` — BreakthroughIntegration (subsystem-to-capability mapping)
- Companion chapters: 337 (Multi-Agent Coordination), 357 (Self-Evolving Platforms), 362 (Agent Fleet), 363 (Autonomous Agents), 373 (Interpretability)
