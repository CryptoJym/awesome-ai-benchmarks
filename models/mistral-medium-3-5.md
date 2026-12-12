# Mistral Medium 3.5

Mistral AI · released Apr 29, 2026 · [model card](https://mistral.ai/news/vibe-remote-agents-mistral-medium-3-5) · previous generation

16 scores: 7 reported by Mistral AI, 9 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=mistral-medium-3-5)

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 0% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 40.162% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ALE-Bench](../domains/coding.md#code-generation-and-competitions) | 763.98 rating ◦ | performance rating | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [FrontierCode](../domains/coding.md#repository-issues-and-features) | 8% ◦ | main score (Mean@5); mistral-medium-2604; Harness: devin-cli; Reasoning effort: none | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [SWE-bench Verified](../domains/coding.md#repository-issues-and-features) | 77.6% | score; maximum reasoning settings; self-reported | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1264.92 Elo ◦ | arena score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Web Browsing & Deep Research

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [BrowseComp](../domains/web.md#agentic-search) | 48.6% | score; maximum reasoning settings; context management with a discard-all strategy at 100k tokens; self-reported | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [τ³-bench](../domains/tool-use.md#customer-service) | 91.4% | score (Telecom domain); maximum reasoning settings; user simulator gpt-5.2 at reasoning_effort low, 4 trials | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AIME 2025](../domains/math.md#competition-final-answers) | 86.3% | avg@16; maximum reasoning settings | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |
| [BeyondAIME](../domains/math.md#competition-final-answers) | 66.9% | avg@16; maximum reasoning settings | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 9% ◦ | accuracy; high effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Instruction Following & Chat

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [IFBench](../domains/instruction-chat.md#verifiable-constraints) | 69% | score; maximum reasoning settings | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| Collie | 95.8% | score; maximum reasoning settings | [Mistral AI](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B), Apr 29, 2026 |
| DTBench | 75.47% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| LMCA | 26.06% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| WeirdML | 43.71% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/mistral-medium-3-5.json`](../data/scores/mistral-medium-3-5.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
