# Qwen3.8-Max

Alibaba Qwen · released Aug 3, 2026 · [model card](https://qwen.ai/blog?id=qwen3.8) · previous generation

100 scores: 83 reported by Alibaba Qwen, 17 measured independently. [All models](../README.md#by-model) · [Compare on the site](https://frontiermining.ai/bench/?view=model&prev=1&models=qwen3-8-max)

## Knowledge Work & Enterprise

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [$OneMillion-Bench](../domains/professional.md#cross-occupation-expert-work) | 52.5% | expert score; judged by gemini-3.1-pro-preview | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [APEX-Agents](../domains/professional.md#cross-occupation-expert-work) | 63.3% ◦ | Pass@1 | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GDP.pdf](../domains/professional.md#documents-spreadsheets-and-data) | 42.8% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [JobBench](../domains/professional.md#cross-occupation-expert-work) | 53.4% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [PRBench](../domains/professional.md#cross-occupation-expert-work) | 57.6% | reported score; Legal split (PRBench-Legal) | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Law

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [PLawBench](../domains/law.md#client-advice-and-consultation) | 73.2% | reported score; judged by gemini-3.1-pro-preview | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Medicine & Health

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [HealthBench](../domains/medicine.md#consultations-and-health-chat) | 60.2% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [MedXpertQA](../domains/medicine.md#diagnosis-and-clinical-reasoning) | 80.4% | reported score; MM (multimodal) subset | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Science & Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [CritPt](../domains/science.md#physics) | 20% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [GPQA Diamond](../domains/science.md#cross-discipline-qa-and-suites) | 92.6% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [GPQA Diamond](../domains/science.md#cross-discipline-qa-and-suites) | 92.677% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 4, 2026 |
| [HiPhO](../domains/science.md#physics) | 90% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [PhyX](../domains/science.md#scientific-image-reasoning) | 83.5% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [SciCode](../domains/science.md#literature-and-research-coding) | 53.241% ◦ | score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Software Engineering

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Android Bench](../domains/coding.md#repository-issues-and-features) | 75.1% | avg@3; 95-task public subset | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [DeepSWE](../domains/coding.md#repository-issues-and-features) | 56.6% | reported score; v1.1; best of Claude Code and mini-SWE-agent harnesses, temp=1.0, top_p=0.95, 256K context | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 73.5% | reported score; Claude Code harness | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [FrontierSWE](../domains/coding.md#building-apps-sites-and-programs) | 15.809% ◦ | score (Mean@5); qwen3.8-max_xhigh; Harness: proximus | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| [MirrorCode](../domains/coding.md#building-apps-sites-and-programs) | 52.222% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 21, 2026 |
| [NL2Repo-Bench](../domains/coding.md#building-apps-sites-and-programs) | 55.9% | reported score; Claude Code harness; repository-fetching Bash commands disabled | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [SWE-Bench Pro](../domains/coding.md#repository-issues-and-features) | 67.7% | resolved rate; Claude Code harness, temp=1.0, top_p=0.95, 256K context; problematic tasks corrected (refined benchmark) | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Vision2Web](../domains/coding.md#building-apps-sites-and-programs) | 69% | reported score; average of frontend, webpage and website categories; Claude Code harness; gpt-5.4-2026-03-05 judge | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [WebDev Arena](../domains/coding.md#building-apps-sites-and-programs) | 1670.58 Elo ◦ | arena score | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Computer Use & Terminal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [MobileWorld](../domains/computer-use.md#mobile-apps) | 77.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [OSWorld 2.0](../domains/computer-use.md#desktop-tasks) | 19.4% | binary score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [OSWorld-Verified](../domains/computer-use.md#desktop-tasks) | 86.1% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [RecreationBench](../domains/computer-use.md#desktop-tasks) | 51.7% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [ScreenSpot-Pro](../domains/computer-use.md#gui-grounding) | 84.5% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Terminal-Bench 2.1](../domains/computer-use.md#terminal-and-shell) | 86.6% | avg@10; Claude Code harness, 5-hour timeout, max_tokens=131,072 | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Web Browsing & Deep Research

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [WebArena-Verified](../domains/web.md#web-navigation) | 66.8% | reported score; official WebArena grader within the OSWorld scaffold | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [WideSearch](../domains/web.md#wide-entity-search) | 81.9% | average item-F1; Qwen-Agent harness, average over 4 runs | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Tool Use & MCP

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [AutomationBench](../domains/tool-use.md#enterprise-workflows-and-apis) | 27.3% | Pass@1; 600-task public subset | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Toolathlon (The Tool Decathlon)](../domains/tool-use.md#mcp-servers) | 72.5% | Pass@1; Toolathlon Verified | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Long-horizon & AI R&D

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [MLS-Bench](../domains/autonomy.md#open-ended-ai-research) | 41% | reported score; MLS-Bench-Lite; Claude Code, 5-hour timeout, max_tokens=131,072 | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [PaperBench](../domains/autonomy.md#paper-replication) | 93% | reported score; BasicAgent setting, Code-Dev mode, judged by Claude Opus 4.6, average of 3 runs (max 12 hours per run) | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## General Agents

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Agents' Last Exam](../domains/general-agents.md#general-assistants) | 52.4% | score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Claw-Eval](../domains/general-agents.md#personal-and-work-assistants) | 77.2% | Pass@3; ClawEval-MM (multimodal), 3 trials | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [SkillsBench](../domains/general-agents.md#general-assistants) | 70.2% | reported score; SkillsBench v1.1, 87 tasks, average of 3 runs per task; Qwen models on OpenCode | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Games & Simulations

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Chess Puzzles](../domains/games.md#puzzles) | 46% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Oct 13, 2026 |

## Knowledge & Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [Humanity's Last Exam (HLE)](../domains/reasoning.md#expert-knowledge-exams) | 43.6% | reported score; no tools | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Math

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [OTIS Mock AIME](../domains/math.md#competition-final-answers) | 99.444% ◦ | accuracy (OTIS Mock AIME 2024-2025); xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 4, 2026 |
| [ProofBench](../domains/math.md#proof-grading-and-verification) | 58% ◦ | accuracy | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |

## Factuality & Hallucination

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [SimpleQA Verified](../domains/factuality.md#short-form-recall-and-abstention) | 45.8% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 27, 2026 |

## Long Context & Memory

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [LongBench v2](../domains/long-context.md#multi-task-suites) | 66.3% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [OpenAI-MRCR](../domains/long-context.md#retrieval-and-extraction) | 92.9% | reported score; MRCR v2, 256K context, 8-needle | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Multimodal

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [BabyVision](../domains/multimodal.md#visual-reasoning-and-puzzles) | 82% | reported score; without code interpreter | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [CharXiv](../domains/multimodal.md#documents-charts-and-ocr) | 88.4% | reported score; reasoning questions (RQ), without code interpreter | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [LVBench](../domains/multimodal.md#video-and-audio-visual) | 81.8% | reported score; without memory system | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [MMMU-Pro](../domains/multimodal.md#general-image-understanding) | 82.3% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [MMVU](../domains/multimodal.md#video-and-audio-visual) | 82.4% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [SimpleVQA](../domains/multimodal.md#general-image-understanding) | 75% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Video-MME](../domains/multimodal.md#video-and-audio-visual) | 90.4% | reported score; with subtitles | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Video-MME-v2](../domains/multimodal.md#video-and-audio-visual) | 68.3% | reported score; with subtitles | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [Video-MMMU](../domains/multimodal.md#video-and-audio-visual) | 88.7% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [WorldVQA](../domains/multimodal.md#general-image-understanding) | 53.2% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| [ZeroBench](../domains/multimodal.md#visual-reasoning-and-puzzles) | 24% | Pass@5; without code interpreter | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Instruction Following & Chat

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [IFBench](../domains/instruction-chat.md#verifiable-constraints) | 82.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Embodied & Spatial Reasoning

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| [ERQA](../domains/embodied.md#physical-and-robot-reasoning) | 77.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

## Not on the list yet

| Benchmark | Score | Setting | Source |
|---|---:|---|---|
| AndroidWorld | 85.3% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| CC-OCR-Bench-V2 | 79.6% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| COCO | 78.7 score | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| CountQA | 82.4% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| CoWorkBench | 74.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| Dense 200 | 87 score | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| DTBench | 92% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| E-Commerce Bench | 416252 CNY | final total balance; 365-day simulation, ¥100,000 starting capital | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| EgoLife | 80.3% | reported score; with memory system built with Qwen-MM-Plugins | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| FrontierMath Tier 4 v2 (Private) | 46.341% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 4, 2026 |
| FrontierMath Tiers 1-3 v2 (Private) | 74.737% ◦ | accuracy; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 4, 2026 |
| HLE-VL | 52.2% | reported score; with tools (code interpreter and search) | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| LingoQA | 84.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| LMCA | 46.24% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Dec 12, 2026 |
| LogicVista | 91.9% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| MADQA | 91.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| MathVision | 95.2% | reported score; without code interpreter | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| MLVU | 90.8% | M-Avg | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| MMStar | 85.9% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| MTVQA | 56.6% | reported score; test set | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| Mystery Game Puzzles | 38% ◦ | score; xhigh effort | [epoch.ai](https://epoch.ai/benchmarks), Aug 5, 2026 |
| OCR-Bench-V2 | 74.2% | reported score; English | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| OmniDocBench 1.5 | 92.1% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| Parametric CAD Bench | 91.5% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| PerceptionBench | 63.5% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| PMC-VQA | 66.2% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| PresentBench | 79.6% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenBlenderBench | 69.9% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenQoderBench | 58.4% | avg@5; Claude Code harness, 6-hour timeout, max_tokens=32,768, temperature=1.0, 256K context | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenReactBench | 1724 Elo | BT/Elo rating; Claude Code harness; auto-render plus multimodal judge | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenSVGBench | 1713 Elo | BT/Elo rating; auto-render plus multimodal judge | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenSWEBench | 80.7% | avg@3; Claude Code harness, 8-hour timeout, max_tokens=32,768, temperature=1.0, 256K context | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| QwenVisualOffice | 44.6% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| RealWorldQA | 88% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| RefAdv-S | 80.2% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| SLAKE | 90.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| SURDS | 77.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| TVBench | 81.9% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| VideoDR | 73.2% | reported score; with search tool | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| VisFactor | 60.8% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| VLMsAreBiased | 88.3% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |
| WorkSpaceBench | 67.7% | reported score | [Alibaba Qwen](https://qwen.ai/blog?id=qwen3.8), Aug 3, 2026 |

◦ measured independently, not by the lab. Found a wrong or missing score? Edit [`data/scores/qwen3-8-max.json`](../data/scores/qwen3-8-max.json); see [CONTRIBUTING.md](../CONTRIBUTING.md).
