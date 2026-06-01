# 95 — OSWorld: Benchmarking Computer-Use Agents in Real OS Environments

**Paper.** Tianbao Xie, Danyang Zhang, Jixuan Chen, Xiaochuan Li, Siheng Zhao, Ruisheng Cao, Toh Jing Hua, Zhoujun Cheng, Dongchan Shin, Fangyu Lei, Yitao Liu, Yiheng Xu, Shuyan Zhou, Silvio Savarese, Caiming Xiong, Victor Zhong, Tao Yu — *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments* — **NeurIPS 2024** — arXiv:2404.07972 — 2024.

**One-line definition.** A benchmark of 369 real Ubuntu desktop tasks with VM-backed execution, 134 unique evaluator function families that score outcomes (not action sequences), and a reported best-agent success rate of ~12.2% versus ~72.4% for humans — establishing the canonical evaluation framework for computer-use agents and revealing a ~6× gap that defines the research agenda for OS-level agent control.

## Why This Paper Matters

Before OSWorld, computer-use agent evaluation was fragmented across incompatible paradigms: web-only benchmarks (MiniWoB++, WebArena, Mind2Web) that tested browser interaction but not desktop apps; code-only benchmarks (SWE-bench) that tested repository editing but not GUI manipulation; and simulated environments with simplified physics and limited application diversity. None captured the full complexity of "use a real computer to accomplish real tasks across real applications."

OSWorld unified the evaluation landscape. It became the default referent for end-to-end OS GUI/CLI control — researchers reporting computer-use agent results now report OSWorld success rates alongside narrower benchmarks. The paper's three key methodological contributions — VM-based execution, execution-based scoring (not action matching), and a curated multi-app task suite with infeasible examples — set the standard for how computer-use agents should be evaluated.

The 12.2% vs. 72.4% gap is the paper's most important number. It is a calibrated measure of how far current systems are from human-level computer use: ~6×. This gap encodes the entire research agenda — grounding, software literacy, long-horizon planning, error recovery, multi-app workflow coordination — and it recalibrates product claims: a model that scores 90% on a coding benchmark may score 5% on OSWorld. The skills are not transferable.

## Problem It Solves

**The evaluation gap in computer-use agents.** Prior benchmarks failed in specific ways:

1. **Lack of executable environments.** Many benchmarks scored predicted actions against fixed gold sequences — but multiple action sequences can achieve the same outcome. An agent that takes a different but correct path would be penalized. OSWorld scores outcomes (did the file get edited correctly? does the spreadsheet contain the right values?), not action sequences.

2. **Narrow action spaces.** Web-only benchmarks restricted agents to click/type on web pages. Desktop tasks involve keyboard shortcuts, right-click menus, drag-and-drop, multi-window management, and application-specific interaction patterns that web benchmarks cannot capture.

3. **Single-application focus.** Most benchmarks tested one application domain (a browser, a terminal, a code editor). Real computer use spans applications — downloading a file from a browser, editing it in LibreOffice, and emailing it via Thunderbird. OSWorld's multi-app workflow tasks test precisely this cross-application coordination.

4. **No infeasible tasks.** Benchmarks without infeasible tasks cannot measure whether agents know when to give up. An agent that confidently produces wrong output on an impossible task is worse than one that correctly identifies the task as infeasible. OSWorld includes 30 infeasible tasks (8.1% of the suite) specifically to test this capability.

## Core Idea

Each OSWorld task is a self-contained unit:

- **Natural-language instruction:** What the user wants (e.g., "Change the heading of the second section in report.docx to 'Quarterly Results' and save as PDF.")
- **JSON setup block:** VM initialization — download files from cloud storage, open specific applications, position windows, set initial state (e.g., "open report.docx in LibreOffice Writer, scroll to page 2").
- **Agent execution:** The agent observes the desktop state (screenshots at 1920×1080, optionally accessibility trees, optionally Set-of-Mark overlays) and emits Python pyautogui actions or WAIT/DONE/FAIL. The harness executes these actions in the VM.
- **Post-config:** After the agent finishes, the harness runs a stabilization script — activates windows, exports artifacts, stages files for evaluation.
- **Evaluator:** A custom Python function (one of 134 evaluator families) inspects the post-task VM state — comparing files to expected outputs using fuzzy matching for spreadsheets, checking a11y tree constraints for GUI states, verifying cookies for web tasks, checking file hashes for document outputs. The evaluator returns 0/1 or partial credit.

```
┌─────────────────────────────────────────────────────────────┐
│                    OSWorld Task Lifecycle                    │
│                                                             │
│  1. VM SNAPSHOT → Coordinator materializes clean VM         │
│  2. SETUP → Download files, open apps, configure state      │
│  3. AGENT LOOP (max 15 steps):                              │
│     Observe (screenshot ± a11y ± SoM)                       │
│     → Act (pyautogui program: click, type, hotkey, scroll)  │
│     → WAIT / DONE / FAIL                                    │
│  4. POST-CONFIG → Stabilize, export artifacts               │
│  5. EVALUATE → Custom function checks outcome state         │
└─────────────────────────────────────────────────────────────┘
```

## Mechanism (Step by Step)

### (a) Task Corpus

**369 Ubuntu tasks (plus 43 Windows adaptations):**
- **30 infeasible tasks (8.1%):** Requests that cannot be fulfilled (e.g., "install software that requires a license we don't have"). Tests whether agents correctly respond with FAIL.
- **84 integrated tasks:** Adapted from existing benchmarks (Mind2Web, GAIA, NL2Bash) to run in the OSWorld environment — enabling cross-benchmark comparison.
- **101 multi-app tasks:** Tasks requiring two or more applications (e.g., extract data from a PDF → enter into a spreadsheet → email the spreadsheet). These are the hardest category.
- **268 single-app tasks:** Tasks confined to one application.
- **302 tasks with non-trivial initial states:** Applications already open, files partially edited, windows positioned — realistic "continue where you left off" scenarios.

**Application clusters:** OS utilities (file manager, terminal, settings), LibreOffice (Writer, Calc, Impress), Chrome/VLC/Thunderbird (web, media, email), VS Code/GIMP (development, image editing), multi-app workflows.

### (b) VM-Based Execution

A **host Coordinator** manages VM pools:

- **Snapshot-based initialization:** Each task starts from a clean VM snapshot with pre-installed applications.
- **Scripted setup:** Python scripts download task-specific files from cloud storage, open applications, and configure initial state.
- **Observation streaming:** The Simulator captures screenshots (1920×1080 PNG), extracts accessibility trees (AT-SPI on Ubuntu), and optionally renders Set-of-Mark overlays (numbered bounding boxes on interactive elements).
- **Action execution:** The agent's pyautogui programs are executed in the VM via a controlled Python environment.
- **Post-config:** After the agent signals DONE or FAIL, or after the 15-step limit, the harness runs stabilization scripts.
- **Parallelization:** Multiple VMs run on a single host; tasks can be evaluated in parallel.

### (c) Execution-Based Scoring

**134 unique evaluator families** — not 134 copies of the same pattern, but 134 qualitatively different evaluation strategies:

- **File comparison:** Check if the agent produced the expected file (PDF, DOCX, XLSX) with the right content. Uses fuzzy matching for spreadsheet cells (values within tolerance), text extraction for documents, and pixel comparison for images.
- **Accessibility tree checks:** Verify GUI state — e.g., "does the Thunderbird window contain a 'Sent' folder with 1 unread message?"
- **Browser state:** Extract cookies, local storage, and DOM state to verify web task completion.
- **Dynamic getters:** For tasks involving live web content, evaluators crawl the relevant pages at evaluation time to get "gold" values.
- **Cloud reference files:** Some evaluators download expected output files from cloud storage and compare.

**Key property:** The evaluator runs **after** the agent finishes — it inspects the VM's final state, not the agent's action trace. Two different action sequences that produce the same final state receive the same score. This rewards outcome-correctness, not path-correctness.

### (d) Multimodal Observation Space

**Screenshots (1920×1080):** Full desktop capture including all windows, the taskbar, and the desktop background. Preserves realistic visual complexity — overlapping windows, popups, scrollbars, and UI clutter that simplified environments omit.

**Accessibility trees (AT-SPI):** Filtered to a compact TSV format (tag, name, text, position, size). Raw XML trees from complex UIs can reach millions of tokens — the filtered format is ~1–5K tokens. A11y trees provide precise element locations and text content that screenshots alone miss (e.g., the text in a deeply nested menu, or the label of a small button).

**Set-of-Mark (SoM) overlays:** Numbered bounding boxes drawn on the screenshot over interactive elements, enabling agents to reference elements by number ("click on box 17") rather than by pixel coordinates. SoM helps with coarse element localization but can backfire on dense UIs (too many overlapping boxes) or tasks requiring pixel-precise sub-element manipulation.

### (e) Unified Action Space

Actions are syntactically valid Python programs calling pyautogui:
- `moveTo(x, y)` / `click()` / `doubleClick()` / `rightClick()`
- `write("text")` / `hotkey('ctrl', 'c')`
- `scroll(amount)` / `dragTo(x, y)`
- `keyDown('shift')` / `keyUp('shift')`
- `WAIT(seconds)` / `DONE` / `FAIL`

The paper contrasts this with web-only action sets that omit right-click-with-modifier patterns, keyboard shortcuts, and multi-step mouse gestures. The general HCI affordances of pyautogui capture desktop interaction patterns that web-restricted benchmarks miss.

### (f) Agent Configuration in Experiments

- **Context:** Chat-style, last 3 (observation, action) turns kept for history.
- **Temperature:** 1.0, top_p=0.9 (not greedy — agents benefit from diversity).
- **Max steps:** 15 per task.
- **Resolution:** 1920×1080 by default; ablated at lower resolutions.
- **Context truncation:** From the start of the history if over token limits (prioritizes recent observations).

## Empirical Results

### Human Baseline vs. Best Models

| Agent | OS | Office | Daily | Professional | Workflow | **Overall** |
|-------|-----|--------|-------|-------------|----------|----------|
| **Human** | 75.00% | 71.79% | 70.51% | 73.47% | 73.27% | **72.36%** |
| GPT-4 (a11y only) | 20.83% | 3.58% | 25.64% | 26.53% | 2.97% | **12.24%** |
| GPT-4V (screenshot + a11y) | 16.66% | 6.99% | 24.50% | 18.37% | 4.64% | **12.17%** |
| GPT-4o (screenshot + a11y) | 41.67% | 6.16% | 12.33% | 14.29% | 7.46% | **11.21%** |
| GPT-4V (screenshot only) | 12.50% | 1.86% | 7.58% | 4.08% | 6.04% | **5.26%** |
| GPT-4V (Set-of-Mark) | 8.33% | 8.55% | 22.84% | 14.28% | 6.57% | **11.77%** |
| Claude-3-Opus (SoM) | 12.50% | 2.72% | 14.24% | 6.12% | 4.49% | **6.72%** |
| CogAgent (open-source) | 4.17% | 0.00% | 2.71% | 0.00% | 0.53% | **0.99%** |

**Key observations from the results:**

1. **Humans are consistent across categories (~70–75%).** Models are spiky — GPT-4 excels at OS utilities (20.83%) but collapses on Office (3.58%). The human score band is tight; the model score band spans 0–42%.

2. **Accessibility trees roughly double screenshot-only scores** (12.24% vs. 5.26% for GPT-4/GPT-4V) but are not a free win — a11y trees can be huge (millions of tokens for complex UIs), requiring aggressive filtering that loses information.

3. **Screenshot + a11y is not consistently better than a11y alone.** GPT-4V with both modalities scores 12.17% vs. GPT-4 with a11y-only at 12.24%. Adding screenshots to a11y trees provides marginal benefit on this benchmark — the a11y tree captures most of the actionable information.

4. **Workflow (multi-app) tasks are the hardest** — best model scores 6.57% vs. human 73.27%. Cross-application coordination is the frontier challenge.

5. **Claude-3-Opus underperforms on OSWorld** (6.72% SoM) relative to its chat leaderboard position — OS-level control requires capabilities that chat benchmarks don't measure.

6. **Open-source models are near zero** — CogAgent at 0.99%. Computer-use is currently a frontier-model capability.

### Ablations

**Input modality:**
- A11y-only: Best for text-heavy tasks (OS utilities, web forms).
- Screenshot-only: Deployment-realistic (no a11y API in many environments) but peaks at ~5.3%.
- Screenshot + a11y: Marginal gain over a11y-alone for strong models.
- Set-of-Mark: Helps with element localization but can hurt on dense UIs. GPT-4V SoM (11.77%) < GPT-4 a11y (12.24%) — the SoM overlays add visual noise that outweighs the localization benefit on this benchmark.

**Resolution (Figure 5, 10% subset):**
- Screenshot-only: Higher native resolution monotonically helps — more pixels = more detail.
- SoM: Downsampling to 0.4× native can **improve** vs. full resolution — suggesting the SoM boxes become less cluttered at lower resolution, making elements easier to identify.

**History length (Figure 7, GPT-4V SoM):**
- More a11y text history helps — agents benefit from seeing what they tried before.
- More image history does NOT help — VLMs are weak at visual trajectory reasoning; seeing past screenshots doesn't improve future decisions.

**Perturbation study (28 "easy" tasks, 50.79% baseline success):**
- Moving windows: drops to ~25%.
- Minimizing target applications: drops to ~15%.
- Adding desktop clutter (extra windows, files): drops to ~20%.
- **>60% relative performance loss** from simple UI perturbations — agent policies are **fragile.** They depend on elements being in expected positions; any deviation breaks the action plan.

## Failure Modes and Limitations

**Agent failures (Section 5.4):**
- **Coordinate drift:** Agents click at absolute coordinates that were correct for a previous window position but wrong after a window move.
- **Repetitive actions:** Agents get stuck in loops — click, observe no change, click the same spot again.
- **Weak GUI commonsense:** Agents don't understand that right-click opens a context menu, that `Ctrl+S` saves, that scrollbars indicate more content. These are second nature to humans but must be explicitly prompted or demonstrated.
- **Popup blindness:** Dialog boxes, permission prompts, and notifications appear unexpectedly and block the agent's planned action. Agents don't notice or don't know how to dismiss them.
- **Multi-app handoff failure:** Downloading a file in Chrome, finding it in the file manager, and opening it in LibreOffice requires tracking state across applications — agents lose track.
- **A11y token overload:** Complex UIs produce accessibility trees with millions of tokens, exceeding context windows. Filtering loses critical information.
- **Premature FAIL:** Agents give up on tasks they could complete with more persistence or a different approach.
- **Vision-only ceiling:** Screenshot-only agents peak at ~5.3% — far below the ~12% of a11y-assisted agents. Deployment realism (no a11y API available on many platforms) clashes with capability.

**Benchmark limitations (candidly discussed by authors):**
- Despite 4 rounds of QA and >400 hours of checking, residual false positive/negative evaluator risks remain.
- Infeasible tasks (30) are a stress test but complicate aggregate scoring semantics.
- A11y channel is not universally faithful — custom UI frameworks, canvas-rendered apps, and game-like surfaces have no accessibility tree.
- Windows tasks need separate licensing activation (not freely distributable VMs).
- Human scores (~72%) are from CS majors, not expert power users — biasing the human baseline downward and making the model-human gap appear smaller than it would be against professional operators.

## When to Use, When Not

**Use OSWorld when you need:**
- A standardized "full OS" number comparable across papers and model versions.
- To stress real application I/O, infeasible-task detection, and multi-app planning.
- To justify research into a11y-assisted vs. vision-only scaffolding.
- To calibrate product claims — a model that scores 90% on a coding benchmark may score 5% on OSWorld.

**Do not use OSWorld as:**
- A substitute for domain-specific harnesses — 12% on OSWorld doesn't tell you whether the agent can handle your specific CRM, IDE, or design tool.
- A safety evaluation — OSWorld scores task success, not whether the agent exfiltrated data, installed malware, or violated policies.
- A measure of "ready for production" — 12% means 88% failure rate on moderately complex desktop tasks.

## Implications for Harness Engineering

OSWorld is the **canonical OS-level benchmark.** For harness engineering, it defines the evaluation surface for computer-use agents:

- **[34-clawbench-live-web-tasks](34-clawbench-live-web-tasks.md):** Browser-centric live task harness patterns — narrower than OSWorld but more practical for web-only deployments.
- **[38-claw-eval](38-claw-eval.md):** Eval harness design and iteration — the VM pool orchestration, metric computation, and run management patterns that apply to OSWorld and any similar benchmark.
- **[26-linuxarena-production-agent-safety](26-linuxarena-production-agent-safety.md):** Safety implications of OS-level control. OSWorld tasks involve shell access, file system write, and package installation — the same capabilities that, in production, require safety guardrails that OSWorld doesn't test.
- **[96-gdpval](96-gdpval.md):** Economic/knowledge-work evaluation — GDPval's "did the deliverable help?" complements OSWorld's "did the agent click the right things?" The two benchmarks measure different aspects of agent capability: mechanical execution vs. professional value.

**Harness takeaway:** Use OSWorld for the broad real-OS axis; add narrow domain harnesses (IDE, CRM, design tool) for regression testing. The pyautogui layer and per-task evaluator pattern are reusable across domains.

## Connections to Other Work

- **WebArena, VisualWebArena, MiniWoB++:** Web-only predecessors that OSWorld subsumes in breadth but not depth — web tasks are one category among many in OSWorld.
- **Mind2Web, GAIA:** Task sources for OSWorld's integrated subset — enabling cross-benchmark calibration.
- **SeeAct, CogAgent, WebAgent:** Early computer-use agent architectures evaluated on narrower benchmarks.
- **pyautogui + AT-SPI:** The observation/action stack that OSWorld standardizes — now the default for computer-use agent research.

## Key Takeaways

1. **369 real Ubuntu tasks, 134 unique evaluators, 302 init states, 30 infeasible.** Measures outcomes, not action sequences.
2. **Humans: ~72% overall** with tight cross-category spread (~70–75%). **Best model: ~12.2%** (GPT-4 a11y or GPT-4V+a11y). Screenshot-only peaks at ~5.3%. Multi-app workflows best at ~6.6%.
3. **A11y roughly doubles screenshot-only scores** but is not a free win — token limits and sparsity constrain its utility.
4. **Agent policies are fragile** — moving windows, minimizing apps, or adding clutter causes >60% relative performance loss. Robustness to UI variation is an open problem.
5. **The ~6× gap (12% vs. 72%) defines the research agenda** — grounding, software literacy, long-horizon planning, error recovery, multi-app coordination.

## References

- Tianbao Xie, Danyang Zhang, Jixuan Chen, et al. *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* NeurIPS 2024. arXiv:2404.07972. Project: <https://os-world.github.io>
- WebArena, VisualWebArena, MiniWoB++, Mind2Web, GAIA — predecessor benchmarks and task sources.
- pyautogui: <https://pyautogui.readthedocs.io> — the action space.
- AT-SPI: Linux accessibility framework — the a11y tree source.
