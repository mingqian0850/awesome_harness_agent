# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-11-22 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [Harnessing Medical Visual-Language Models with Agentic Evidence Management](https://arxiv.org/abs/2611.25840) | 2026-11-19 | cs.CV | Medical vision-language agents increasingly rely on segmentation tools, and recent work has focused on acquiring the right mask, often treating a goo… |
| 2 | [FinVeriQA: Financial Research Agents for Question Answering: Routing, Retrieval, MCP Tool Use, and Provenance-Aware Evidence Verification](https://arxiv.org/abs/2611.25071) | 2026-11-18 | cs.CL | Large language models (LLMs) write fluent financial analyses but miscompute ratios, recall stale prices, and route questions to the wrong tool with h… |
| 3 | [A Capability Framework for Evaluating Agentic AI Platforms in Regulated Enterprises](https://arxiv.org/abs/2611.24039) | 2026-11-18 | cs.AI | Agentic AI platforms-systems in which LLM agents plan, invoke tools, retain memory and coordinate to change the state of enterprise systems-are being… |
| 4 | [Agentic Harness Engineering Beta: Requirement-Centered Evolution of Agent Harnesses](https://arxiv.org/abs/2611.24924) | 2026-11-18 | cs.SE | Real-world harness engineering is driven by explicit and implicit user requirements, which guide development and validation. |
| 5 | [VideoACE: Benchmarking Agentic Video Understanding through High-Frame-Rate Actions](https://arxiv.org/abs/2611.24184) | 2026-11-18 | cs.CV | Agentic video understanding requires models to actively interact with video environments to gather evidence and form judgments. |
| 6 | [Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness](https://arxiv.org/abs/2611.23346) | 2026-11-17 | cs.CR | Long-horizon LLM agents across codebases, web browsers, and enterprise infrastructure rely on an execution harness to move state between the working… |
| 7 | [Democratizing Cross-Project Knowledge for Transforming Water Governance and Climate Resilience: an Agentic AI Ecosystem](https://arxiv.org/abs/2611.26398) | 2026-11-19 | cs.IR | EU-funded projects produce extensive evidence in the form of deliverables, reports, and case studies. |
| 8 | [Kaer: Security-Aware Replanning for Multi-Agent Systems](https://arxiv.org/abs/2611.24839) | 2026-11-18 | cs.MA | One popular architecture for multi-agent systems (MAS) relies on an orchestrator that generates an initial plan, coordinates its execution, and dynam… |
| 9 | [Agent Verifiers in Counterfactual Analysis: A Pilot Study Benchmarking Agentic Heterogeneous Treatment Effects](https://arxiv.org/abs/2611.23621) | 2026-11-17 | cs.LG | Agents can expand the covariate space of randomized experiments by retrieving fast-moving local context missed by slow-changing survey baseline covar… |
| 10 | [Beyond Weight Updates: Evolving Agent Harnesses for Domain Specialization](https://arxiv.org/abs/2611.25380) | 2026-11-19 | cs.AI | Domain specialization of LLM agents is usually framed as a weight-update problem: collect trajectories, run reinforcement learning (RL) or supervised… |
| 11 | [RagHarnessDebugger: Jev-Guided Agentic RAG in Contract Inference Repair Auditing](https://arxiv.org/abs/2611.22991) | 2026-11-17 | cs.AI | Agentic systems using retrieval-augmented generation (RAG) must repair their own answers by gathering more evidence, testing alternative policies and… |
| 12 | [Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents](https://arxiv.org/abs/2611.22245) | 2026-11-17 | cs.AI | Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. |
| 13 | [The FrontierOR Challenge: Agentic Algorithm Design for Operations Research](https://arxiv.org/abs/2611.26171) | 2026-11-19 | cs.AI | Operations research (OR) relies on algorithms that experts tailor to each problem: a new routing, scheduling or network design problem can take weeks… |
| 14 | [ALIoTh: Orchestrating Multi-Agent LLMs for Autonomous IoT Penetration Testing](https://arxiv.org/abs/2611.25809) | 2026-11-19 | cs.CR | Penetration testing in Internet of Things (IoT) environments, especially those composed of various different devices, e.g., smart plugs, smart camera… |
| 15 | [KnowledgeClaw: Towards Agentic Knowledge Engineering via Omnimodal Hypergraphs](https://arxiv.org/abs/2611.24294) | 2026-11-18 | cs.AI | Knowledge engineering (KE) turns raw files into a reasoning-ready knowledge base, a task now within reach of LLM agents. |
| 16 | [Reliability by Architecture: Agentic Workflows for Validated Multi-Physics Simulation from Natural Language](https://arxiv.org/abs/2611.23473) | 2026-11-17 | cs.CE | Preparing, executing, and validating strongly coupled multi-physics simulations require expert time. |
| 17 | [PhysScope: Agentic Multimodal Physics Reasoning with Grounded Visual Memory](https://arxiv.org/abs/2611.23010) | 2026-11-17 | cs.AI | Vision-language models (VLMs) can correctly interpret physics diagrams yet apply constraints outside the states or conditions in which they hold, cau… |
| 18 | [NexSight: Verifiable Tasks for Fine-Grained Agentic Long-Video Understanding](https://arxiv.org/abs/2611.22790) | 2026-11-17 | cs.CV | Fine-grained questions about long videos ask how many times an action occurs, in what order events unfold, or exactly when a state changes. |
| 19 | [Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses](https://arxiv.org/abs/2611.22299) | 2026-11-17 | cs.AI | Whether a foundation model succeeds as an autonomous agent depends as much on its runtime software as on its weights. |
| 20 | [Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)](https://arxiv.org/abs/2611.26553) | 2026-11-19 | cs.CR | Agents based on large language models (LLMs) can now delete files and send payments on behalf of their users. |
| 21 | [Verifiable Logic in Medical LLMs: A Critical Review of Agentic Clinical Reasoning Optimization and Neuro-Symbolic Grounding](https://arxiv.org/abs/2611.25898) | 2026-11-19 | cs.CL | Clinical large language models are usually judged by whether the final answer is right. |
| 22 | [An LLM-Agentic Framework for Intelligent Work Order Management in Industrial Maintenance](https://arxiv.org/abs/2611.25070) | 2026-11-18 | cs.AI | This paper presents an AI-driven framework, CodeReAct agent, designed to enhance industrial equipment maintenance through natural language (NL) inter… |
| 23 | [PVTSizing 2.0: A Fast and Reliable Analog Circuit Sizing Operator for Agentic EDA Workflows](https://arxiv.org/abs/2611.22328) | 2026-11-17 | cs.AR | Analog circuit design automation requires both coordinated tool execution and efficient numerical search. |
| 24 | [Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models](https://arxiv.org/abs/2611.26531) | 2026-11-19 | cs.IR | Large Web platforms operate large fleets of ranking models, each selecting features from a shared pool of tens of thousands. |
| 25 | [TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs](https://arxiv.org/abs/2611.26248) | 2026-11-19 | cs.AI | AI agents are increasingly expected to act as AI scientists, which requires three increasingly open abilities: carrying out a given computational wor… |
| 26 | [SCARVA: Interpretable Agentic Reasoning in Software Supply-Chain Analysis](https://arxiv.org/abs/2611.26131) | 2026-11-19 | cs.CR | Complex applications may inherit security vulnerabilities from their dependencies, though a vulnerable dependency does not necessarily endanger the a… |
| 27 | [Beyond Corpus-Driven Imitation: Evolving Musical Mindsets in the Agentic Orchestra via Quantum Reinforcement Learning](https://arxiv.org/abs/2611.24290) | 2026-11-18 | cs.AI | This paper presents a framework for computer-aided music composition and performance based on quantum reinforcement learning and multi-agent interact… |
| 28 | [Weighing the Envelope: Component Weight and Arbitration in Envelope-Layer Defenses for a Single LLM Agent](https://arxiv.org/abs/2611.23844) | 2026-11-18 | cs.CR | The envelope layer is the channel through which malicious content enters an LLM agent. |
| 29 | [NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks](https://arxiv.org/abs/2611.26157) | 2026-11-19 | cs.LG | Long-horizon agentic tasks require a model to call tools over many steps at contexts of 100K tokens or more, yet many low-bit quantization methods ar… |
| 30 | [Inference-Time Scaling in Agentic Hardware Verification Workflows: A Multi-Strategy Characterization Across Protocol Complexity](https://arxiv.org/abs/2611.23905) | 2026-11-18 | cs.AR | Inference-time scaling, allocating more compute during generation rather than pre-training, has demonstrated dramatic quality improvements for LLM re… |

## 📂 历史归档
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
