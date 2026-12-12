# Muse Spark 1.2

Meta · released Aug 5, 2026 · [model card](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2) · previous generation

24 scores: 12 reported by Meta, 12 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=muse-spark-1-2)

## Knowledge Work & Enterprise

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [APEX-Agents](../domains/professional.md#cross-occupation-expert-work) | 45.4% ◦ | Pass@1 | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDPval-AA](../domains/professional.md#cross-occupation-expert-work) | 1631 Elo | Elo; GDPval-AA v2; Artificial Analysis Stirrup harness, result produced by Artificial Analysis | [Meta](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2), Aug 5, 2026 |

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 17.714% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 57.407% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [DeepSWE](../domains/coding.md#repository-issues-and-features) | 59.3% | pass@1 (average task success over five attempts), v1.1; Muse Code harness, xhigh reasoning effort; internet blocked except the model endpoint | [Meta](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2), Aug 5, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 11.97% ◦ | score (Mean@5); muse-spark-1.2_xhigh; Harness: proximus | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1534.38 Elo ◦ | arena score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Computer Use & Terminal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Terminal-Bench 2.1](../domains/computer-use.md#terminal-and-shell) | 82.9% | pass@1 (average task success over five attempts); Muse Code harness, xhigh reasoning effort; all 89 tasks of the 2.1 release | [Meta](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2), Aug 5, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [MCP-Atlas](../domains/tool-use.md#mcp-servers) | 90.3% | pass rate; benchmark's own harness and scoring, result produced by Scale AI | [Meta](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2), Aug 5, 2026 |

## Games & Simulations

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chess Puzzles](../domains/games.md#puzzles) | 27% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 13, 2026 |

## Knowledge & Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleBench](../domains/reasoning.md#general-and-commonsense-reasoning) | 74.5% ◦ | AVG@5 score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 43% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Factuality & Hallucination

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleQA Verified](../domains/factuality.md#short-form-recall-and-abstention) | 60.302% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 27, 2026 |

## Multimodal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CharXiv](../domains/multimodal.md#documents-charts-and-ocr) | 87.6% | reasoning questions accuracy; tool-enabled configuration, xhigh reasoning effort, Meta Model API | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| [SimpleVQA](../domains/multimodal.md#general-image-understanding) | 75% | raw accuracy (2,024-question set); tool-enabled configuration, xhigh reasoning effort, Meta Model API | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| [ZeroBench](../domains/multimodal.md#visual-reasoning-and-puzzles) | 54% | pass@5 (share of questions with at least one of five samples correct); tool-enabled configuration, xhigh reasoning effort, Meta Model API | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| Design Arena (Image to Frontend) | 1272 Elo | Design Arena Elo; Design Arena leaderboard, rankings as of August 18, 2026 | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| Design Arena (Image to Website) | 1252 Elo | Design Arena Elo; Design Arena leaderboard, rankings as of August 18, 2026 | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| Design Arena (Video to Website) | 1279 Elo | Design Arena Elo; Design Arena leaderboard, rankings as of August 18, 2026 | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| DTBench | 94.67% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| LMCA | 48.35% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| Meta Internal Coding Bench | 70.6% | percent resolved (pass@1); 440 tasks from Meta internal pull requests; internal agentic harness, two attempts per task; internal benchmark | [Meta](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2), Aug 5, 2026 |
| Multimodal Intelligence Score (Meta aggregate) | 72% | equal-weight average of ten benchmark scores; with tools, xhigh reasoning effort | [Meta](https://research.meta.ai/blog/multimodal-intelligence-of-muse-spark-1-2), Aug 20, 2026 |
| WeirdML | 60.38% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/muse-spark-1-2.json`](../data/scores/muse-spark-1-2.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
