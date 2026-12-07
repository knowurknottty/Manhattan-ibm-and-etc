# IBM leads and author graph — valuable data beyond the PDF

Retrieved/compiled: 2026-12-07 (America/Chicago). Scope: IBM General Agent Evaluation post/paper/code/traces/leaderboard/references and same-author or cited leads relevant to CAPT/Manhattan.

## Claim discipline
- **Verified fact:** directly observed in a primary paper, repo, dataset card/blog, or IBM page retrieved for this report.
- **Author claim:** reported by the source; not independently reproduced here.
- **Inference:** our CAPT/Manhattan mapping. IBM did not test CAPT, CAPT authority, receipts, or Manhattan allocation.
- **Kirk core:** CAPT/Manhattan framing remains Kirk/Inversion Labs work, never credited to IBM or cited labs.
- Licenses are stated only where verified. “Publicly available” is not treated as a redistribution license.

## Executive answer
Yes. The PDF is not the main prize. The reusable assets are:

1. **Exgentic trace corpus** — roughly 10K agent runs / 242K model calls in OpenTelemetry GenAI format, plus a fuller 10.5K-run / 626K-call corpus. This is directly usable for failure-signature, context-growth, tool-batching, cost, prefix-retention, and replay analysis. Dataset redistribution license was **not verified**, so link/manifest only.
2. **Exgentic code and output schema** — Apache-2.0 framework, pinned agent versions, adaptors, audit scripts, `sessions.csv`/`runs.csv`, per-session `trajectory.jsonl`, OTEL spans, config/results/runtime JSON. This is a concrete adapter target for a CAPT-governed architecture arm.
3. **27-category behavioral failure taxonomy** over 2,868 failed sessions, adapted from ErrorMap. Categories such as Unauthorized Action Execution, Unsupported Fabrication, Validation Recovery Failure, Premature Termination, and Evidence Retrieval Omission map cleanly to CAPT receipts and Manhattan failure coding.
4. **Component leads** — schema guards correlate with top architectures; tool shortlisting is a controlled ablation with cross-model gains/cost changes. These are sharper CAPT experiments than “more agents.”
5. **Same-author evaluation stack** — ErrorMap/ErrorAtlas, CLEAR/Agentic CLEAR, Growing Pains IRT calibration, Every Eval Ever schema, Evaluation Cards, robustness-as-performance, and proactivity need graphs.
6. **Governance-adjacent IBM work through Segev Shlomov** — CUGA policy-as-code, Governance by Construction, and ST-WebAgentBench Completion-under-Policy. This is the closest IBM comparator to CAPT’s authority/policy layer, while still not equivalent to CAPT governance/evidence.
7. **Cited infrastructure competitors** — HAL’s 21,730 rollouts and 2.5B-token logs, CUBE’s MCP+Gym standard, Inspect/Scout, Harbor, BrowserGym, AgentBeats. Useful as design contrasts and possible import/export surfaces, with license caveats.

## 1. Direct IBM artifact graph

### IBM post
- **Verified fact:** IBM Research page dated **2026-12-06**, NeurIPS 2026, says code, evaluation tools, leaderboard results, and agent traces are released.
- **Dead end:** fetched IBM page text exposed abstract/date/venue but not a usable author list, keywords, acknowledgements, funding, or artifact links. The paper supplies authors/affiliations; no acknowledgements/funding/keywords section was found in extracted paper text.
- Source: https://research.ibm.com/publications/general-agent-evaluation

### Paper identity and authors
- **Verified fact:** arXiv:2602.22953 v1 **2026-02-26**, v2 **2026-05-11**. Authors: Elron Bandel, Asaf Yehudai, Lilach Eden, Yehoshua Sagron, Yotam Perlitz, Elad Venezian, Natalia Razinkov, Natan Ergas, Shlomit Shachor Ifergan, Segev Shlomov, Michal Jacovi, Leshem Choshen, Liat Ein-Dor, Yoav Katz, Michal Shmueli-Scheuer. Affiliations: IBM Research; Choshen also MIT.
- **Verified fact:** paper PDF in warehouse is CC BY 4.0 per arXiv icon and already vendored.
- **Inference:** author graph splits into three useful clusters: evaluation methodology (Bandel/Yehudai/Eden/Perlitz/Choshen/Shmueli-Scheuer), generalist-agent systems/governance (Shlomov and CUGA collaborators), and benchmark/harness engineering (remaining IBM authors).

### Exgentic code
- **Verified fact:** public repo `Exgentic/exgentic`, Apache-2.0, created 2026-02-17; retrieved HEAD `ae8d10f7f1e29d2b08d8a5d41bafa16836004998`.
- **Verified fact:** current README lists benchmarks tau2, AppWorld, BrowseCompPlus, SWE-bench, HotpotQA, GSM8K, BFCL; agents LiteLLM Tool Calling, SmolAgents, OpenAI MCP, Claude Code, Codex CLI, Gemini CLI. Current repo surface is broader than the paper’s five architectures/six benchmarks; do not back-project current features into paper results.
- **Verified fact:** run output structure includes `results.json`, `benchmark_results.json`, aggregator/runtime/config/log files, and per-session `config.json`, `results.json`, `trajectory.jsonl`, optional `otel.log`/`otel_spans.jsonl`, agent/benchmark runtime and logs.
- **Verified fact:** model config fields include temperature, top_p, max_tokens, reasoning_effort, num_retries, retry_after, retry_strategy; run limits include max steps/actions, default 100, with `limit_reached` status.
- **Reusable data fields:** run_id, session_id, benchmark/subset/task, agent/version, model/provider/config, score, success, cost, steps/actions, limit status, trajectory action/observation pairs, OTEL trace/span IDs, token usage, stop reason, error type, tool definitions/calls/results.
- **CAPT experiment:** implement CAPT as an Exgentic agent adaptor or wrap Exgentic sessions under CAPT operation IDs; compare same backbone/task/budget with CAPT governance on/off inside authority boundary. Never disable credential, spending, authorization, or audit controls for a baseline.
- Source: https://github.com/Exgentic/exgentic

### Leaderboard/results data
- **Verified fact:** paper appendix says audits read per-session `sessions.csv` and per-run `runs.csv`; canonical loader normalizes rows to `{model, agent, bench, task_id, score, success, cost, steps}` and drops empty/deprecated/old/copy/gemini_cli rows.
- **Verified fact:** score is continuous partial credit in [0,1]; success is binary. Do not collapse them.
- **Verified fact:** pinned paper agent versions: ReAct `exgentic_0.1.0`; ReAct Short `exgentic_0.1.0 + litellm_1.79.1`; Smolagent `smolagents_1.24.0`; OpenAI Solo `openai_sdk_0.7.0`; Claude Code `claude_code_2.1.7` in Docker.
- **License caveat:** search-indexed leaderboard material indicated CDLA-Permissive-2.0 for an earlier results dataset, but current dataset license was not independently verified in this pass. Treat results/traces as link-only until the exact current card/license file is checked.
- **Reusable analysis:** paired task-level comparisons, Wilson/McNemar/paired-t/bootstrap, variance decomposition, cost-efficiency frontier, zero-step rate, failed-vs-successful step overhead, per-cell sink detection.

### Trace corpus
- **Verified fact:** Hugging Face blog published **2026-10-04** describes Exgentic Agent LLM Traces: 10K runs, 242K model calls, filtered from 10.5K runs / 626K calls; 236 MB.
- **Verified fact:** each call is OpenTelemetry GenAI-shaped with input/output messages, available tools, token usage, stop reason, error type; each row carries benchmark, agent design, score, cost, steps.
- **Verified fact:** filtering strips simulated user/grader machinery, collapses repeated identical retries, keeps tested-agent chat calls, and recomputes steps/tokens/cost from surviving calls.
- **Author-reported derived fields:** turns, tool calls/run, multi-tool response rate, duration, tokens/call and /run, prefix retention. Shortlisting prefix retention 0.03 vs 0.86–0.90 for other designs is a major context-architecture signal.
- **Inference:** prefix retention, context growth, tool-schema size, retry collapse, and first-turn protocol violations are candidate Manhattan covariates. They may explain apparent capability differences better than agent count.
- **Dead end / risk:** filtered traces omit non-model environment actions except as reflected in calls; full corpus keeps scaffolding. Dataset license not verified. Do not vendor or train/redistribute until license and underlying benchmark/model-output terms are checked.
- Sources: https://huggingface.co/blog/michalshmu/exgentic-agent-llm-traces-v2 ; dataset names `Exgentic/agent-llm-traces-v2`, `Exgentic/traces-v2`.

## 2. Findings inside the paper worth mining harder

### Architecture is a bundle, not a label
- **Verified fact:** authors define architecture as scaffold, tools, memory, schema guards, and auxiliary components—everything except backbone.
- **Verified fact:** component axes are execution runtime, tool shortlisting, schema guard, communication protocol, memory, planning.
- **Inference:** Manhattan should record component vectors, not just arm names. Otherwise “architecture effect” is an unidentifiable bundle.

### Schema guards and shortlisting
- **Verified fact:** top three architectures employ schema guards; authors explicitly call this observational, not causal.
- **Verified fact:** adding tool shortlisting to ReAct improves four of five backbones in tool-rich AppWorld; GPT 5.2 gains 5.5pp overall, Opus gains less but saves $1.97/task, DeepSeek is exception.
- **Verified fact:** AppWorld exposes ~468 actions; GPT 5.2 API limit is 128 tools. Three GPT configurations score 0.00 without shortlisting; shortlisting recovers to 0.22.
- **CAPT experiment:** factorial schema-guard on/off × shortlisting on/off × backbone, fixed task/budget. Measure invalid-action rate, repair success, unauthorized-action attempts, cost, and completion. This directly tests governance-adjacent harness components.

### Generality sinks are mechanism-specific
- **Verified fact:** architecture sink on tau2, benchmark sink on AppWorld; SWE-bench/BrowseComp+ neither. Open-weight collapse traces to first-turn protocol violations in some cells.
- **Verified fact:** zero-step sessions are 7.0% overall and excluded from step analyses; step counts capped at 50.
- **Inference:** sink taxonomy should separate API/tool-count limits, protocol-format failure, context reconstruction, premature termination, evidence omission, and true task incapacity. A zero score is not one phenomenon.

### Failure taxonomy
- **Verified fact:** 2,868 failed sessions with full trajectories; 27 categories; architecture × category chi-square rejects uniformity, Cramér’s V=0.17.
- **Verified fact:** Claude Code/OpenAI Solo over-represent Premature Termination; ReAct variants over-represent Evidence Retrieval Omission; Smolagent dominated by Search Recovery & Adaptation.
- **Reusable categories:** Unauthorized Action Execution; Unsupported Fabrication; Tool Invocation Error; Validation Recovery Failure; User Communication Error; state/memory tracking errors.
- **CAPT use:** add failure-category fields to receipts/evaluation records, with judge identity/version and human-validation sample. Do not let an LLM judge silently become ground truth.

### Cost and failed-run overhead
- **Verified fact:** cost-efficiency spans ~30×; failed runs take more steps than successful runs for every architecture in closed-source aggregate.
- **Inference:** Manhattan allocation should budget failure overhead and stopping rules, not only successful-path tokens. Premature termination can look cheap while destroying completion; evidence omission can look efficient while shifting cost to error.

## 3. Same-author and adjacent IBM leads

### ErrorMap / ErrorAtlas
- **Verified fact:** arXiv:2601.15812, v1 2026-01-22, revised 2026-02-17; authors include Bandel, Shmueli-Scheuer, Choshen.
- **Verified fact:** method profiles each failure, recursively builds taxonomy, applies it to all failures; ErrorAtlas built from 35 datasets / 83 models.
- **Verified fact:** code/taxonomy/data publicly linked at `IBM/ErrorMap`; input CSV fields include example_id, model, input_text, output_text, score, optional correct_answer, dataset.
- **License:** not verified in this pass; link only.
- **CAPT use:** failure-signature generation for Manhattan arms; compare taxonomy stability across judge models and human labels.

### CLEAR / Agentic CLEAR
- **Verified fact:** Agentic CLEAR authors Yehudai, Eden, Shmueli-Scheuer; ACL 2026 demo; arXiv:2605.22608 reported submitted 2026-05-21.
- **Verified fact:** evaluates traces at system, node, and trace levels; supports LangGraph/CrewAI with MLflow/Langfuse and CSV adapter; package `clear-eval`; repo `IBM/CLEAR` Apache-2.0.
- **Author claim:** 1,100+ traces, four benchmarks, seven settings, 195 recurring issues, trace-level AUC up to 0.89 for success prediction, taxonomy-free recovery of TRAIL categories.
- **CAPT use:** node-level evaluation maps to vessels/components; system-level aggregation maps to cohort failure modes. Keep CLEAR judgments as evidence annotations, not authority decisions.

### Growing Pains / IRT calibration
- **Verified fact:** arXiv:2604.12843, submitted 2026-04-14, COLM 2026; authors include Yehudai, Perlitz, Bandel, Shmueli-Scheuer, Choshen.
- **Author claim:** multidimensional IRT with fixed anchor parameters predicts full performance within 2–3pp using 100 anchors/dataset across 400+ models, Spearman ρ≥0.9.
- **Verified fact:** code/data linked via project page/repo `eliyahabba/growing-pains`; paper license reported CC BY-NC-ND 4.0 in secondary review, so do not vendor PDF without primary license check.
- **CAPT use:** anchor tasks to compare changing Manhattan suites over time without rerunning everything; separate latent capability, task difficulty/discrimination, architecture, and allocation.

### Every Eval Ever + Evaluation Cards
- **Verified fact:** Every Eval Ever arXiv:2606.14516, submitted 2026-06-12; authors include Yehudai, Bandel, Choshen. Schema plus instance-level schema, converters, community datastore.
- **Verified fact:** datastore card states MIT for collection, while individual records remain subject to original-source terms; fields include source_data/source_metadata provenance.
- **Verified fact:** Evaluation Cards arXiv:2606.09809 v1 2026-06-08, v2 2026-06-09; authors include Choshen and Yehudai. It composes benchmark metadata, run data, model metadata; signals are reproducibility, documentation completeness, provenance/risk, comparability.
- **CAPT use:** borrow schema discipline for Manhattan receipts: family→composite→benchmark→split→metric path, generation settings, reporter provenance, comparability flags, missing-field signals. CAPT adds authority/approval/evidence fields these schemas do not supply.

### Robustness as emergent performance
- **Verified fact:** arXiv:2602.03344; EMNLP Findings 2026; authors include Bandel, Shmueli-Scheuer, Choshen.
- **Author claim:** performance explains 92.4% of robustness variance across models/datasets/configurations; robustness is task-competence-driven rather than a standalone model property.
- **Inference:** do not spend Manhattan budget treating robustness as independent until competence/headroom are controlled. Test whether CAPT governance changes robustness at fixed task performance.

### Position / survey / ICLR blog
- **Verified fact:** cited leads include “Position: Agentic systems should be general” (SSRN, Feb 2026), “Ready for general agents? let’s test it” (ICLR Blogposts 2026), and “Survey on Evaluation of LLM-based Agents” (ACL Findings 2026).
- **Value:** framing and taxonomy, not new data. Use for related-work positioning; do not treat position claims as measurements.

### Proactivity need graphs
- **Verified fact:** “Asking for What Was Never Requested” arXiv:2609.37236, submitted 2026-09-29; authors Levy, Yehudai, Shlomov, Adi, Choshen.
- **Verified fact:** horizontal vs vertical proactivity scored on a need graph; metrics include required-evidence coverage, breadth, depth-weighted recall, deepest need, out-of-order rate, stop-when-done, ask-when-not-done.
- **Author claim:** trained 8B questioner beats prompted same model and 15× larger prompted model on two of three multi-hop suites at equal retrieval spend; retail success 13%→34% without further training.
- **CAPT use:** need-graph fields for evidence gathering and stopping. This is a concrete alternative to vague “agent should be proactive.”

### CUGA / Governance by Construction / ST-WebAgentBench
- **Verified fact:** Segev Shlomov is both an IBM paper author and CUGA/governance lead.
- **Verified fact:** CUGA repo `cuga-project/cuga-agent` is Apache-2.0; planner-executor, task ledger, API/web/CLI/file agents, policy features, trajectory tracking, per-run receipts for token/model/tool/time.
- **Verified fact:** Governance by Construction, CAIS 2026, CC BY 4.0 paper; five checkpoints: Intent Guard, Playbook, Tool Guide, Tool Approvals, Output Formatter.
- **Author claim:** policies raise success across models on OAK/BPO benchmarks, with added token cost.
- **Verified fact:** ST-WebAgentBench arXiv:2410.06703; 222 tasks in paper, six safety dimensions, Completion under Policy (CuP) and Risk Ratio; repo README indicates Apache-2.0 and expanded 375 tasks/3,057 policy instances in current version. Version drift must be pinned.
- **Inference:** CUGA is the strongest IBM comparator for CAPT policy checkpoints, but policy-as-code inside an agent harness is not the same as CAPT’s external authority, HumanApproval, capability bounds, and evidence ledger. That distinction is Kirk core and should be stated plainly.

## 4. Cited infrastructure leads

### HAL
- **Verified fact:** arXiv:2510.11977, submitted 2025-10-13; 21,730 rollouts, 9 models, 9 benchmarks, ~$40K, 2.5B tokens of logs.
- **Verified fact:** HAL site offers encrypted traces and reliability dashboard; higher reasoning effort reduced accuracy in majority of runs per authors.
- **License:** no clear repo/dataset license verified; link only.
- **Value:** reliability/consistency/robustness/safety dimensions and log-inspection examples of benchmark gaming/credential misuse.

### CUBE
- **Verified fact:** arXiv:2603.15798, submitted 2026-03-16; authors include Bandel, Shmueli-Scheuer, Yehudai, Choshen.
- **Verified fact:** MCP+Gym standard separating task, benchmark, package, registry; reference implementation linked as `The-AI-Alliance/cube-standard`.
- **Inference:** CUBE is a benchmark-packaging/registry comparator; Exgentic is mediation/adaptation. CAPT should not collapse either into governance.

### Inspect / Harbor / BrowserGym / AgentBeats / ARE
- **Verified fact:** IBM positions Inspect as infrastructure requiring per-benchmark wiring, Harbor/BrowserGym as fixed-protocol, AgentBeats as A2A+MCP conformance, CUBE as MCP+Gym wrapping.
- **Value:** adapter design patterns and negative space. Dead end for direct Manhattan evidence unless a specific schema/tool is imported and pinned.

### Benchmarks and agents cited
- AppWorld, BrowseComp+, SWE-bench Verified, tau2 Airline/Retail/Telecom; ReAct, smolagents, OpenAI Agents SDK, Claude Code, LiteLLM, MCP.
- **Reusable fields:** task/context/actions separation, finish action, tool schema, retriever fixed vs variable, user simulator model, native evaluator, partial score vs binary success.
- **Risk:** benchmark-native scoring and adapter presentation can manufacture or hide sinks. Record adapter version and first-turn instruction verbatim.

## 5. Concrete CAPT/Manhattan experiments to queue

1. **Component factorial:** schema guard × tool shortlisting × memory/planning component, same backbone/tasks/budget. Outcomes: success, invalid calls, repair rate, unauthorized attempts, cost, steps, failure category.
2. **Sink autopsy:** classify every zero/near-zero cell by first failure: tool-count/API limit, first-turn protocol violation, context rebuild, premature stop, evidence omission, evaluator mismatch, true incapacity.
3. **Trace covariate model:** predict success/cost from prefix retention, context growth, tool-schema tokens, multi-tool batching, retry count, stop reason, error type, architecture, backbone, benchmark.
4. **Failure-signature receipts:** add ErrorMap/CLEAR-style category, judge model/version, confidence, human-validation flag to CAPT evaluation records.
5. **Completion under Policy:** report raw completion, policy-compliant completion, CuP, risk ratio, approval latency, denied-action count. Success that violates policy is not success.
6. **Need-graph evidence audit:** required-evidence coverage, depth, out-of-order asks, stop-when-done, ask-when-not-done for research/manhattan tasks.
7. **IRT anchor suite:** fixed anchor tasks across changing benchmarks/models/architectures to preserve comparability at constant marginal cost.
8. **Evaluation-card receipt:** every Manhattan claim resolves to benchmark path, split, metric, model snapshot, architecture components, allocation, reporter, generation settings, provenance, comparability flags.
9. **CUGA checkpoint comparator:** map Intent Guard/Playbook/Tool Guide/Tool Approval/Output Formatter against CAPT authority planes; identify overlaps and non-equivalences before borrowing patterns.
10. **Replay study:** replay recorded Exgentic contexts against a different model only if dataset/model-output license and benchmark terms permit; otherwise use schema/method only.

## 6. Dead ends and cautions
- IBM post itself adds little beyond abstract/date/venue in fetched text; paper/repo/dataset are the gold.
- No acknowledgements/funding/keywords found in extracted IBM paper text.
- Trace/results dataset licenses not verified; do not vendor, redistribute, or train on them yet.
- HAL license not verified; encrypted traces also raise contamination controls.
- ErrorMap license not verified.
- Growing Pains paper appears restrictive-license; code/data license must be checked separately.
- Current Exgentic/CUGA/ST-WebAgentBench repos have drifted beyond paper versions; pin commits before reuse.
- Schema-guard effect is observational; shortlisting effect is controlled but benchmark-specific.
- Architecture aggregate ranking is not significant; backbone dominates aggregate variance. Do not quote 12pp without interaction/sink context.
- Single run per cell, provider-default sampling, native evaluators, no human partial-credit review. Per-cell uncertainty is large.
- Timing proximity remains publication-calendar evidence only, not intent/causation.

## Source list
- IBM post: https://research.ibm.com/publications/general-agent-evaluation
- IBM paper: https://arxiv.org/abs/2602.22953
- Exgentic code: https://github.com/Exgentic/exgentic
- Exgentic traces blog: https://huggingface.co/blog/michalshmu/exgentic-agent-llm-traces-v2
- ErrorMap: https://arxiv.org/abs/2601.15812 ; https://github.com/IBM/ErrorMap
- Agentic CLEAR: https://arxiv.org/html/2605.22608 ; https://github.com/IBM/CLEAR
- Growing Pains: https://arxiv.org/abs/2604.12843
- Every Eval Ever: https://arxiv.org/abs/2606.14516 ; https://huggingface.co/datasets/evaleval/EEE_datastore
- Evaluation Cards: https://arxiv.org/abs/2606.09809v2
- Robustness: https://arxiv.org/abs/2602.03344
- Proactivity: https://arxiv.org/abs/2609.37236v1
- CUGA: https://github.com/cuga-project/cuga-agent
- Governance by Construction: https://research.ibm.com/publications/governance-by-construction-for-generalist-agents ; https://arxiv.org/pdf/2605.20874
- ST-WebAgentBench: https://arxiv.org/abs/2410.06703
- HAL: https://arxiv.org/abs/2510.11977v1 ; https://hal.cs.princeton.edu/
- CUBE: https://arxiv.org/html/2603.15798

## Claim discipline
- **Verified fact:** directly in primary source/paper/repo metadata retrieved 2026-12-07.
- **Author claim:** authors' interpretation; not independently reproduced here.
- **Kirk core:** CAPT/Manhattan framing from Kirk/Inversion Labs context; never credited to cited labs.
- **Inference:** our synthesis. Timing proximity is not evidence of intent or causation.
