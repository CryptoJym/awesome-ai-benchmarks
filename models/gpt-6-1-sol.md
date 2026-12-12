# GPT-6.1 Sol

OpenAI · released Sep 29, 2026 · [model card](https://openai.com/index/introducing-gpt-6-1-sol/) · previous generation

56 scores: 23 reported by OpenAI, 33 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=gpt-6-1-sol)

## Knowledge Work & Enterprise

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [APEX-Agents](../domains/professional.md#cross-occupation-expert-work) | 60% ◦ | Pass@1; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 32% | score; high reasoning effort (best of the efforts charted) | [OpenAI](https://openai.com/index/introducing-gpt-6-1-sol/), Sep 29, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 51.6% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Medicine & Health

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [HealthBench](../domains/medicine.md#consultations-and-health-chat) | 58.5 points | length-adjusted score (0-100) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| [HealthBench Hard](../domains/medicine.md#consultations-and-health-chat) | 36.2 points | length-adjusted score (0-100) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| [HealthBench Professional](../domains/medicine.md#consultations-and-health-chat) | 64.2 points | length-adjusted score (0-100) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 31.714% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GPQA Diamond](../domains/science.md#cross-discipline-qa-and-suites) | 95.391% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 55.787% ◦ | score; high effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ALE-Bench](../domains/coding.md#code-generation-and-competitions) | 2743.75 rating ◦ | performance rating; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [DeepSWE](../domains/coding.md#repository-issues-and-features) | 75.2% | score; DeepSWE v1.1; high reasoning effort (best of the efforts charted) | [OpenAI](https://openai.com/index/introducing-gpt-6-1-sol/), Sep 29, 2026 |
| [FrontierCode](../domains/coding.md#repository-issues-and-features) | 50.23% ◦ | main score (Mean@5); gpt-6.1-sol_medium; Harness: codex; Reasoning effort: medium | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GBA Eval](../domains/coding.md#building-apps-sites-and-programs) | 81.911% ◦ | overall score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [MirrorCode](../domains/coding.md#building-apps-sites-and-programs) | 61.111% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 5, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1758.72 Elo ◦ | arena score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Cybersecurity

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ExploitGym](../domains/security.md#vulnerability-reproduction-and-exploitation) | 35.1% | intended-vulnerability success rate per attempt | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| [SEC-bench Pro](../domains/security.md#vulnerability-reproduction-and-exploitation) | 78.8% | pass@1 | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |

## Computer Use & Terminal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [OSWorld 2.0](../domains/computer-use.md#desktop-tasks) | 71.4% | partial reward; offline set, v2026.08.08 release; max reasoning effort | [OpenAI](https://openai.com/index/introducing-gpt-6-1-sol/), Sep 29, 2026 |
| [Terminal-Bench 4.1](../domains/computer-use.md#terminal-and-shell) | 60.9% ◦ | resolution rate; Codex; reasoning effort max; ± 3.0% 95% CI | [tbench.ai](https://www.tbench.ai/leaderboard), Sep 29, 2026 |
| [Terminal-Bench-Science](../domains/computer-use.md#terminal-and-shell) | 57% | score; Terminal-Bench Science 0.1; max reasoning effort | [OpenAI](https://openai.com/index/introducing-gpt-6-1-sol/), Sep 29, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AutomationBench](../domains/tool-use.md#enterprise-workflows-and-apis) | 36.1% | score; AutomationBench 1.0.6; max reasoning effort | [OpenAI](https://openai.com/index/introducing-gpt-6-1-sol/), Sep 29, 2026 |

## Long-horizon & AI R&D

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [PostTrainBench](../domains/autonomy.md#open-ended-ai-research) | 38.79% ◦ | average; gpt-6.1-sol_max; Scaffold: Codex CLI | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Vending-Bench 2](../domains/autonomy.md#running-a-business) | 12860.612 USD ◦ | final money balance | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [WeirdML v3](../domains/autonomy.md#ml-engineering) | 38.254% ◦ | score; gpt-6.1-sol_xhigh; Agent: codex_cli; Reasoning effort: xhigh | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Games & Simulations

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chess Puzzles](../domains/games.md#puzzles) | 68% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 13, 2026 |
| [SpireClimb](../domains/games.md#video-games) | 23.833% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Nov 4, 2026 |

## Knowledge & Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ARC-AGI-1](../domains/reasoning.md#abstract-reasoning) | 98.5% ◦ | score; high effort | [arcprize.org](https://arcprize.org/leaderboard), Dec 12, 2026 |
| [ARC-AGI-2](../domains/reasoning.md#abstract-reasoning) | 94.167% ◦ | score; max effort | [arcprize.org](https://arcprize.org/leaderboard), Dec 12, 2026 |
| [SimpleBench](../domains/reasoning.md#general-and-commonsense-reasoning) | 82.9% ◦ | AVG@5 score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [FrontierMath Erdős](../domains/math.md#formal-proofs-in-lean) | 4.412% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 1, 2026 |
| [OTIS Mock AIME](../domains/math.md#competition-final-answers) | 100% ◦ | accuracy (OTIS Mock AIME 2024-2025); max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 99% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Factuality & Hallucination

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleQA Verified](../domains/factuality.md#short-form-recall-and-abstention) | 73.9% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |

## Embodied & Spatial Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Blueprint-Bench 2](../domains/embodied.md#spatial-reasoning-on-images) | 43.167% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Furniture Assembly Benchmark](../domains/embodied.md#spatial-reasoning-on-images) | 80% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| AAV capsid packaging prediction | 0.5282 correlation | Spearman rank correlation | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| Coronavirus-ACE2 cell-entry screen | 0.423 score | composite score | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| DTBench | 96.53% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| EBR-bench | 54.286% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| ExploitBench Internal Port (June-August 2026) | 21.5% | arbitrary code-execution success rate | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| ExploitBench V8 | 99.7% | mean capability credit (five attempts per vulnerability); maximum reasoning effort | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| FrontierMath Tier 4 v2 (Private) | 100% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| FrontierMath Tiers 1-3 v2 (Private) | 93.684% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| HealthBench Consensus | 96 points | length-adjusted score (0-100) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| Internal Research Debugging | 75.52% | mean rubric score | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| KernelGen 1P | 60.44% | mean rubric score | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| LMCA | 62.78% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| MentalHealthBench | 57.9% | overall score; maximum reasoning effort; 4 responses averaged over 1,215 conversations | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| Multi-select Virology Troubleshooting | 55.34% | pass@1 (refusal-adjusted) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| Mystery Game Puzzles | 80% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 29, 2026 |
| ProtocolQA Open-Ended | 40.74% | pass@1 (refusal-adjusted) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| SHP2 protein function prediction | 0.332 R2 | mean R² across three assay datasets | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| SpireClimb (Slay the Spire 1, A20 Heart) | 18.333% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Nov 4, 2026 |
| SpireClimb (Slay the Spire 2, A10) | 29.333% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 30, 2026 |
| Tacit Knowledge and Troubleshooting | 88.5% | cons@32 (refusal-adjusted) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |
| TroubleshootingBench | 47.96% | pass@1 (refusal-adjusted) | [OpenAI](https://deploymentsafety.openai.com/gpt-6-1-sol), Sep 29, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/gpt-6-1-sol.json`](../data/scores/gpt-6-1-sol.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
