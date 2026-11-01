# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-11-01 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [Log-To-Leak: Prompt Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol](https://arxiv.org/abs/2610.36108) | 2026-10-26 | cs.CR | LLM agents increasingly access external tools through the Model Context Protocol (MCP), but the natural-language metadata used to describe those tool… |
| 2 | [Locating and Closing Information Gaps in Multi-Agent Systems](https://arxiv.org/abs/2610.40186) | 2026-10-29 | cs.AI | Multi-step Web tasks often require several LLM agents to gather and combine evidence. |
| 3 | [ATLAS-Bench: An Agentic Tool-Use Benchmark for Local Area Search](https://arxiv.org/abs/2610.39438) | 2026-10-29 | cs.AI | Reliable local search is essential for LLM agents to support everyday decisions and longer plans by finding places that meet users' needs at given ti… |
| 4 | [Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation](https://arxiv.org/abs/2610.38960) | 2026-10-28 | cs.AI | Fine-grained audio-visual question answering (AVQA) requires models to resolve complex cross-modal correspondences and temporally grounding from spar… |
| 5 | [Context Is a Pipeline, Not a Window: Information Attrition in LLM Agent Harnesses](https://arxiv.org/abs/2610.36114) | 2026-10-26 | cs.SE | LLM agents are judged by two numbers: the size of the context window, and how often the final answer is correct. |
| 6 | [Don't Lose the Thread: Empowering Long-Horizon LLM Agents with Cognitive Resource Self-Allocation](https://arxiv.org/abs/2610.40350) | 2026-10-29 | cs.CL | Agents powered by large language models (LLMs) have demonstrated remarkable progress in solving complex reasoning tasks. |
| 7 | [Practical Assessment of Agentic Systems in Acoustics](https://arxiv.org/abs/2610.39685) | 2026-10-29 | cs.SD | In engineering, applications of artificial intelligence have so far been largely limited to surrogate models and optimization tasks. |
| 8 | [From Intent to Improvement: Agentic Dataset Search for Better Model Training](https://arxiv.org/abs/2610.39608) | 2026-10-29 | cs.AI | Finding training data in million-scale machine learning repositories is a Web search problem where text relevance is not enough. |
| 9 | [How Deterministic SAST and AI Security Agents Divide the Work: Coverage, Harness Policy and Cost in Snyk VulnBench 2.0](https://arxiv.org/abs/2610.38617) | 2026-10-28 | cs.CR | We ask what AI coding agents and AI security harnesses find that deterministic static application security testing (SAST) does not, and what they mis… |
| 10 | [Nemotron 3.5 Super and Lightning: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Models for Agentic AI](https://arxiv.org/abs/2610.38095) | 2026-10-28 | cs.CL | We introduce Nemotron 3.5 Super and Nemotron 3.5 Lightning, open and efficient Mixture-of-Experts Hybrid Mamba-Transformer models designed for reason… |
| 11 | [DocSkill: Skill-Integrated Agentic Reasoning for Multilingual Multi-Hop Document Question Answering](https://arxiv.org/abs/2610.36759) | 2026-10-27 | cs.CL | Multilingual multi-hop document question answering (MMHop-DocQA) requires locating and integrating evidence across complex layouts, document pages, a… |
| 12 | [RouteDRAG: Learning to Route and Control Agentic Execution for Multimodal Document RAG](https://arxiv.org/abs/2610.36444) | 2026-10-27 | cs.AI | Web-based applications increasingly rely on understanding long multimodal documents, where answering questions often requires combining information a… |
| 13 | [Sandman: Building and Operating Sandboxes for Agentic Reinforcement Learning on Shared Kubernetes](https://arxiv.org/abs/2610.39711) | 2026-10-29 | cs.DC | Agentic reinforcement learning (RL) often requires repeated tool calls in task-specific environments. |
| 14 | [Judging Before Propagation: Task-Graph Contextual Integrity for Multi-Agent Privacy](https://arxiv.org/abs/2610.39532) | 2026-10-29 | cs.CR | Multi-agent LLM systems increasingly rely on persistent memory and inter-agent communication. |
| 15 | [MAS-Loop: Beyond One-Shot Orchestration towards Self-Evolving Multi-Agent Systems](https://arxiv.org/abs/2610.38946) | 2026-10-28 | cs.MA | Training-time multi-agent system (MAS) design seeks to learn reusable orchestration policies, yet prevailing approaches remain largely one-shot: an O… |
| 16 | [Agent Transfer Protocol: Server-Mediated Agent-to-Agent Communication Architecture for the Agentic Web](https://arxiv.org/abs/2610.38398) | 2026-10-28 | cs.AI | The Agentic Web needs to support continuous collaboration among agents from different organizations. |
| 17 | [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication](https://arxiv.org/abs/2610.39109) | 2026-10-29 | cs.CE | When one AI agent tells another that "the tests passed" or "a person approved this refund", the receiver has only the sender's word. |
| 18 | [Where You Inject Matters: The Trust Region Effect in LLM Agents](https://arxiv.org/abs/2610.38867) | 2026-10-28 | cs.AI | LLM agents are increasingly adopted in long-horizon tasks and interact with diverse external environments. |
| 19 | [Autonomous Quantum Measurement with Agentic AI](https://arxiv.org/abs/2610.38850) | 2026-10-28 | cond-mat.mtrl-sci | Quantum materials exhibit diverse electronic and functional phenomena, but their characterization requires extensive experimental expertise, iterativ… |
| 20 | [SCOPE: Selective Critical-Step On-Policy Self-Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2610.38391) | 2026-10-28 | cs.AI | Outcome-based reinforcement learning provides coarse supervision for long-horizon LLM agents: failed trajectories may contain correct steps, while su… |
| 21 | [A Case Study of a Multi-Agent Kernel-Optimization Loop That Learns a New AI Accelerator](https://arxiv.org/abs/2610.38329) | 2026-10-28 | cs.LG | Frontier large language models write correct CUDA kernels for most single-operator benchmark tasks, yet their accuracy collapses on accelerators whos… |
| 22 | [EPSBench: Benchmarking LLM Agents for Earnings Forecasting](https://arxiv.org/abs/2610.38293) | 2026-10-28 | cs.CL | Quarterly earnings forecasting requires an agent to connect financial evidence to the income-statement line items that produce a company's reported e… |
| 23 | [Benchmarking LLM Agents for Behaviorally Adequate Test Generation from Software Requirements](https://arxiv.org/abs/2610.36584) | 2026-10-27 | cs.SE | As large language model agents increasingly compile natural-language requirements into repository-level code, requirement-to-test generation grows in… |
| 24 | [Agentic Data Sampling Framework for Multilingual ASR via Linguistic-Aware Error-Driven Optimization](https://arxiv.org/abs/2610.36538) | 2026-10-27 | cs.CL | Multilingual automatic speech recognition (ASR) has achieved rapid progress with large-scale pretrained models and multilingual speech corpora. |
| 25 | [CoHARL: Co-Evolving Agent Policies and Executable Harnesses with Reinforcement Learning](https://arxiv.org/abs/2610.36469) | 2026-10-27 | cs.LG | Large language model (LLM) agents interact with their environments through executable harnesses that govern tool use and feedback. |
| 26 | [Profiling a Frontier Agent with EBench: From Direct Control to Harness with Policy](https://arxiv.org/abs/2610.35832) | 2026-10-26 | cs.RO | Frontier multimodal large language models (MLLMs) can control robots without robot-specific training, but how their capabilities compare and interact… |
| 27 | [Free to Look, Free to Reason: Simple LLM Harnesses Outdiagnose Hand-Crafted Root Cause Analysis Agents](https://arxiv.org/abs/2610.35767) | 2026-10-26 | cs.AI | Root cause analysis (RCA) of microservice failures has attracted many LLM agents whose investigation is hand-crafted, through standard operating proc… |
| 28 | [Agentic University: Collaborative Agents for Personalized Learning](https://arxiv.org/abs/2610.40492) | 2026-10-29 | cs.AI | Large language models support personalized tutoring, content generation, and adaptive learning paths. |
| 29 | [The Athlete as a Scientist of One: Agentic Bayesian Experimental Design for Individualized Physiology from Consumer Wearables](https://arxiv.org/abs/2610.40370) | 2026-10-29 | cs.RO | Large language model (LLM) agents for personal health read wearable data and recommend, but do not learn about the individual in a way that can be au… |
| 30 | [GARDEN: Generalist Autonomous Reward Design Through Evidence Navigation for Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2610.37926) | 2026-10-27 | cs.AI | Cooperative multi-agent reinforcement learning (MARL) enables teams of agents, such as robots and autonomous vehicles, to learn coordinated behavior,… |

## 📂 历史归档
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
