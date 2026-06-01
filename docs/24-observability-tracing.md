# 24 — Observability, Tracing & Cost Attribution

**Definition.** LLM observability is the discipline of making agent behavior visible, measurable, and attributable. It rests on three pillars: **tracing** (end-to-end span trees for every LLM call, tool invocation, and sub-agent run), **metrics** (latency, tokens, cost, error rate, step count, quality scores), and **logs** (the actual prompts, responses, and tool I/O for debugging). Cost attribution assigns those numbers to users, features, and organizations so spend can be budgeted and controlled. The 2024 standard is OpenTelemetry with LLM-specific semantic conventions (OpenLLMetry / OTel GenAI SIG), with Langfuse, Arize Phoenix, and LangSmith as the leading visualization backends.

## Why Agent Observability Is Harder Than Service Observability

Standard microservice observability has a well-understood model: every HTTP request is a trace, every DB query is a span, every error is a log line. The taxonomy is stable.

Agent observability breaks this model in three ways:

1. **LLM calls are nested inside agent loops inside other agent calls.** A single user request might spawn: a planner agent call (2 LLM turns), an executor agent call (5 LLM turns + 8 tool calls), and a verifier agent call (1 LLM turn). Each of those LLM calls has its own token count, latency, cost, and model version. The trace tree is deep and heterogeneous.

2. **Tokens cost money, and cost compounds silently.** A single "summarize this PR" request from a user might trigger 15 LLM calls totaling 45K tokens. Across 1,000 users, that becomes $X/day. Without attribution, you cannot answer: "Which feature costs the most? Which user's usage pattern is anomalous? Where should we optimize?"

3. **Tool calls dominate latency, but LLM traces usually ignore them.** An agent run that takes 45 seconds might spend 8 seconds in LLM generation and 37 seconds waiting for slow tools (a CI pipeline, a database migration, a web scrape). If you only instrument the LLM calls, you miss 82% of the latency. If you don't attribute latency to specific tools, you cannot improve the right thing.

## The 14 Semantic Span Kinds (OTel GenAI Conventions)

The OpenTelemetry GenAI Semantic Conventions Working Group (formed 2024) is defining standardized span kinds for LLM applications. While the full specification is still experimental, the following span taxonomy has emerged from community practice (OpenLLMetry, Langfuse, Arize):

| # | Span Kind | What it captures | Key Attributes |
|---|-----------|-----------------|----------------|
| 1 | `gen_ai.chat` | A single LLM chat completion | `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.provider.name` |
| 2 | `gen_ai.embeddings` | An embedding generation call | `gen_ai.request.model`, token count, embedding dimensions |
| 3 | `gen_ai.tool_call` | A single tool invocation | `tool.name`, `tool.args.size`, `tool.result.size`, duration |
| 4 | `gen_ai.agent.step` | One iteration of an agent loop | `agent.step_number`, `agent.run_id` |
| 5 | `gen_ai.agent.run` | A complete agent execution | `agent.run_id`, `agent.parent_run_id`, `user.id`, `session.id` |
| 6 | `gen_ai.retrieval.query` | A single retrieval operation | `retrieval.source`, `retrieval.k`, `retrieval.query` |
| 7 | `gen_ai.retrieval.rerank` | A reranking step after retrieval | `rerank.model`, input/output document count |
| 8 | `gen_ai.evaluation` | An LLM-as-judge evaluation call | `evaluation.rubric_id`, `evaluation.score` |
| 9 | `gen_ai.guardrail.check` | A guardrail classification | `guardrail.name`, `guardrail.verdict`, `guardrail.latency` |
| 10 | `gen_ai.cache.check` | A prompt cache lookup | `gen_ai.usage.cache_read_input_tokens`, `gen_ai.usage.cache_creation_input_tokens` |
| 11 | `gen_ai.finetuning.step` | A single training step | N/A for inference-time agents |
| 12 | `gen_ai.mcp.call` | An MCP protocol tool invocation | `mcp.server`, `mcp.tool`, `mcp.resource` |
| 13 | `gen_ai.human.approval` | A human-in-the-loop approval event | `approval.outcome`, `approval.duration`, `approver.id` |
| 14 | `gen_ai.compaction` | A context compaction operation | `context.size_before`, `context.size_after`, `compaction.strategy` |

In practice, most agent observability stacks implement a subset of these — typically spans 1-6, 8-10. The full taxonomy is aspirational and evolving.

## Langfuse Architecture

Langfuse (open-source, MIT license) emerged in 2024 as the de facto standard for LLM observability among independent developers and mid-size teams. Its architecture reflects the specific needs of LLM applications:

### Data Model
```
Trace
  └── Observation (abstract)
        ├── Span (general operation: agent step, tool call, retrieval)
        ├── Generation (LLM call with model, tokens, cost, prompt/completion)
        └── Event (point-in-time: user feedback, error, state change)
```

This three-type observation model is Langfuse's core design choice. It recognizes that LLM calls (Generations) carry metadata (tokens, cost, model, cache status) that general operations (Spans) do not, and that point-in-time occurrences (Events) need a different data structure from time-spanning operations.

### OTel-Native Ingestion (SDK v3, 2024)
Langfuse v3 (October 2024) made a strategic move to OTel-native ingestion:
- The Python/JS SDK is a thin wrapper around the official OpenTelemetry client
- Any OTel-instrumented library (HTTP frameworks, DB drivers) automatically appears in Langfuse traces
- A sophisticated mapping layer translates OTel span attributes into Langfuse's native data model
- The OTLP endpoint (`/api/public/otel`) accepts traces from any OTel exporter

### Cost Attribution
Langfuse calculates cost automatically from token usage and model identification. Each Generation span carries:
```json
{
  "gen_ai.usage.input_tokens": 1240,
  "gen_ai.usage.output_tokens": 320,
  "gen_ai.usage.cache_read_input_tokens": 800,
  "gen_ai.usage.cost_usd": 0.0174
}
```

The cost is computed server-side using a maintained price table for ~50 models. Custom model pricing can be configured. The cost per trace is the sum of all Generation spans within it, enabling per-user, per-feature, and per-session cost rollups.

### Evaluation Integration
Langfuse supports attaching scores to traces via `create_score()`. Scores can come from: LLM-as-judge evaluations (chapter 21), user feedback (thumbs up/down), automated checks (test pass/fail, linter), or custom metrics. Scores are first-class queryable attributes, enabling dashboards like "traces where faithfulness score < 3 in the last 24 hours."

## Mermaid Flow: End-to-End Agent Trace

```mermaid
flowchart TD
    subgraph Trace["Agent Run Trace (root span)"]
        S1["gen_ai.agent.step #1"]
        S1 --> L1["gen_ai.chat<br/>claude-sonnet-4<br/>tokens: 1.2k in, 0.3k out<br/>cost: $0.009"]
        L1 --> T1A["gen_ai.tool_call<br/>tool: Grep<br/>pattern: 'TODO'<br/>hits: 28, latency: 220ms"]
        L1 --> T1B["gen_ai.tool_call<br/>tool: Read<br/>file: src/main.ts<br/>latency: 15ms"]

        S1 --> S2["gen_ai.agent.step #2"]
        S2 --> L2["gen_ai.chat<br/>claude-sonnet-4<br/>tokens: 2.1k in, 0.5k out<br/>cost: $0.017"]
        L2 --> T2["gen_ai.tool_call<br/>tool: Edit<br/>file: src/main.ts<br/>latency: 8ms"]

        S2 --> Sub["gen_ai.agent.run<br/>subagent: code-reviewer<br/>parent: main-run"]

        subgraph SubTrace["Sub-agent Trace"]
            SS1["gen_ai.agent.step #1"]
            SS1 --> SL1["gen_ai.chat<br/>claude-haiku-4<br/>tokens: 0.8k in, 0.4k out<br/>cost: $0.002"]
            SL1 --> ST1["gen_ai.tool_call<br/>tool: Grep<br/>pattern: 'any'<br/>hits: 5, latency: 150ms"]
        end

        S2 --> Eval["gen_ai.evaluation<br/>rubric: code-quality-v3<br/>score: 4.2/5"]
    end

    Trace --> Dashboard["Langfuse Dashboard<br/>Total cost: $0.031<br/>Total latency: 3.2s<br/>Steps: 3 (2 main + 1 sub)"]
```

## Concrete Code: OTel Instrumented Agent Loop

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

# Setup: export to Langfuse OTLP endpoint
exporter = OTLPSpanExporter(
    endpoint="https://cloud.langfuse.com/api/public/otel",
    headers={"Authorization": "Basic " + base64_encode(f"{public_key}:{secret_key}")},
)
provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("lyra.agent")

class InstrumentedAgent:
    """Agent loop with full OTel instrumentation."""

    def __init__(self, model, tools, run_id: str, user_id: str,
                 feature: str):
        self.model = model
        self.tools = tools
        self.run_id = run_id
        self.user_id = user_id
        self.feature = feature

    async def run(self, task: str) -> str:
        with tracer.start_as_current_span(
            "gen_ai.agent.run",
            attributes={
                "agent.run_id": self.run_id,
                "user.id": self.user_id,
                "feature.name": self.feature,
                "agent.task": task[:200],  # truncate for span attribute
            },
        ) as run_span:
            step = 0
            trajectory = []

            while step < self.max_steps:
                step += 1
                with tracer.start_as_current_span(
                    "gen_ai.agent.step",
                    attributes={"agent.step": step},
                ) as step_span:
                    # LLM call with token/cost tracking
                    with tracer.start_as_current_span(
                        "gen_ai.chat",
                        attributes={
                            "gen_ai.system": "anthropic",
                            "gen_ai.request.model": self.model.model_name,
                        },
                    ) as llm_span:
                        response = await self.model.chat(
                            system=self.system_prompt,
                            messages=trajectory,
                            tools=self.tools,
                        )
                        llm_span.set_attribute(
                            "gen_ai.usage.input_tokens",
                            response.usage.input_tokens)
                        llm_span.set_attribute(
                            "gen_ai.usage.output_tokens",
                            response.usage.output_tokens)
                        llm_span.set_attribute(
                            "gen_ai.usage.cache_read_input_tokens",
                            response.usage.cache_read_input_tokens)
                        llm_span.set_attribute(
                            "gen_ai.usage.cost_usd",
                            self._compute_cost(response.usage))

                    # Tool calls with per-tool instrumentation
                    for tool_call in response.tool_calls:
                        with tracer.start_as_current_span(
                            f"gen_ai.tool_call.{tool_call.name}",
                            attributes={
                                "tool.name": tool_call.name,
                                "tool.args.size": len(str(tool_call.args)),
                            },
                        ) as tool_span:
                            result = await self.tools.execute(tool_call)
                            tool_span.set_attribute(
                                "tool.result.size",
                                len(str(result)))
                            trajectory.append({
                                "role": "tool",
                                "tool_call_id": tool_call.id,
                                "content": str(result)[:5000],
                            })

                    # Check for termination
                    if response.stop_reason == "end_turn":
                        run_span.set_attribute(
                            "agent.steps_total", step)
                        run_span.set_attribute(
                            "agent.outcome", "completed")
                        return response.content[-1].text

            run_span.set_attribute("agent.outcome", "budget_exhausted")
            return "Agent did not complete within step budget."
```

## Trace Analysis: What to Monitor

### The 5 Key Alerts Every Agent System Needs

1. **Cost spike detection.** Compare today's cost-per-run to the 7-day rolling average. Alert at >3x deviation. Common causes: model change (Haiku → Opus), context window blowup, agent stuck in an infinite refine loop.

2. **Step budget exhaustion rate.** What % of runs hit the max-step limit? If this spikes from 2% to 15%, the agent is struggling with a new class of tasks. Investigate the traces that hit the limit.

3. **Tool error rate by tool.** If the Grep tool's error rate goes from 0.1% to 5%, something changed — regex syntax, filesystem permissions, rate limiting on an external service. Tools fail silently in agent contexts unless you alert on them.

4. **Latency P95 regression.** Track P95 total run latency. A regression from 30s to 120s P95 is usually a tool that got slower, not the LLM. LLM latency is stable; tool latency is the wildcard.

5. **LLM-as-Judge score distribution.** Track the distribution of quality scores across runs. A leftward shift (more low scores) without a model change means the agent's prompt, tools, or task distribution shifted. Investigate before users notice.

### The Cost Attribution Pipeline

```
LLM Call (span) → token counts → model-specific pricing → cost per span
  → aggregated per trace → aggregated per user/feature/session
  → dashboard: "Feature X costs $0.18/run avg, $2.10 P99"
```

This enables the conversation: "The code review feature costs $12K/month. 40% is from Opus calls for complex PRs. If we route complex PRs to Sonnet and only escalate truly ambiguous cases to Opus, we save $3.5K/month."

### Retention Strategy

- **Full traces:** 30 days. Enough to debug recent issues and analyze weekly trends.
- **Aggregated metrics:** 1 year. Enough to track cost trends, seasonal patterns, and long-term quality improvements.
- **Failures + anomalies:** permanent (or until storage cost exceeds value). A trace of the agent deleting the wrong file during a deploy is worth keeping forever for post-mortems.
- **PII redaction:** apply at ingest, not at query time. Secrets, emails, and personal data must never enter the trace store.

## Lyra's Observability Stack

Lyra uses Langfuse as its primary observability backend with OpenLLMetry for auto-instrumentation:

1. **Auto-instrumented spans** for: all LLM calls (Claude API), all tool invocations (Bash, Read, Write, Edit, Grep, WebSearch, WebFetch), all sub-agent dispatches, all MCP calls.
2. **Manual spans** for: planning phase, verification phase, human approval events, compaction events.
3. **Evaluation scores** piped to traces via the Langfuse score API: task success (binary), path efficiency (0-1), decision quality (1-5), faithfulness (1-5).
4. **Cost dashboards** with drill-down: team → feature → model → individual run. The most expensive run of the week is flagged and its trace is auto-linked for review.
5. **Retention:** 90 days full traces, 2 years aggregated metrics, permanent failure/anomaly traces.

### The "Debug a Bad Run" Workflow

1. User reports: "The agent gave a wrong answer yesterday at 3pm."
2. Open Langfuse → filter by user + time range → find the trace.
3. The trace shows: the agent made 6 steps, 4 correct and 2 where it misread search results.
4. Click into step 4's LLM span → see the exact prompt and response. The search result was truncated at 500 chars; the critical fact was at char 501.
5. Root cause identified: observation truncation too aggressive. Fix: increase truncation limit from 500 to 2000 chars for web search results.
6. Deploy fix. Monitor faithfulness scores for the next 24 hours to confirm improvement.

Without observability: the user reports the wrong answer, and you have no idea what happened inside the agent's 6-step run. The bug goes unfixed.

## References

- Langfuse documentation — https://langfuse.com/docs
- OpenLLMetry (OTel for LLMs) — https://github.com/traceloop/openllmetry
- OpenTelemetry GenAI Semantic Conventions (draft) — https://github.com/open-telemetry/semantic-conventions
- Arize Phoenix — https://docs.arize.com/phoenix
- LangSmith — https://docs.smith.langchain.com/
- Chip Huyen, "AI Engineering" (O'Reilly, 2025) — observability and cost chapters
- Eugene Yan, "Building Blocks for LLM Systems & Products" — https://eugeneyan.com/writing/llm-patterns/
- Anthropic prompt caching documentation — https://docs.claude.com/en/docs/build-with-claude/prompt-caching
