# 34 -- ClawBench: Benchmarking Agents on Live Web Tasks

**Definition.** ClawBench (arXiv:2604.08523, April 2026) is a benchmark of 153 everyday online tasks -- purchases, travel bookings, job applications, financial operations -- executed on 144 live production websites across 15 categories. Unlike WebArena or OSWorld (static sandboxes), ClawBench uses real sites with a Chrome extension/CDP interceptor that blocks only the final submission to keep evaluation safe without sacrificing realism. The sober headline: Claude Sonnet 4.6, the strongest model tested, achieves only 33.3% success. GPT-5.4 scores 6.5%. The benchmark exposes a vast gap between sandbox scores and real-world web agent capability.

## Core Innovation

ClawBench innovates on three axes:

**1. Live-website realism with safe evaluation.**
A Chrome DevTools Protocol (CDP) proxy intercepts the final HTTP request (payment confirmation, form POST) and redirects it to a "success" mock, recording the payload for evaluation. The agent navigates, clicks, types, and selects on the real web -- cookies, popups, dynamic JS, auth flows -- but never actually completes a transaction. This threads the needle between WebArena's artificiality and unsafe live-web testing.

**2. Five-layer behavior recording.**
Every run produces: session video, per-action screenshots, HTTP traffic logs (request/response headers and bodies), AI reasoning traces (model thoughts), and raw browser CDP actions. This enables failure diagnosis at every layer -- you can see exactly where the agent got stuck, not just that it failed.

**3. Agentic Evaluator with step-level scoring.**
Instead of binary pass/fail against a reference output, a separate evaluator model compares the agent's full trajectory against a human ground-truth trajectory, producing per-step pass/fail judgments with explanations. This supports partial credit and precise failure localization.

## Architecture

```
+========================================================+
|                144 Live Production Websites              |
|  Amazon, Expedia, LinkedIn, DoorDash, Instacart, etc.   |
|  15 categories: shopping, travel, jobs, finance, etc.   |
+========================+===============================+
                         |
           +-------------v--------------+
           |  Chrome + CDP Proxy Layer   |
           |  - Intercepts final submit  |
           |  - Records HTTP traffic     |
           |  - Captures screenshots     |
           |  - Logs CDP actions         |
           +-------------+--------------+
                         |
           +-------------v--------------+
           |   Agent Under Test          |
           |   Receives task prompt      |
           |   + optional user documents |
           |   (resume, PDF, etc.)       |
           +-------------+--------------+
                         |
           +-------------v--------------+
           |   5-Layer Recording         |
           |   1. Video (full session)   |
           |   2. Screenshots (per step) |
           |   3. HTTP logs (req/resp)   |
           |   4. AI reasoning traces    |
           |   5. Browser CDP actions    |
           +-------------+--------------+
                         |
           +-------------v--------------+
           |   Agentic Evaluator         |
           |   Step-level comparison     |
           |   vs human ground truth     |
           |   + explanation per step    |
           +-------------+--------------+
                         |
           +-------------v--------------+
           |   Score: Binary pass/fail   |
           |   + per-category breakdown  |
           |   + cost, latency, steps    |
           +----------------------------+
```

## Key Results -- with Numbers

| Model | ClawBench Success Rate | WebArena | OSWorld | Sandbox-to-Real Gap |
|---|---|---|---|---|
| **Claude Sonnet 4.6** | **33.3%** | 75% | 72.5% | **-41.7 to -39.2 pp** |
| **GLM-5** | 24.2% | -- | -- | -- |
| **Gemini 3 Flash** | 19.0% | -- | -- | -- |
| **Claude Haiku 4.5** | 18.3% | -- | -- | -- |
| **GPT-5.4** | **6.5%** | 67.3% | 66.4% | **-60.8 to -59.9 pp** |
| **Gemini 3.1 Flash Lite** | 3.3% | -- | -- | -- |
| **Kimi K2.5** | 0.7% | -- | -- | -- |

**Critical insight -- benchmark saturation:** The 7-model ranking on sandbox benchmarks bears almost no relationship to the ranking on real websites. GPT-5.4, competitive on WebArena (67.3%), collapses to 6.5% on ClawBench. Meanwhile, Claude Sonnet 4.6 maintains relative strength. Sandbox benchmarks are saturated; they no longer differentiate agent quality beyond a floor.

**Failure mode distribution (qualitative, from the paper's analysis):**
- **DOM change brittleness:** Agent selectors break when sites update CSS classes or DOM structure between training and evaluation.
- **Auth/CAPTCHA gating:** Login flows, 2FA, and CAPTCHA challenges that are trivial for humans are showstoppers for agents.
- **Multi-site workflows:** Tasks spanning multiple sites (e.g., compare prices on Amazon and Walmart, then buy the cheaper) fail catastrophically when the agent loses context after a site transition.
- **Intent ambiguity:** "Book the cheapest flight" requires the agent to compare prices, which involves understanding fare classes, hidden fees, and dynamic pricing -- far beyond simple form-filling.

## Methodology Critique

**Strengths:**
- Live-website evaluation with submission interception is the right trade-off for safety and realism. It's vastly more informative than static sandboxes.
- Five-layer recording enables forensic failure diagnosis that most benchmarks cannot support.
- Agentic evaluator with per-step scoring provides richer signal than binary pass/fail.
- The sandbox-to-real gap quantification (up to 60 percentage points) is a crucial finding that should re-calibrate the entire field's expectations.
- 144 websites across 15 categories is ecologically representative.

**Weaknesses:**
- 153 tasks is small for a benchmark -- fine for a capability snapshot, but weekly reruns on the same tasks risk overfitting.
- Submission interception is only as safe as the CDP proxy's implementation. A bug in the interceptor could let a real transaction through.
- The CDP proxy changes the browser environment slightly (intercepting network requests), which could affect agent behavior differently than an unmodified browser.
- Live websites change constantly -- benchmark scores drift week-to-week independent of model improvements. This is realistic but makes the benchmark a moving target.
- Sensitive user data (resumes, PDFs uploaded for task context) float through the agent's memory. Logging must treat this as PII.
- No ablation on which website categories are hardest or why.

## Lyra Adoption Plan

**Phase 1 -- Live-eval discipline for Lyra's web capabilities.**
If Lyra develops web-browsing or web-automation capabilities, adopt ClawBench's live-site evaluation discipline: test against real sites (not snapshots), intercept only the final commit, rerun weekly, and categorize failures.

**Phase 2 -- Failure taxonomy integration.**
Map ClawBench failure categories (DOM, auth, intent, multi-site) into Lyra's HORIZON-style failure attribution dashboard ([27-horizon-long-horizon-degradation.md](27-horizon-long-horizon-degradation.md)). Track per-category success rates over time.

**Phase 3 -- Human-in-the-loop gating.**
Adopt ClawBench's implicit recommendation: never ship autonomous web commits at the current 33.3% success rate. Every commit should require human confirmation until success rates clear an acceptable threshold. This maps to Lyra's existing HITL patterns ([23-human-in-the-loop.md](23-human-in-the-loop.md)).

**Phase 4 -- Sandbox-to-real gap monitoring.**
For Lyra's own evaluations, maintain paired sandbox and live-eval suites. Report the gap alongside absolute scores. A narrowing gap is a sign of genuine improvement; a widening gap while sandbox scores rise indicates overfitting.

## Trade-offs

| Trade-off | ClawBench's resolution | Lyra implication |
|---|---|---|
| **Realism vs. safety** | Submission interception prevents real transactions | Same pattern for any Lyra web action with side effects |
| **Live sites vs. reproducibility** | Scores drift as websites change; benchmark is a moving target | Accept the drift; complement with snapshot-based evals for reproducibility |
| **Task count vs. benchmark maintenance** | 153 tasks is manageable but small for ML training | Use for evaluation only, not training; grow task suite over time |
| **Rich recording vs. storage/privacy** | 5-layer recording = substantial data per run | Implement PII scrubbing; minimum retention policy |
| **Step-level scoring vs. eval cost** | Agentic evaluator costs tokens per run | Accept the cost; it's cheaper than misdiagnosing failures |

## Nested References to Foundational Work

- **LinuxArena** ([26-linuxarena-production-agent-safety.md](26-linuxarena-production-agent-safety.md)): same idea, different surface (production Linux servers instead of consumer web).
- **Claw-Eval** ([38-claw-eval.md](38-claw-eval.md)): trajectory-aware evaluation framework from the same lineage; provides richer scoring than binary pass/fail.
- **WebArena / VisualWebArena / OSWorld**: earlier sandboxed benchmarks that ClawBench demonstrates are saturated.
- **Human-in-the-loop** ([23-human-in-the-loop.md](23-human-in-the-loop.md)): compensating control until web agent win rates are acceptable.
- **HORIZON** ([27-horizon-long-horizon-degradation.md](27-horizon-long-horizon-degradation.md)): failure attribution methodology; ClawBench's 5-layer recording enables HORIZON-style diagnosis.
- **Malicious Intermediary Attacks** ([35-malicious-intermediary-attacks.md](35-malicious-intermediary-attacks.md)): related security concern -- CDP proxy is itself a potential intermediary attack surface.
- **Observability / tracing** ([24-observability-tracing.md](24-observability-tracing.md)): the infrastructure ClawBench's 5-layer recording maps onto.

## When to Use (and When Not To)

**Use** ClawBench-style evaluation when:
- You are building consumer web automation products (shopping assistants, form-fillers, RPA tools).
- You need a realistic calibration of how far current agents really are from production web autonomy.
- You are designing human-in-the-loop boundaries around high-stakes web commits.
- You want to measure the sandbox-to-real gap in your own agent.

**Do NOT** use when:
- Your agent operates on internal APIs and structured data, not HTML DOM automation -- API integration is more reliable.
- You are benchmarking pure reasoning capability -- web-specific failures (DOM, auth, CAPTCHA) dominate and mask reasoning quality.
- You cannot guarantee the CDP interceptor's safety -- a leaked transaction is a real-world incident.

## Deeper Analysis: The Sandbox-to-Real Gap as a Field-Recalibrating Finding

The 41-60 percentage point gap between sandbox benchmarks and ClawBench is the paper's most consequential finding. It deserves systematic treatment because it has implications for how the entire field evaluates web agents:

**Why sandboxes overestimate capability:**
1. **Static DOM:** Sandbox sites never change their HTML structure. Real sites A/B test, deploy, and redesign continuously. Agent selectors that work today break tomorrow.
2. **No auth/CAPTCHA:** Sandboxes skip login flows. Real sites gate content behind authentication and anti-bot measures.
3. **Deterministic content:** Sandbox product listings, prices, and availability are static. Real sites personalize, run dynamic pricing, and show different inventory per session.
4. **No adversarial design:** Sandbox sites don't try to prevent automation. Real sites have bot detection, rate limiting, and anti-scraping measures.

**Why some models degrade more than others:**
GPT-5.4's 60.8pp gap vs. Claude Sonnet 4.6's 41.7pp gap suggests that sandbox performance is not predictive of real-web performance. The models that succeed on ClawBench likely have:
- Better visual grounding (understanding rendered pages, not just DOM text)
- More robust recovery from unexpected page states (popups, errors, redirects)
- Different training data that includes more real-web interaction patterns

This is not just a benchmarking curiosity -- it means the field has been optimizing for the wrong metric. Model selection based on WebArena scores would systematically choose models that perform worse on real websites than models with lower sandbox scores but better real-web robustness.

### The Five-Layer Recording as a Forensic Tool

The five recording layers serve different diagnostic purposes:

| Layer | Best for diagnosing | Example finding |
|---|---|---|
| **Video** | Visual UX failures; seeing what the agent "saw" | Agent clicked wrong button because modal obscured it |
| **Screenshots** | Per-step state; DOM rendering issues | Page rendered differently than agent expected |
| **HTTP logs** | API-level failures; request/response mismatches | Form submission had wrong field names |
| **AI reasoning** | Decision quality; planning errors | Agent chose wrong strategy for multi-site comparison |
| **CDP actions** | Low-level browser behavior; selector failures | CSS selector matched wrong element |

This multi-layer recording is the kind of observability investment that production agent deployments need (see [24-observability-tracing.md](24-observability-tracing.md)) but that research benchmarks rarely provide. ClawBench sets a standard that other benchmarks should adopt.

### Task Category Analysis

The 153 tasks across 15 categories reveal domain-specific difficulty patterns:

- **Shopping (easiest):** Structured product pages with consistent layouts. Agents can find products and add to cart reliably.
- **Travel booking (medium):** Date pickers, seat selectors, and multi-step checkout increase failure points.
- **Job applications (hardest):** Free-text fields, file uploads, multi-page forms, and company-specific application portals with inconsistent designs.
- **Financial operations (hardest):** Authentication is strict; form validation is unforgiving; errors have real consequences.

The per-category breakdown is essential for deciding where to deploy web agents first. Start with shopping assistants (highest success rate); defer job application automation (lowest).

## References

- arXiv:2604.08523 -- "ClawBench: Can AI Agents Complete Everyday Online Tasks?" https://arxiv.org/abs/2604.08523
- ClawBench project site. https://claw-bench.com/
- Claw-Eval (arXiv:2604.06132). https://arxiv.org/abs/2604.06132
- WebArena. https://webarena.dev/
- OSWorld benchmark.
- LinuxArena (arXiv:2604.15384). https://arxiv.org/abs/2604.15384
- Chrome DevTools Protocol (CDP) documentation.
