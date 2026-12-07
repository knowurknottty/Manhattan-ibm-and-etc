# IBM General Agent Evaluation — deep dive
Primary: IBM Research publication page dated 2026-12-06, NeurIPS 2026; arXiv:2602.22953 submitted 2026-02-26, v2 2026-05-11, CC BY 4.0 icon on arXiv. Code/harness/leaderboard/traces via exgentic.ai / github.com/Exgentic/exgentic (Apache-2.0 per project summaries; verify in repo before reuse).

## Verified facts
- Full factorial: 5 architectures (ReAct, ReAct Short/tool-shortlisting, Smolagent CodeAgent, OpenAI Solo, Claude Code) × 5 backbones (GPT 5.2, Claude Opus 4.5, Gemini 3, DeepSeek-V3.2, Kimi-K2.5) × 6 benchmarks (AppWorld, BrowseComp+, SWE-Bench Verified, tau2 Airline/Retail/Telecom), 100 tasks/benchmark (50 Airline), 100-turn cap, 150 configurations, ~$20K evaluation cost.
- Unified Protocol: canonical Task/Context/Actions mediation; Exgentic harness runs original agents/benchmarks as black boxes in isolated reproducible sessions.
- Architecture swings up to 12pp within a fixed model; model explains 27.8% variance vs architecture 0.5% aggregate (58x), interaction ~5.4%. Architecture rankings aggregate range ~7pp, not significant (p>0.1).
- Top generalist statistically indistinguishable from specialist leader on 4/6 benchmarks; BrowseComp+ and tau2-Telecom specialist-led.
- Generality sinks: DeepSeek-V3.2/Kimi-K2.5 collapse on specific architecture/benchmark cells, e.g. tau2 swing 0.83→0.00 across architectures; AppWorld benchmark sink. Frontier closed models did not show same pattern in tested cells.
- Failure signatures differ by architecture (early stopping vs skipping evidence) even when aggregate scores similar. Per-cell Wilson CIs ±7–13pp — small cells, do not over-read ranks.
- Leaderboard excerpt: OpenAI Solo+Opus 4.5 avg .73 ($8.5/task); Claude Code+Opus .67 ($8.0); Smolagent+Opus .66 ($4.4); ReAct Short+Gemini .62 ($0.7). Cost varies >10x for similar averages.

## Author claims
First controlled/systematic general-agent architecture study; general agents competitive without domain engineering; architecture conditionally decisive.

## Kirk core vs source
IBM did not test CAPT, governance authority, receipts, or Manhattan allocation. Mapping to CAPT harness-as-variable is our inference.

## Gold to ingest
Factorial design, narrow-waist protocol, black-box adapters, trace/failure-signature analysis, cost-per-task beside success, interaction variance. Avoid leaderboard-rank worship; CIs and adapter choices matter.


## Claim discipline
- **Verified fact:** directly in primary source/paper/repo metadata retrieved 2026-12-07.
- **Author claim:** authors' interpretation; not independently reproduced here.
- **Kirk core:** CAPT/Manhattan framing from Kirk/Inversion Labs context; never credited to cited labs.
- **Inference:** our synthesis. Timing proximity is not evidence of intent or causation.
