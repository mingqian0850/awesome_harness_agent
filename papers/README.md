# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-12-13 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347) | 2026-12-10 | cs.CV | Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. |
| 2 | [Understanding Business Values and Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance](https://arxiv.org/abs/2612.16198) | 2026-12-10 | cs.CY | The shift from reactive Generative AI models to autonomous Agentic AI offers a fundamental change in Information Systems practice. |
| 3 | [ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching](https://arxiv.org/abs/2612.12987) | 2026-12-08 | cs.AI | Autoregressive LLM agents decode one action at a time, yet their next-token objective never asks the representation to encode whether future actions… |
| 4 | [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071) | 2026-12-10 | cs.RO | Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation. |
| 5 | [Reliability Must Be A Protocol-Level Requirement of the Agentic Web](https://arxiv.org/abs/2612.16953) | 2026-12-10 | cs.AI | Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standar… |
| 6 | [Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities](https://arxiv.org/abs/2612.12438) | 2026-12-08 | physics.acc-ph | Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large expe… |
| 7 | [Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices](https://arxiv.org/abs/2612.16737) | 2026-12-10 | cs.CR | In the hands of an expert, fault-injection attacks turn deliberate physical faults into a device's cryptographic key. |
| 8 | [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](https://arxiv.org/abs/2612.15487) | 2026-12-09 | cs.CV | Frontier coding agents such as GPT-6 Astra can now write a whole room as a Blender program, which makes them a promising route to real-to-sim (Real2S… |
| 9 | [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](https://arxiv.org/abs/2612.15347) | 2026-12-09 | cs.AI | Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning… |
| 10 | [Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement](https://arxiv.org/abs/2612.15230) | 2026-12-09 | cs.AI | A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvem… |
| 11 | [Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control](https://arxiv.org/abs/2612.14289) | 2026-12-09 | cs.CR | Autonomous AI agents deployed in enterprises hold valid credentials, operate inside organizational trust boundaries, and execute consequential action… |
| 12 | [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](https://arxiv.org/abs/2612.16328) | 2026-12-10 | cs.AI | Continual self-improvement requires agents to use accumulated experience on subsequent tasks, yet failures may arise from limited executor capability… |
| 13 | [Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification](https://arxiv.org/abs/2612.14537) | 2026-12-09 | cs.IR | As AI-assisted writing becomes common, checking whether cited sources truly support scientific claims is increasingly important. |
| 14 | [DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents](https://arxiv.org/abs/2612.14029) | 2026-12-08 | cs.AI | As Large Language Model (LLM) agents become capable of carrying out complex scientific tasks with tools, they also raise the potential risk of misuse… |
| 15 | [MaxSail: Navigating the Sea of Web Information with Agentic Search](https://arxiv.org/abs/2612.12367) | 2026-12-08 | cs.AI | We present MaxSail, an agentic search system for sustained, evidence-grounded open-web research. |
| 16 | [ASSAY: Testing Harness Edits Where the Agent Fails](https://arxiv.org/abs/2612.17171) | 2026-12-10 | cs.LG | Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. |
| 17 | [AgentsOS: A Bare-Metal Rust OS Kernel for Multi-Agent Systems](https://arxiv.org/abs/2612.15688) | 2026-12-09 | cs.OS | AI agents are evolving from single assistants into large teams of cooperating workers sharing one machine. |
| 18 | [ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis](https://arxiv.org/abs/2612.14245) | 2026-12-09 | cs.AI | System logs provide critical observability into modern software environments, yet extracting actionable insights is increasingly impeded by the rigid… |
| 19 | [Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?](https://arxiv.org/abs/2612.14010) | 2026-12-08 | cs.CL | Recent advances in automatic harness optimization have enabled agents to improve not only their task-solving harnesses but also the mechanisms that i… |
| 20 | [Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330) | 2026-12-08 | cs.SE | Natural language visualization (NL2Vis) systems increasingly answer a request by generating chart code, yet generated code does not always run, and c… |
| 21 | [AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289) | 2026-12-08 | cs.RO | Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requ… |
| 22 | [ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://arxiv.org/abs/2612.17287) | 2026-12-10 | cs.CL | Multilingual automatic speech recognition (ASR) models now cover a wide range of languages, but adapting them to a specific low-resource language sti… |
| 23 | [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](https://arxiv.org/abs/2612.16954) | 2026-12-10 | cs.AI | Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. |
| 24 | [UNAGI: An Operational Framework for Measuring Developer Performance in Agentic Coding](https://arxiv.org/abs/2612.16094) | 2026-12-10 | cs.SE | Evaluating agentic software engineering requires measuring how engineers specify goals, coordinate agents, and verify results, not just the code an a… |
| 25 | [Agentic Skill Attribution via Causal Graph Discovery](https://arxiv.org/abs/2612.15898) | 2026-12-09 | cs.AI | As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modula… |
| 26 | [Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation](https://arxiv.org/abs/2612.15895) | 2026-12-09 | cs.LG | Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over refe… |
| 27 | [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307) | 2026-12-09 | cs.AI | Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, con… |
| 28 | [HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.15249) | 2026-12-09 | cs.AI | Recursive self-improvement allows agents to automate part of harness design by revising the software that governs how they act. |
| 29 | [From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era](https://arxiv.org/abs/2612.14701) | 2026-12-09 | cs.AI | Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning,… |
| 30 | [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684) | 2026-12-08 | cs.CL | We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. |

## 📂 历史归档
- [2026-12-13](archive/2026-12-13.md)
- [2026-12-06](archive/2026-12-06.md)
- [2026-11-29](archive/2026-11-29.md)
- [2026-11-22](archive/2026-11-22.md)
- [2026-11-15](archive/2026-11-15.md)
- [2026-11-08](archive/2026-11-08.md)
- [2026-11-01](archive/2026-11-01.md)
- [2026-10-25](archive/2026-10-25.md)
- [2026-10-18](archive/2026-10-18.md)
- [2026-10-11](archive/2026-10-11.md)
- [2026-10-04](archive/2026-10-04.md)
- [2026-09-28](archive/2026-09-28.md)
- [2026-09-27](archive/2026-09-27.md)
- [2026-09-21](archive/2026-09-21.md)
- [2026-09-20](archive/2026-09-20.md)
- [2026-09-14](archive/2026-09-14.md)
- [2026-09-13](archive/2026-09-13.md)
- [2026-09-06](archive/2026-09-06.md)
- [2026-08-30](archive/2026-08-30.md)
- [2026-08-23](archive/2026-08-23.md)
- [2026-08-20](archive/2026-08-20.md)
- [2026-08-15](archive/2026-08-15.md)
