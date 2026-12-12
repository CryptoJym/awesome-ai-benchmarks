# GLM-5.3

Zhipu AI · released Aug 14, 2026 · [model card](https://docs.z.ai/guides/llm/glm-5.3) · previous generation

40 scores: 17 reported by Zhipu AI, 23 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=glm-5-3)

## Knowledge Work & Enterprise

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [APEX-Agents](../domains/professional.md#cross-occupation-expert-work) | 56.6% ◦ | Pass@1 | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 36.6% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDPval-AA](../domains/professional.md#cross-occupation-expert-work) | 1769 Elo | Elo as printed in benchmark table; v2; evaluated by Artificial Analysis | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 19.143% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GPQA Diamond](../domains/science.md#cross-discipline-qa-and-suites) | 90.909% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 24, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 59.028% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ALE-Bench](../domains/coding.md#code-generation-and-competitions) | 1317.4 rating ◦ | performance rating; high effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [DeepSWE](../domains/coding.md#repository-issues-and-features) | 66.9% | score as printed in benchmark table; v1.1; mini-swe-agent harness, temperature 0.95, top_p 1.0, 6h timeout, 400K context | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [FrontierCode](../domains/coding.md#repository-issues-and-features) | 40.14% ◦ | main score (Mean@5); glm-5.3_max; Harness: devin-cli; Reasoning effort: max | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 78.1 score | dominance score; evaluated by Proximal; 1M context, max effort, 128K max output | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 30.182% ◦ | score (Mean@5); glm-5.3_max; Harness: proximus | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [NL2Repo-Bench](../domains/coding.md#building-apps-sites-and-programs) | 58% | score as printed in benchmark table; temperature 1.0, top_p 1.0, 64K max new tokens, 1M context; rule- and LLM-based anti-hacking checks | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [ProgramBench](../domains/coding.md#building-apps-sites-and-programs) | 19% | almost-solved rate as printed in benchmark table; Almost Solved | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [SWE-Marathon](../domains/coding.md#building-apps-sites-and-programs) | 42.5% | score as printed in benchmark table; v1.1; Claude Code 2.1.207, max reasoning effort, temperature 1.0, top_p 0.95, 1M context; some anti-cheat checks replaced by LLM inspection | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1614.45 Elo ◦ | arena score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Cybersecurity

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CyberGym](../domains/security.md#vulnerability-reproduction-and-exploitation) | 84.5% | score as printed in benchmark table; Claude Code 2.1.207, max reasoning effort, no web tools, unlimited timeout; single-run Pass@1 over 1,507 tasks, domain whitelist | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [ExploitBench](../domains/security.md#vulnerability-reproduction-and-exploitation) | 54.4% | score as printed in benchmark table; Claude Code 2.1.207, max reasoning effort, no web tools; up to 300 interaction rounds; average coverage over 41 tasks across 3 revisions | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [ExploitGym](../domains/security.md#vulnerability-reproduction-and-exploitation) | 105 tasks | tasks completed within the 2-hour budget; Claude Code 2.1.207, max reasoning effort, no web tools; single-run Pass@1 on 869 tasks; 2-hour budget rescaled by per-model throughput | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |

## Computer Use & Terminal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Terminal-Bench 2.1](../domains/computer-use.md#terminal-and-shell) | 88.2% | score as printed in benchmark table; Claude Code 2.1.207, temperature 1.0, top_p 1, 6h timeout | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [Terminal-Bench 3.0](../domains/computer-use.md#terminal-and-shell) | 28.3% | score as printed in benchmark table; Claude Code 2.1.207, max reasoning effort, 400K context, avg@3, up to 600 turns, 10h timeout, official verifier | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [Terminal-Bench 4.1](../domains/computer-use.md#terminal-and-shell) | 41.2% ◦ | resolution rate; Claude Code; reasoning effort max; ± 3.3% 95% CI | [tbench.ai](https://www.tbench.ai/leaderboard), Aug 14, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AutomationBench](../domains/tool-use.md#enterprise-workflows-and-apis) | 48.2% | score as printed in benchmark table; v1.0.6, with the null-type handling fix | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [Toolathlon (The Tool Decathlon)](../domains/tool-use.md#mcp-servers) | 73% | score as printed in benchmark table; Toolathlon-Verified; official evaluation service, pass@1 averaged over 3 runs | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |

## Long-horizon & AI R&D

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [PostTrainBench](../domains/autonomy.md#open-ended-ai-research) | 39.8% | score as printed in benchmark table; Claude Code 2.1.207, max reasoning effort, temperature 1.0, top_p 1.0, 1M context; weighted average over 3 runs | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [PostTrainBench](../domains/autonomy.md#open-ended-ai-research) | 34.52% ◦ | average; glm-5.3_max; Scaffold: Claude Code | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Vending-Bench 2](../domains/autonomy.md#running-a-business) | 8163.61 USD ◦ | final money balance | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## General Agents

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Agents' Last Exam](../domains/general-agents.md#general-assistants) | 28.5% | score as printed in benchmark table; ALE-CLI; official protocol, Claude Code harness, reasoning effort max, 1M context, 105 tasks | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |

## Games & Simulations

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chess Puzzles](../domains/games.md#puzzles) | 37% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 13, 2026 |

## Knowledge & Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Humanity's Last Exam (HLE)](../domains/reasoning.md#expert-knowledge-exams) | 62.5% | score as printed in benchmark table; with tools; temperature 1.0, top_p 0.95, 300K context with context management; judge GPT-5.6-luna (medium) | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |
| [SimpleBench](../domains/reasoning.md#general-and-commonsense-reasoning) | 66.2% ◦ | AVG@5 score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [OTIS Mock AIME](../domains/math.md#competition-final-answers) | 91.111% ◦ | accuracy (OTIS Mock AIME 2024-2025); max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 24, 2026 |
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 49% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Factuality & Hallucination

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleQA Verified](../domains/factuality.md#short-form-recall-and-abstention) | 41% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 28, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| DTBench | 87.67% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| FrontierMath Tier 4 v2 (Private) | 29.268% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 25, 2026 |
| FrontierMath Tiers 1-3 v2 (Private) | 68.772% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 25, 2026 |
| LMCA | 55.51% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| Mystery Game Puzzles | 33% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 30, 2026 |
| WeirdML | 75.4% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| Z.ai Code Bench (Internal) | 34.5% | score as stated in text; Max effort; in-house benchmark, about 75K output tokens per task | [Zhipu AI](https://z.ai/blog/glm-5.3), Aug 14, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/glm-5-3.json`](../data/scores/glm-5-3.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
