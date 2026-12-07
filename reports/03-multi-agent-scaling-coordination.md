# Multi-agent scaling / coordination tax
## Verified facts
- Anthropic multi-agent research system: Opus lead + Sonnet subagents +90.2% vs single Opus on internal research eval; token usage explained 80% BrowseComp variance, tool calls/model other factors. Breadth-first parallel search favored.
- Anthropic Worse Together (2026-11-11; arXiv:2610.00583): 5 frontier models, 77 scenarios, 4 shared-resource environments. One coordinator beat per-user peer teams in all four for Claude models by ~10–45pp. Leader/priorities helped shared budget; read-before-commit guard rescued many failed group orders. MAMUBench 74 scenarios released/planned via safety-research/MAMUBench.
- Microsoft Agensh (2026-09-22): self-organized harness, no central orchestrator; 1→128 agents mean ProgramBench hardest-five pass 19.31%→28.78%; pandoc 1→1,024: 33.89%→55.06%, same 6h budget, one model/harness family, decomposable verifier-rich coding.
- Illusion of Multi-Agent Advantage (Salesforce et al., 2026-06): automatic MAS underperformed CoT self-consistency despite up to 10x cost; expert-architected MAS beat automatic on diagnostic decomposition dataset. Architectural bloat/misalignment.
- DeepMind Co-Scientist / quantum agent teams: specialized generate-debate-evolve and formal-verification teams produced research gains; verifier/oracle present.

## Synthesis
Scaling helps when task decomposes, verifier is cheap, context separation is real, and coordination protocol is expert-designed. It taxes when principals conflict, shared state races, communication eats reasoning, or architecture is auto-bloated. Agent count is not a virtue; marginal utility per token/dollar/receipt is.


## Claim discipline
- **Verified fact:** directly in primary source/paper/repo metadata retrieved 2026-12-07.
- **Author claim:** authors' interpretation; not independently reproduced here.
- **Kirk core:** CAPT/Manhattan framing from Kirk/Inversion Labs context; never credited to cited labs.
- **Inference:** our synthesis. Timing proximity is not evidence of intent or causation.
