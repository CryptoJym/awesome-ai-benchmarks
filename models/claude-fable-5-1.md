# Claude Fable 5.1

Anthropic · released Sep 1, 2026 · [model card](https://www.anthropic.com/claude-fable-and-mythos-5-1) · previous generation

66 scores: 30 reported by Anthropic, 36 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=claude-fable-5-1)

## Knowledge Work & Enterprise

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AA-Briefcase](../domains/professional.md#consulting-and-management) | 1694 Elo | Elo; max effort, run by Artificial Analysis | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [APEX-Agents](../domains/professional.md#cross-occupation-expert-work) | 68.6% ◦ | Pass@1 | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 85.4% | mean criteria pass rate; no tools, max effort, 100 prompts, mean of 5 runs, Opus 4.7 judge | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 49.4% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDPval-AA](../domains/professional.md#cross-occupation-expert-work) | 1853 Elo | Elo; GDPval-AA v2, max effort, run by Artificial Analysis | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| [OfficeQA](../domains/professional.md#documents-spreadsheets-and-data) | 80.2% | accuracy; agentic, documents as extracted text, code execution, public API with production safeguards | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [OfficeQA Pro](../domains/professional.md#documents-spreadsheets-and-data) | 69% | accuracy; 133-question subset, agentic, documents as extracted text, public API with production safeguards | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [Remote Labor Index](../domains/professional.md#cross-occupation-expert-work) | 17.92% ◦ | automation rate | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Law

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Legal Agent Benchmark (LAB)](../domains/law.md#legal-agents-and-practice) | 16.7% | all-pass rate; held-out 120 problems, xhigh effort, run by Artificial Analysis | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Medicine & Health

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [HealthBench](../domains/medicine.md#consultations-and-health-chat) | 66.7% | raw score; max effort, Opus 4.8 grader, safety classifiers on, 5 trials | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [HealthBench Professional](../domains/medicine.md#consultations-and-health-chat) | 62.1% | length-adjusted score; max effort, Opus 4.8 grader, safety classifiers on, 5 trials | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 31.143% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 63.079% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ALE-Bench](../domains/coding.md#code-generation-and-competitions) | 2143.2 rating ◦ | performance rating; high effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [DeepSWE](../domains/coding.md#repository-issues-and-features) | 67.4% | average score; DeepSWE v1.1 (113 tasks), mean of 5 trials, max effort | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [FrontierCode](../domains/coding.md#repository-issues-and-features) | 50.9% | overall score; FrontierCode 1.1 Main, medium effort | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [FrontierCode](../domains/coding.md#repository-issues-and-features) | 50.91% ◦ | main score (Mean@5); claude-fable-5-1_medium; Harness: claude-code; Reasoning effort: medium | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 56.291% ◦ | score (Mean@5); claude-fable-5-1_max; Harness: proximus | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [MirrorCode](../domains/coding.md#building-apps-sites-and-programs) | 93.333% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 9, 2026 |
| [ProgramBench](../domains/coding.md#building-apps-sites-and-programs) | 87.6% | hidden-test pass rate; 166 golden tasks, mini-swe-agent harness, no six-hour limit, up to 1M context | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [SWE-bench Multilingual](../domains/coding.md#repository-issues-and-features) | 89.1% | resolved rate; 300 problems, 9 languages, mean of 5 trials, max effort | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [SWE-bench Multimodal](../domains/coding.md#repository-issues-and-features) | 54.7% | resolved rate; mean of 5 trials, max effort | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [SWE-Bench Pro](../domains/coding.md#repository-issues-and-features) | 81.2% | resolved rate; mean of 5 trials, max effort | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1758.05 Elo ◦ | arena score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Computer Use & Terminal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [OSWorld 2.0](../domains/computer-use.md#desktop-tasks) | 77.9% | partial score; authors' August 2026 task release, max effort, Pass@1 averaged over 5 runs, production safeguards on | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| [Terminal-Bench 4.0](../domains/computer-use.md#terminal-and-shell) | 55.8% | task success rate; 66 tasks, Claude Code --bare, max effort, 15 trials/task, production safeguards on | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| [Terminal-Bench 4.1](../domains/computer-use.md#terminal-and-shell) | 57.6% ◦ | resolution rate; Claude Code; reasoning effort xhigh; ± 3.3% 95% CI | [tbench.ai](https://www.tbench.ai/leaderboard), Sep 1, 2026 |
| [Terminal-Bench-Science](../domains/computer-use.md#terminal-and-shell) | 52.6% | task success rate; Terminal-Bench-Science 0.1, Claude Code --bare, max effort, 10 trials/task | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |

## Web Browsing & Deep Research

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [DRACO](../domains/web.md#deep-research-reports) | 87.7% | normalized rubric score; max effort, 980k-token budget, web search, web fetch, code execution, Opus 4.6 judge | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AutomationBench](../domains/tool-use.md#enterprise-workflows-and-apis) | 31.4% | pass rate; max effort, Zapier leaderboard (private held-out set), production safeguards on | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| [Toolathlon (The Tool Decathlon)](../domains/tool-use.md#mcp-servers) | 77.8% | Pass@1; Toolathlon-Verified (108 tasks), internal harness, max effort, avg of 3 trials, safety classifiers and refusal fallback on | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Long-horizon & AI R&D

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [PostTrainBench](../domains/autonomy.md#open-ended-ai-research) | 44.65% ◦ | average; claude-fable-5-1_max; Scaffold: Claude Code | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Vending-Bench 2](../domains/autonomy.md#running-a-business) | 5421.557 USD ◦ | final money balance | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [WeirdML v3](../domains/autonomy.md#ml-engineering) | 25.97% ◦ | score; claude-fable-5-1_xhigh; Agent: claude_code; Reasoning effort: xhigh | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Games & Simulations

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chess Puzzles](../domains/games.md#puzzles) | 48% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 13, 2026 |
| [SpireClimb](../domains/games.md#video-games) | 2% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Nov 5, 2026 |

## Knowledge & Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ARC-AGI-1](../domains/reasoning.md#abstract-reasoning) | 97.5% | verified score; max effort, semi-private set, reported by ARC Prize Foundation | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [ARC-AGI-1](../domains/reasoning.md#abstract-reasoning) | 97.5% ◦ | score; max effort | [arcprize.org](https://arcprize.org/leaderboard), Dec 12, 2026 |
| [ARC-AGI-2](../domains/reasoning.md#abstract-reasoning) | 90% | verified score; max effort, semi-private set, reported by ARC Prize Foundation | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [ARC-AGI-2](../domains/reasoning.md#abstract-reasoning) | 90% ◦ | score; max effort | [arcprize.org](https://arcprize.org/leaderboard), Dec 12, 2026 |
| [ForecastBench](../domains/reasoning.md#forecasting) | 65.8 score ◦ | overall score; medium effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Humanity's Last Exam (HLE)](../domains/reasoning.md#expert-knowledge-exams) | 65% | accuracy; with tools (web search, web fetch, programmatic tool calling, code execution), thinking set to auto, 1M total tokens | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| [SimpleBench](../domains/reasoning.md#general-and-commonsense-reasoning) | 86.6% ◦ | AVG@5 score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [FrontierMath Erdős](../domains/math.md#formal-proofs-in-lean) | 0% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |
| [OTIS Mock AIME](../domains/math.md#competition-final-answers) | 100% ◦ | accuracy (OTIS Mock AIME 2024-2025); max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 100% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Factuality & Hallucination

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleQA Verified](../domains/factuality.md#short-form-recall-and-abstention) | 70.8% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |

## Multimodal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chartography](../domains/multimodal.md#documents-charts-and-ocr) | 42.6% | score; no tools, max effort, 5 runs | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Multilingual

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Global-MMLU](../domains/multilingual.md#knowledge-exams) | 94% | average accuracy; 42 languages, max effort, single trial, no tools | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| [MILU](../domains/multilingual.md#knowledge-exams) | 93% | average accuracy; 11 languages, max effort, 5 trials, no tools | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |

## Embodied & Spatial Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Blueprint-Bench 2](../domains/embodied.md#spatial-reasoning-on-images) | 41.866% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [Furniture Assembly Benchmark](../domains/embodied.md#spatial-reasoning-on-images) | 70% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 10, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| BenchCAD Vision2Code | 0.843 IoU | voxel IoU; 1,000-file subset, with tools, max effort, mean of 5 runs | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| CritPT-Corrected | 88.4% | Pass@1 (strict pass rate); max effort, with tools, averaged over 16 attempts, Opus 4.8 judge | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| CursorBench 3.2.0 | 73.4% | score; max effort, Cursor production harness, measured and reported by Cursor | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), Sep 1, 2026 |
| DTBench | 97.6% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| EBR-bench | 57.143% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 8, 2026 |
| FrontierMath Tier 4 v2 (Private) | 87.805% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |
| FrontierMath Tiers 1-3 v2 (Private) | 90.175% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |
| FrontierSWE v2 | 0.57 score | mean score over 5 trials (0 to 1 scale); max effort, Proximal harness | [Anthropic](https://assets.claude.com/0339e6a7c5c7b87f5c07798616dc32c215d14235.pdf), Sep 1, 2026 |
| GeoBench | 84% ◦ | ACW country accuracy; claude-fable-5-1_high; Tools: None | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| LMCA | 65.46% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| Mystery Game Puzzles | 58% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 1, 2026 |
| SpireClimb (Slay the Spire 1, A20 Heart) | 0% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Nov 5, 2026 |
| SpireClimb (Slay the Spire 2, A10) | 4% ◦ | score; max effort | [epoch.ai](https://epoch.ai/benchmarks), Sep 25, 2026 |
| WeirdML | 92.9% ◦ | accuracy; max effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/claude-fable-5-1.json`](../data/scores/claude-fable-5-1.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
