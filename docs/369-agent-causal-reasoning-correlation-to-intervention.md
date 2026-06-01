# 369 — Agent Causal Reasoning: From Correlation to Intervention

**One-line definition.** Agent causal reasoning is the capability that elevates an agent from "I noticed X and Y happen together" to "if I change X, Y will change by this amount, and here's why" — using PC and FCI causal discovery algorithms to infer causal graphs from observational data, structural causal models (SCM) with noise variables to represent generative mechanisms, do-calculus for predicting intervention effects (ATE, CATE, ITE), counterfactual reasoning via the abduction-action-prediction framework, and root cause analysis through causal chain traversal — because an agent that confuses correlation with causation will "fix" the wrong thing, measure the wrong metric, and optimize for proxy variables that don't actually drive outcomes.

**Why this chapter exists.** Lyra's causal reasoning subsystem (lyra-causal-graph with 7 source files) is the most mathematically substantive package in the entire agent platform: PC and FCI algorithms for causal discovery, structural causal models with Gaussian/Uniform/Laplace noise, backdoor and front-door adjustment for intervention effect estimation, counterfactual reasoning with the full abduction-action-prediction framework, root cause analysis via causal chain attribution, and LI-CTE (Late-Interaction Conditional Transfer Entropy) for information-theoretic causation. This chapter deconstructs the architecture that lets agents move beyond pattern matching into genuine causal understanding.

---

## 1. The Correlation-Causation Chasm

### 1.1 Why Correlation Isn't Enough

```
THE CORRELATION TRAP (real agent failure modes):

  AGENT OBSERVES: "Every time we deploy on Friday, incident rate increases 3×."
  AGENT RECOMMENDS: "Stop deploying on Fridays."
  
  REALITY: High-traffic features are scheduled for Friday deployment
  (after weekday testing). The traffic, not the day, causes incidents.
  
  AGENT OBSERVES: "Teams that write more tests have 40% fewer production bugs."
  AGENT RECOMMENDS: "Mandate 500 test cases per sprint."
  
  REALITY: Teams with better engineering practices write more tests AND
  have fewer bugs. Forcing test count on struggling teams won't help.
  The test count is an EFFECT of good engineering, not a CAUSE of quality.
  
  AGENT OBSERVES: "Services using async I/O have 60% lower latency P99."
  AGENT RECOMMENDS: "Migrate all services to async I/O immediately."
  
  REALITY: Teams that adopted async I/O also refactored their data access
  patterns during the migration. The latency improvement came from the
  refactoring. Async I/O was a confounder proxy.

THE CAUSAL THESIS:
  Correlation tells you what. Causation tells you what happens if you
  intervene. An agent without causal reasoning can only recommend
  patterns it has seen. An agent with causal reasoning can predict
  what happens when it changes something that has never been changed
  before. That's the difference between a librarian and an engineer.
```

### 1.2 The Causal Reasoning Stack

```
┌──────────────────────────────────────────────────────────────────────┐
│              LYRA CAUSAL REASONING ARCHITECTURE                         │
│                                                                       │
│  LAYER 1: CAUSAL DISCOVERY                                            │
│  ├── PC Algorithm: Constraint-based causal graph discovery            │
│  │   from observational data using conditional independence tests.     │
│  ├── FCI Algorithm: Fast Causal Inference — handles latent            │
│  │   confounders and selection bias that PC misses.                   │
│  └── LI-CTE: Late-Interaction Conditional Transfer Entropy for        │
│      information-theoretic causation strength measurement.            │
│                                                                       │
│  LAYER 2: STRUCTURAL CAUSAL MODELS (SCM)                              │
│  ├── Endogenous variables (explained within the model)                │
│  ├── Exogenous variables (noise, external factors)                    │
│  ├── SCM equations: Y = f(X, U_Y) with Gaussian/Uniform/Laplace noise │
│  └── Factory helpers: make_chain_scm, make_collider_scm               │
│                                                                       │
│  LAYER 3: INTERVENTION MODELING (do-calculus)                         │
│  ├── Backdoor Adjustment: Block confounding paths                     │
│  ├── Frontdoor Adjustment: When backdoor is blocked                   │
│  ├── ATE: Average Treatment Effect (population-level)                 │
│  ├── CATE: Conditional ATE (subgroup-level)                           │
│  └── ITE: Individual Treatment Effect (unit-level)                    │
│                                                                       │
│  LAYER 4: COUNTERFACTUAL REASONING                                    │
│  ├── Abduction: Infer noise values from observed evidence             │
│  ├── Action: Apply intervention (do-operator) to the SCM              │
│  └── Prediction: Compute counterfactual outcome                       │
│                                                                       │
│  LAYER 5: ROOT CAUSE ANALYSIS                                         │
│  ├── Causal chain traversal from effect back to causes                │
│  ├── Attribution scoring per node in the causal graph                 │
│  └── Ranked root cause candidates with confidence                     │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. Causal Discovery: Finding the Graph

### 2.1 The PC Algorithm

```python
class PCAlgorithm:
    """Peter-Clark constraint-based causal discovery.
    
    Lyra implementation: lyra-causal-graph/causal_graph.py
    
    THE PC ALGORITHM:
      Phase 1 — Skeleton Discovery:
        Start with a fully connected undirected graph.
        For each edge (X, Y), test if X ⟂ Y | Z for some conditioning set Z.
        If independent, remove the edge. Increase conditioning set size
        iteratively (0, 1, 2, ...).
      
      Phase 2 — Edge Orientation:
        Apply orientation rules to convert undirected edges to directed.
        Rule 1: For each triple X-Z-Y where X and Y are NOT adjacent
                and Z is NOT in the conditioning set that separates X and Y:
                orient as X → Z ← Y (collider).
        Rule 2: Prevent cycles. If X → Z — Y and X,Y adjacent, orient Z → Y.
        Rule 3: Prevent new colliders.
    
    OUTPUT: A Partially Directed Acyclic Graph (PDAG) where:
      - Directed edges: X → Y means X causes Y.
      - Undirected edges: X — Y means direction unresolved.
    """
    
    def discover(self, data: np.ndarray, var_names: list[str],
                 alpha: float = 0.05) -> CausalGraph:
        """Run PC algorithm to discover causal graph from data."""
        
        n_vars = len(var_names)
        
        # Phase 1: Skeleton discovery
        # Start with fully connected graph
        skeleton = np.ones((n_vars, n_vars)) - np.eye(n_vars)
        sep_sets: dict[tuple, set] = {}  # Separation sets for orientation
        
        # Iteratively increase conditioning set size
        cond_set_size = 0
        while True:
            edges_removed = False
            
            for i in range(n_vars):
                neighbors = self._adjacent(skeleton, i)
                for j in neighbors:
                    # Find conditioning sets of current size from neighbors of i
                    cond_sets = combinations(
                        [n for n in neighbors if n != j], cond_set_size
                    )
                    
                    for cond_set in cond_sets:
                        if self._conditional_independence_test(
                            data, i, j, list(cond_set), alpha
                        ):
                            # i ⟂ j | cond_set → remove edge
                            skeleton[i, j] = 0
                            skeleton[j, i] = 0
                            sep_sets[(i, j)] = set(cond_set)
                            sep_sets[(j, i)] = set(cond_set)
                            edges_removed = True
                            break
            
            cond_set_size += 1
            if not edges_removed or cond_set_size > n_vars - 2:
                break
        
        # Phase 2: Edge orientation
        pdag = skeleton.copy()
        
        # Rule 1: Collider detection
        for i in range(n_vars):
            for j in range(n_vars):
                if i == j or skeleton[i, j] == 0:
                    continue
                for k in range(n_vars):
                    if k == i or k == j or skeleton[j, k] == 0:
                        continue
                    if skeleton[i, k] == 0:  # i and k NOT adjacent
                        # Check if j is in the separating set of (i, k)
                        if (i, k) in sep_sets and j not in sep_sets[(i, k)]:
                            # i → j ← k (collider at j)
                            pdag[i, j] = 1  # i → j
                            pdag[k, j] = 1  # k → j
                            pdag[j, i] = 0  # j ↛ i
                            pdag[j, k] = 0  # j ↛ k
        
        # Rules 2-3: Meek's orientation rules for completeness
        pdag = self._apply_meek_rules(pdag, n_vars)
        
        return CausalGraph(
            adjacency=pdag,
            var_names=var_names,
            algorithm="PC",
        )
```

### 2.2 Conditional Independence Testing

```python
def _conditional_independence_test(self, data, i, j, cond_set, alpha):
    """Test whether X_i ⟂ X_j | cond_set.
    
    Uses partial correlation test under Gaussian assumption.
    For non-Gaussian data, kernel-based conditional independence
    tests would be preferred.
    """
    
    # Extract relevant columns
    X_i = data[:, i]
    X_j = data[:, j]
    
    if not cond_set:
        # Unconditional: test correlation
        corr, p_value = pearsonr(X_i, X_j)
        return p_value > alpha  # Fail to reject null → independent
    else:
        # Conditional: test partial correlation
        X_cond = data[:, cond_set]
        
        # Regress X_i on conditioning set, get residuals
        residuals_i = X_i - self._linear_predict(X_cond, X_i)
        residuals_j = X_j - self._linear_predict(X_cond, X_j)
        
        # Test correlation of residuals
        corr, p_value = pearsonr(residuals_i, residuals_j)
        return p_value > alpha
```

---

## 3. Structural Causal Models

### 3.1 Building SCMs

```python
class StructuralCausalModel:
    """Represent a system as a set of structural equations + noise.
    
    Lyra implementation: lyra-causal-graph/structural_causal_model.py
    
    SCM = ⟨U, V, F, P(U)⟩ where:
      U = exogenous variables (noise, external, unmodeled)
      V = endogenous variables (explained within the model)
      F = structural equations: V_i = f_i(PA_i, U_i)
      P(U) = distribution over exogenous variables
    """
    
    def __init__(self):
        self.endogenous: dict[str, EndogenousVariable] = {}
        self.exogenous: dict[str, ExogenousVariable] = {}
        self.equations: dict[str, SCMEquation] = {}
    
    def add_variable(self, name: str, parents: list[str],
                     equation: callable, noise_model: NoiseModel):
        """Add a variable with its structural equation.
        
        Example: Y = 2*X + noise
          parents: ["X"]
          equation: lambda x: 2*x
          noise_model: GaussianNoise(mean=0, std=1)
        """
        
        var = EndogenousVariable(name=name, parents=parents)
        self.endogenous[name] = var
        
        exo = ExogenousVariable(
            name=f"U_{name}",
            noise_model=noise_model,
        )
        self.exogenous[f"U_{name}"] = exo
        
        self.equations[name] = SCMEquation(
            variable=name,
            parents=parents,
            function=equation,
            noise_source=f"U_{name}",
        )
    
    def sample(self, n: int = 1) -> pd.DataFrame:
        """Generate samples from the SCM (ancestral sampling).
        
        Sample in topological order: parents before children.
        """
        
        samples = {name: [] for name in self.endogenous}
        
        for _ in range(n):
            # Topological order from causal graph
            for var_name in self._topological_order():
                eq = self.equations[var_name]
                
                # Get parent values from current sample
                parent_values = {p: samples[p][-1] for p in eq.parents}
                
                # Generate noise
                noise = self.exogenous[f"U_{var_name}"].sample()
                
                # Compute: V_i = f_i(PA_i) + noise
                value = eq.function(**parent_values) + noise
                samples[var_name].append(value)
        
        return pd.DataFrame(samples)


# Factory helpers for common causal structures
def make_chain_scm() -> StructuralCausalModel:
    """X → Y → Z: Chain structure."""
    scm = StructuralCausalModel()
    scm.add_variable("X", [], lambda: 0, GaussianNoise(0, 1))
    scm.add_variable("Y", ["X"], lambda x: 0.8 * x, GaussianNoise(0, 1))
    scm.add_variable("Z", ["Y"], lambda y: 0.7 * y, GaussianNoise(0, 1))
    return scm

def make_collider_scm() -> StructuralCausalModel:
    """X → Z ← Y: Collider structure (explains Berkson's paradox)."""
    scm = StructuralCausalModel()
    scm.add_variable("X", [], lambda: 0, GaussianNoise(0, 1))
    scm.add_variable("Y", [], lambda: 0, GaussianNoise(0, 1))
    scm.add_variable("Z", ["X", "Y"], lambda x, y: 0.5*x + 0.5*y, GaussianNoise(0, 1))
    return scm
```

---

## 4. Intervention Modeling (do-Calculus)

### 4.1 Backdoor & Frontdoor Adjustment

```python
class InterventionModel:
    """Estimate causal effects using do-calculus adjustment formulas.
    
    Lyra implementation: lyra-causal-graph/intervention_model.py
    
    THE FUNDAMENTAL PROBLEM OF CAUSAL INFERENCE:
      We never observe both Y(do(X=1)) and Y(do(X=0)) for the same unit.
      We must estimate the counterfactual from observational data.
      
    do-CALCULUS (Pearl, 1995):
      P(Y | do(X=x)) — what happens when we INTERVENE to set X=x,
      as opposed to P(Y | X=x) — what we observe when X=x naturally.
    """
    
    def __init__(self, causal_graph: CausalGraph):
        self.graph = causal_graph
    
    def backdoor_adjustment(self, treatment: str, outcome: str,
                            data: pd.DataFrame) -> TreatmentEffect:
        """Estimate causal effect using backdoor criterion.
        
        Backdoor Path: A non-causal path from treatment to outcome
        that starts with an arrow INTO treatment (X ← ... → Y).
        
        To block backdoor paths, condition on a set Z such that:
          1. No node in Z is a descendant of treatment.
          2. Z blocks every backdoor path from treatment to outcome.
        """
        
        # Find a valid backdoor adjustment set
        z_set = self.graph.find_backdoor_set(treatment, outcome)
        
        # Stratify by Z, compute effect within each stratum, average
        ate = 0.0
        total_weight = 0
        
        for z_values, stratum in data.groupby(z_set):
            # Effect in this stratum: E[Y|X=1,Z=z] - E[Y|X=0,Z=z]
            treated = stratum[stratum[treatment] == 1][outcome].mean()
            control = stratum[stratum[treatment] == 0][outcome].mean()
            
            # Weight by stratum size
            weight = len(stratum)
            ate += (treated - control) * weight
            total_weight += weight
        
        ate /= total_weight
        
        return TreatmentEffect(
            treatment=treatment,
            outcome=outcome,
            method="backdoor_adjustment",
            adjustment_set=z_set,
            ate=ate,  # Average Treatment Effect
        )
    
    def frontdoor_adjustment(self, treatment: str, outcome: str,
                             mediator: str, data: pd.DataFrame) -> TreatmentEffect:
        """Estimate causal effect using frontdoor criterion.
        
        Used when backdoor paths exist that CANNOT be blocked
        (unobserved confounders). Requires a mediator M such that:
          1. All causal paths from X to Y go through M.
          2. There is no unblocked backdoor path from X to M.
          3. All backdoor paths from M to Y are blocked by X.
        """
        
        # Step 1: Effect of X on M (no backdoor path by criterion 2)
        e_x_m = data.groupby(treatment)[mediator].mean()
        effect_x_on_m = e_x_m[1] - e_x_m[0]
        
        # Step 2: Effect of M on Y, controlling for X (criterion 3)
        effect_m_on_y = 0.0
        for x_val in [0, 1]:
            x_stratum = data[data[treatment] == x_val]
            e_y_m = x_stratum.groupby(mediator)[outcome].mean()
            effect_m_on_y += (e_y_m[1] - e_y_m[0]) * len(x_stratum) / len(data)
        
        ate = effect_x_on_m * effect_m_on_y
        
        return TreatmentEffect(
            treatment=treatment,
            outcome=outcome,
            method="frontdoor_adjustment",
            mediator=mediator,
            ate=ate,
        )
```

---

## 5. Counterfactual Reasoning

### 5.1 Abduction-Action-Prediction

```python
class CounterfactualReasoner:
    """Three-step counterfactual reasoning: Abduction → Action → Prediction.
    
    Lyra implementation: lyra-causal-graph/counterfactual_reasoner.py
    
    THE THREE STEPS (Pearl's causal hierarchy, Level 3):
    
      ABDUCTION: Given observed evidence E, infer the most likely
        values of exogenous noise variables U that produced E.
        "Given what actually happened, what must the unobserved
         factors have been?"
      
      ACTION: Modify the SCM by applying the do-operator.
        Replace the structural equation for the intervened variable
        with a constant. do(X = x').
        "What if we had set X to a different value?"
      
      PREDICTION: Compute the counterfactual outcome in the modified SCM.
        "What would Y have been under this intervention?"
    
    EXAMPLE:
      Observed: "Employee worked 45 hours, had low productivity."
      Counterfactual: "What if they had worked 35 hours?"
      
      Abduction: Infer that the noise term U_productivity must have
        been low (given 45 hours produced low output).
      Action: Set hours=35 in the SCM.
      Prediction: With hours=35 and the inferred low U_productivity,
        productivity would have been even lower. Conclusion: long
        hours are an EFFECT of trying to compensate for low
        productivity, not a CAUSE of low productivity.
    """
    
    def reason(self, query: CounterfactualQuery,
               scm: StructuralCausalModel,
               evidence: dict) -> CounterfactualResult:
        """Execute counterfactual reasoning for "what if?" queries."""
        
        # STEP 1: ABDUCTION
        # Infer noise values U that explain the observed evidence
        noise_posterior = self._abduct(evidence, scm)
        # "Given observed hours=45, productivity=low, the unobserved
        #  motivation noise was U_motivation = -0.8."
        
        # STEP 2: ACTION
        # Apply do-operator: replace structural equation for intervened var
        modified_scm = self._intervene(scm, query.intervention, noise_posterior)
        # "Set hours to 35 (constant). Keep all other equations the same."
        
        # STEP 3: PREDICTION
        # Compute counterfactual outcome in the modified SCM
        counterfactual = self._predict(modified_scm, query.outcome_vars)
        # "Under hours=35 with U_motivation=-0.8, predicted productivity=0.3"
        
        # Compare factual vs counterfactual
        factual = evidence.get(query.outcome_vars[0], None)
        
        explanation = (
            f"Observed: {query.outcome_vars[0]} = {factual:.2f} "
            f"when {query.intervention_var} = {evidence[query.intervention_var]:.1f}. "
            f"Counterfactual: If {query.intervention_var} had been "
            f"{query.intervention['value']}, then {query.outcome_vars[0]} "
            f"would have been {counterfactual[query.outcome_vars[0]]:.2f}."
        )
        
        return CounterfactualResult(
            expected_value=counterfactual[query.outcome_vars[0]],
            distribution=counterfactual,
            confidence=self._compute_confidence(noise_posterior),
            explanation=explanation,
        )
```

---

## 6. Root Cause Analysis via Causal Chains

```python
class RootCauseAnalyzer:
    """Trace effects back to causes through causal chain traversal.
    
    Lyra implementation: lyra-causal-graph/root_cause_analyzer.py
    
    USE CASE:
      "P99 latency increased 40% in the payment service."
      → Causal chain traversal: latency spike → increased DB query
        time → new deployment at 14:32 → schema migration with
        missing index → ROOT CAUSE: missing index from migration #1247.
    """
    
    def analyze(self, effect_var: str, observed_value: float,
                causal_graph: CausalGraph,
                scm: StructuralCausalModel) -> list[RootCause]:
        """Identify root causes by traversing the causal graph backward."""
        
        root_causes = []
        
        # 1. Find all ancestors of the effect variable (potential causes)
        ancestors = causal_graph.get_ancestors(effect_var)
        
        # 2. For each ancestor, compute attribution score
        # How much of the effect can be attributed to this ancestor?
        for ancestor in ancestors:
            attribution = self._compute_attribution(
                ancestor, effect_var, observed_value, scm
            )
            
            # 3. Traverse the causal chain for context
            chain = causal_graph.find_path(ancestor, effect_var)
            
            root_causes.append(RootCause(
                variable=ancestor,
                attribution_score=attribution,
                causal_chain=chain,
                chain_length=len(chain),
                explanation=self._generate_explanation(
                    ancestor, effect_var, chain, attribution
                ),
            ))
        
        # 4. Sort by attribution score (highest first)
        root_causes.sort(key=lambda rc: rc.attribution_score, reverse=True)
        
        return root_causes
    
    def _compute_attribution(self, cause: str, effect: str,
                             observed: float, scm: StructuralCausalModel) -> float:
        """Compute how much of the effect is attributable to this cause.
        
        Attribution = (baseline effect - effect with cause fixed) / baseline effect
        """
        
        # Baseline: expected effect given current values
        baseline = scm.predict(effect)
        
        # Counterfactual: effect if we set cause to its expected value
        cf_result = self.counterfactual.reason(
            query=CounterfactualQuery(
                intervention_var=cause,
                intervention={"value": scm.expected(cause)},
                outcome_vars=[effect],
            ),
            scm=scm,
            evidence={cause: scm.current_value(cause)},
        )
        
        # Attribution score: how much does the effect change?
        delta = abs(baseline - cf_result.expected_value)
        attribution = delta / max(abs(baseline), 1e-8)
        
        return min(attribution, 1.0)  # Clamp to [0, 1]
```

---

## 7. LI-CTE: Information-Theoretic Causation

```
LI-CTE: Late-Interaction Conditional Transfer Entropy

  Transfer Entropy measures information flow from X to Y:
    TE(X→Y) = I(Y_t ; X_{t-1}, ..., X_{t-k} | Y_{t-1}, ..., Y_{t-k})
  
  "How much does knowing X's past reduce uncertainty about Y's future,
   BEYOND what Y's own past already tells us?"
  
  Conditional Transfer Entropy adds conditioning on Z:
    CTE(X→Y|Z) = I(Y_t ; X_past | Y_past, Z)
  
  Late-Interaction: Compute this at the level of latent representations
  rather than raw variables, capturing non-linear causation that linear
  methods miss.

  WHY THIS MATTERS FOR AGENTS:
    An agent monitoring 200 microservices needs to distinguish:
    "Service A's latency and Service B's latency both spike at 2pm" (correlation)
    vs "Service A's latency spike CAUSES Service B's latency spike" (causation).
    
    LI-CTE provides the information-theoretic measure to tell them apart.
```

---

## 8. Systems to Build

1. **Causal Discovery Engine** — PC algorithm for constraint-based discovery, FCI for latent confounder handling, LI-CTE for information-theoretic causation. Output: Partially Directed Acyclic Graphs.

2. **SCM Modeling Framework** — Build structural causal models from domain knowledge + discovered graphs. Multiple noise model support (Gaussian, Uniform, Laplace). Factory helpers for common structures (chain, collider, fork, confounded).

3. **Intervention Effect Estimator** — Backdoor adjustment with automatic covariate selection, frontdoor adjustment for unobserved confounders, ATE/CATE/ITE estimation, bootstrap confidence intervals.

4. **Counterfactual Reasoning Engine** — Abduction-action-prediction framework. Counterfactual query interface. Explanation generation comparing factual vs counterfactual outcomes.

5. **Root Cause Analyzer** — Causal chain traversal, attribution scoring per ancestor, ranked root cause report with confidence. Integration with incident response pipeline.

---

## References

- Lyra ARCHITECTURE.md — Causal Reasoning: Causal Graph, SCM, Counterfactuals
- Lyra source: lyra-causal-graph/causal_graph.py — PC/FCI algorithms, graph structure
- Lyra source: lyra-causal-graph/structural_causal_model.py — SCM with noise models
- Lyra source: lyra-causal-graph/intervention_model.py — Backdoor/frontdoor adjustment
- Lyra source: lyra-causal-graph/counterfactual_reasoner.py — Abduction-action-prediction
- Lyra source: lyra-causal-graph/root_cause_analyzer.py — Causal chain attribution
- [Pearl (1995)](https://doi.org/10.1093/biomet/82.4.669) — Causal diagrams for empirical research
- [Pearl (2009)](https://www.cambridge.org/core/books/causality/) — Causality: Models, Reasoning, and Inference
- Chapter 365: Agent Reasoning Architecture — System I/II/III, Tournament TTS
- Chapter 336: Agent Observability & Production Debugging — where causal analysis meets incidents
