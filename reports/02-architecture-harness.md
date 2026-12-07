# Architecture / harness effects
## Verified facts
- IBM: architecture up to 12pp within model; aggregate architecture variance small, interaction larger. Optimal architecture benchmark-dependent; no single architecture dominates.
- Microsoft Copilot harness (Nov 2026 paper): same tasks/models, Copilot harness made 2x model calls, cache +40pp, cost-weighted tokens -15–21%, pass +10.8pp GPT-5.5 Chat and +22.1pp Opus 4.8, latency -10–36%; continued after failed tool call 84–91% vs <7% Standard. Runtime retained governance/tool/model-call ownership; container was think/work space, not credential holder.
- Microsoft Agent Framework harness: compaction, instruction merging, todo/mode/skills/background agents, approvals/telemetry as first-class runtime patterns.
- OpenAI AgentKit/Evals: trace grading, guardrails, versioning; Agent Builder/Evals wind-down announced for 2026-11-30, Agents SDK recommended — platform churn risk.

## Inference for CAPT
Harness is not wrapper; it is treatment. CAPT's authority/evidence/recovery layer should be ablated like IBM architectures: same backbone/task/budget, CAPT on/off/mechanism-off, with cost and failure signatures. Microsoft result supports separating thinking container from credential/governance plane — close to CAPT division of labor, but Microsoft did not validate CAPT.


## Claim discipline
- **Verified fact:** directly in primary source/paper/repo metadata retrieved 2026-12-07.
- **Author claim:** authors' interpretation; not independently reproduced here.
- **Kirk core:** CAPT/Manhattan framing from Kirk/Inversion Labs context; never credited to cited labs.
- **Inference:** our synthesis. Timing proximity is not evidence of intent or causation.
