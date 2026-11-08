# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-11-08 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [HarnessFlow: MCTS-Guided Harness Optimization for LLM Agents](https://arxiv.org/abs/2611.06254) | 2026-11-04 | cs.AI | The performance of large language model (LLM) agents depends on both the underlying model and the harness that governs interaction with tools and the… |
| 2 | [MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents](https://arxiv.org/abs/2611.07689) | 2026-11-05 | cs.AI | Large language model agents are increasingly deployed through the Model Context Protocol (MCP), which allows them to discover and invoke tools across… |
| 3 | [The Two-Ledger Model: Transaction-Grain Cost Accounting for Multi-Agent AI Systems Across Clouds, Models, and Systems of Record](https://arxiv.org/abs/2611.06989) | 2026-11-04 | cs.AI | Enterprises run business transactions through multi-agent AI systems spanning clouds, large language models (LLMs), orchestration harnesses, and syst… |
| 4 | [VirtualTrialHarness: Coordinating Agentic Operationalization of Virtual Trial Protocols Across Complex Clinical Schemas](https://arxiv.org/abs/2611.05551) | 2026-11-03 | cs.AI | Virtual trials use routinely collected clinical data to evaluate treatment strategies, but translating a study protocol into an executable analysis r… |
| 5 | [SLATE: A Large-Scale Benchmark for Long-Horizon API Selection in E-commerce Tool Use](https://arxiv.org/abs/2611.03982) | 2026-11-02 | cs.CL | Enterprises increasingly want LLM agents to automate standard operating procedures over their software stacks -- mapping each step of a procedure to… |
| 6 | [The Harness Is the Model: Agent Scaffolding Changes a Fixed LLM's Compliance with Banking Conduct Rules, Unevenly Across Models](https://arxiv.org/abs/2611.06116) | 2026-11-04 | cs.CL | Banks validate language models, but they deploy systems: a model inside a harness that decides what it sees, which tools it can call and who checks i… |
| 7 | [AgenticFinBench: Benchmarking Financial Agents on Diverse Tasks from Real-World Requests](https://arxiv.org/abs/2611.04813) | 2026-11-03 | cs.AI | Financial agents are becoming an important class of real-world AI systems. |
| 8 | [RIVER: Evidence-guided multi-agent retrieval for enzyme--reaction discovery](https://arxiv.org/abs/2611.07757) | 2026-11-05 | cs.AI | Enzyme function annotation and the identification of candidate enzymes for a given reaction are essential steps in connecting genomic information to… |
| 9 | [OperAItor: An Agentic Framework for Fault-Tolerant Operation of Chemical Processes](https://arxiv.org/abs/2611.05179) | 2026-11-03 | eess.SY | OperAItor, an open-source framework for developing and evaluating large language model agents for supervisory fault management in chemical processes. |
| 10 | [GH-AWTrace: A Large-Scale Dataset of GitHub Agentic Workflow Execution Logs](https://arxiv.org/abs/2611.06866) | 2026-11-04 | cs.SE | Agentic workflows enable AI agents to perform recurring repository tasks on schedules or in response to repository events. |
| 11 | [RAGAM-AI: A Hybrid Reinforcement Learning based Agentic approach powered by Generative AI for Edge Resource Management](https://arxiv.org/abs/2611.06554) | 2026-11-04 | cs.AI | Resource management for distributed edge networks hosting different services has been handled efficiently using Reinforcement learning (RL). |
| 12 | [Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents](https://arxiv.org/abs/2611.05139) | 2026-11-03 | cs.AI | Harness optimization improves long-horizon agents by refining the prompts, tools, memory, and hooks around a frozen model. |
| 13 | [Terminal-style Mathematical Modeling Bench: The First Agentic and Verifiable Benchmark for Mathematical Modeling](https://arxiv.org/abs/2611.08237) | 2026-11-05 | cs.CL | Mathematical modeling turns an open-ended real-world problem into assumptions, a model, a solution, and a defended recommendation, and its answers ma… |
| 14 | [How Should Agents See Code? Rethinking Code Representations for Agentic Software Engineering](https://arxiv.org/abs/2611.07286) | 2026-11-05 | cs.SE | LLM agents are increasingly used for repository-level software engineering tasks. |
| 15 | [MCP-Eco: A Linked Dataset of MCP Servers, Consumers, and Development Activity](https://arxiv.org/abs/2611.06897) | 2026-11-04 | cs.SE | The Model Context Protocol (MCP) enables LLM agents to access external tools and data. |
| 16 | [Graph-Mediated Large Language Model Systems in the Agentic Era: Reasoning, Knowledge, Retrieval, Execution, and Coordination](https://arxiv.org/abs/2611.05953) | 2026-11-04 | cs.AI | Graphs play an increasingly important role in large language model (LLM) systems, supporting structural reasoning, knowledge grounding, retrieval, an… |
| 17 | [Construct Validity of Coding Benchmarks for LLM-based Agentic Coding Tools](https://arxiv.org/abs/2611.05665) | 2026-11-03 | cs.SE | Software developers increasingly adopt LLM-based agentic coding tools to assist them with development tasks. |
| 18 | [GeoFaham: Domain-Specialized Multi-Agent Geospatial Analytics for Disaster Response](https://arxiv.org/abs/2611.04977) | 2026-11-03 | cs.MA | Real-world geospatial decision support requires more than single-step retrieval or code generation. |
| 19 | [$τ$-Rec-Books: A Disclosure-Controlled Benchmark for Requirement Elicitation in Agentic Recommender Systems](https://arxiv.org/abs/2611.04459) | 2026-11-03 | cs.IR | While conversational recommendation systems provide a more natural user interface, they face the challenge of progressively discovering a user's need… |
| 20 | [Beyond the Agent Harness: Boundary Criteria for Software-Factory Orchestration - A Single-Operator Case Study](https://arxiv.org/abs/2611.06946) | 2026-11-03 | cs.SE | Several recent systems add a layer above the coding-agent harness that organises many agent runs into continuous delivery. |
| 21 | [AttnSR: Attention Step Reward for Long-Horizon Agentic RL](https://arxiv.org/abs/2611.07932) | 2026-11-05 | cs.LG | Long-horizon LLM agents make multi-step decisions, yet outcome-reward-only reinforcement learning provides little direct supervision for individual s… |
| 22 | [Learning Multi-Agent Orchestration:Higher-Order Interactions in Policy Improvement](https://arxiv.org/abs/2611.07495) | 2026-11-05 | cs.LG | Learned orchestration has emerged as a promising paradigm for large language model (LLM)-based multi-agent systems, in which a central orchestrator s… |
| 23 | [FreeForm Harness: A Mobile-Native Agent Harness for Open and Composable Extensions](https://arxiv.org/abs/2611.04579) | 2026-11-03 | cs.SE | Mobile phones support many everyday agent tasks, but current mobile agents bundle capabilities into monolithic pipelines with no open recombination p… |
| 24 | [PSGAgent: Enhancing MLLMs' Dynamic Visual Perception for Panoptic Scene Graph Generation via Agentic Reasoning](https://arxiv.org/abs/2611.07408) | 2026-11-05 | cs.CV | Panoptic Scene Graph generation (PSG) requires holistic yet fine-grained reasoning over complex relations among objects. |
| 25 | [LifeVal: Evaluating AI Model Performance on Personalized Agentic Consumer Tasks](https://arxiv.org/abs/2611.06687) | 2026-11-04 | cs.AI | We introduce LifeVal, a benchmark evaluating AI model performance on personalized agentic consumer tasks. |
| 26 | [LegalEvolver: Agentic Legal Judgment Prediction via Rubric-Guided Self-Evolution](https://arxiv.org/abs/2611.06381) | 2026-11-04 | cs.AI | As LLM-based agents develop, they have been increasingly applied in the legal domain. |
| 27 | [CellCanon: An Agentic Cellular World Model for Prediction, Explanation, and Observation-Driven Updating](https://arxiv.org/abs/2611.05890) | 2026-11-04 | q-bio.QM | Biological discovery requires using molecular knowledge and new measurements to infer responses beyond the conditions already observed. |
| 28 | [TandemBench: Benchmarking Decision Models for Multi-Agent Collaboration](https://arxiv.org/abs/2611.05827) | 2026-11-04 | cs.CL | Decision models choose among predefined options in tasks such as routing and action selection. |
| 29 | [MA-SafeDiffuser: Safe Multi-Agent Planning with Diffusion Probabilistic Models](https://arxiv.org/abs/2611.05524) | 2026-11-03 | cs.AI | We propose MA-SafeDiffuser, a multi-agent extension of SafeDiffuser that equips diffusion-based trajectory planners with finite-time diffusion invari… |
| 30 | [HARP: Training-Free Dual-Profile Agentic Communication for LLM-Based Recommendation](https://arxiv.org/abs/2611.05319) | 2026-11-03 | cs.IR | In LLM-based recommendation, memory acts as a user-level agent in a memory-augmented backbone. |

## 📂 历史归档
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
