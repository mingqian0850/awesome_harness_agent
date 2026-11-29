# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-11-29 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [AGL-SKILL: Coding Harnesses as Agentic Optimizers](https://arxiv.org/abs/2611.31794) | 2026-11-24 | cs.AI | Frontier models are increasingly used through harnesses as agents, with growing autonomy to do useful work. |
| 2 | [Learning What vs. Learning How: Decomposing Task and Interface Competence in Agentic Training](https://arxiv.org/abs/2611.31427) | 2026-11-23 | cs.AI | LLM agents operate through harnesses that define system prompts, action formats, feedback loops, and resource constraints. |
| 3 | [Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance](https://arxiv.org/abs/2611.33098) | 2026-11-24 | cs.AI | Agents built on frontier language models are expensive. |
| 4 | [From Rule-based to Agentic: LLM Agent based Real-time Control of Urban Drainage Systems for Flooding and Sewer Overflow Mitigation](https://arxiv.org/abs/2611.32046) | 2026-11-24 | cs.AI | Real-time control (RTC) for urban drainage systems (UDS) remains hampered by sparse in-network sensing. |
| 5 | [StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290) | 2026-11-25 | cs.CV | Modern video foundation models generate high-quality short clips, but preserving long-video consistency and correctly depicting event-driven state ch… |
| 6 | [Nemotron-Labs-VisualCreation: Pixel as Code for Agentic Visual Creation](https://arxiv.org/abs/2611.31358) | 2026-11-23 | cs.CV | Visual creation demands expressive imagery together with precise control over text, layout, and structure. |
| 7 | [Agentic-Level Adversarial Purification: Revisiting Diffusion Purifiers on Native-Resolution Agentic Inputs](https://arxiv.org/abs/2611.34181) | 2026-11-25 | cs.CR | Vision-language agents act on native-resolution renders of multi-element pages, where one perturbed photo or a few altered text strokes can redirect… |
| 8 | [Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows](https://arxiv.org/abs/2611.33402) | 2026-11-24 | cs.AI | AI models vary enormously in capability and price. |
| 9 | [CypherMAS: Benchmarking Routing Reliability in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.33242) | 2026-11-24 | cs.MA | Multi-agent systems (MAS) built on large language models (LLMs) distribute reasoning across specialized agents that must exchange messages and invoke… |
| 10 | [Agentic AI for Intent Management and Control in Autonomous Communication Networks](https://arxiv.org/abs/2611.31223) | 2026-11-23 | cs.LG | Artificial intelligence (AI)-driven automation will help future mobile networks translate high-level network intents into concrete network optimizati… |
| 11 | [RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments](https://arxiv.org/abs/2611.31002) | 2026-11-23 | cs.RO | Agentic Robotics, in which foundation models act as coding agents to control robots through executable programs, has emerged as a compelling paradigm… |
| 12 | [mini-psych-agent: Evaluating Human-Like Behavior in LLM Agents through Interactive Psychological Environments](https://arxiv.org/abs/2611.30365) | 2026-11-23 | cs.AI | A Large Language Model (LLM), its harness, and the test-time compute budget jointly determine its behavior. |
| 13 | [Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments](https://arxiv.org/abs/2611.34254) | 2026-11-25 | cs.AI | Large language models (LLMs) perform well on chemistry knowledge benchmarks, which mainly assess question answering and isolated tasks. |
| 14 | [PoVi: Agentic Poetry-to-Video Generation with Knowledge Grounding and Figurative Understanding](https://arxiv.org/abs/2611.34690) | 2026-11-25 | cs.CL | Poetry-to-video generation requires more than translating text into visual scenes. |
| 15 | [Few-Shot Adaptation of Vision-Language Models via Agentic Model Editing](https://arxiv.org/abs/2611.34036) | 2026-11-25 | cs.AI | Few-shot adaptation transfers pretrained Vision-Language Models (VLMs) to new domains using a small set of labeled images. |
| 16 | [Agentic Discovery of Soundness Bugs in Safe Rust Bindings](https://arxiv.org/abs/2611.31813) | 2026-11-24 | cs.CR | Rust crates confine unsafe code, such as calls into C or C++ libraries or system calls, behind safe interfaces that must uphold Rust's invariants. |
| 17 | [LatentLens: Rethinking Latent Interface in Multi-Agent Systems](https://arxiv.org/abs/2611.31582) | 2026-11-23 | cs.LG | Latent interfaces let agents in a multi-agent system communicate through continuous representations rather than decoded text. |
| 18 | [From Local Errors to System Failures: Modeling and Benchmarking Error Propagation in Multi-Agent LLM Systems](https://arxiv.org/abs/2611.31063) | 2026-11-23 | cs.MA | In multi-agent systems (MAS) built on large language models (LLMs), errors can propagate through intermediate messages and compromise final answers. |
| 19 | [RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution](https://arxiv.org/abs/2611.34675) | 2026-11-25 | cs.RO | Robots should adapt to unfamiliar environments and acquire new skills through interaction, then execute those skills efficiently with practice. |
| 20 | [Agentic Waterfall: An Intent-Driven Information Discovery Framework for Reclaiming User Control in the Attention Economy](https://arxiv.org/abs/2611.34407) | 2026-11-25 | cs.AI | We formalize Agentic Waterfall Feed, a new problem of personalized information discovery in which users actively direct recommendations and the syste… |
| 21 | [AI Buckingham: Agentic Discovery of Dimensionless Scaling Laws Across Physical Regimes](https://arxiv.org/abs/2611.33961) | 2026-11-25 | physics.comp-ph | Classical dimensional analysis defines admissible dimensionless representations but does not determine which combinations capture the dominant physic… |
| 22 | [TransHarness: From Benchmark Overfitting to Transferable Harness Evolution](https://arxiv.org/abs/2611.33757) | 2026-11-25 | cs.AI | Harness evolution offers a path to improving coding agents without updating model weights. |
| 23 | [Interactive Proofs as a Unified Framework for Evaluating and Leveraging Verifiable Proof Generation by LLM Agents](https://arxiv.org/abs/2611.33676) | 2026-11-25 | cs.AI | Recent advances in LLM-assisted theorem proving and program verification have attracted widespread attention. |
| 24 | [The Detour Is the Danger: Preserving Security During LLM Agent Recovery](https://arxiv.org/abs/2611.33605) | 2026-11-25 | cs.CR | LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. |
| 25 | [Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent](https://arxiv.org/abs/2611.33426) | 2026-11-24 | cs.LG | It has recently been shown that an LLM can itself edit the weights of a language model, yet it remains unclear which part of such a result is due to… |
| 26 | [CHORAL: A Multi-Agent Scaffold for Longitudinal Prognostic Reasoning from Patient-Generated Health Data](https://arxiv.org/abs/2611.32044) | 2026-11-24 | cs.HC | Longitudinal patient-generated health data can inform prognostic reasoning about how patients' conditions may evolve between follow-up visits. |
| 27 | [Provenance-Isolated Epistemic Quorums: Execution-Bound Evidence Certification and Plausible-World Safety Gating in Agentic Control Planes](https://arxiv.org/abs/2611.32032) | 2026-11-24 | cs.DC | Agreement among large language models is not physical evidence for mutating production infrastructure. |
| 28 | [CATWAY: Cost-sensitive agentic three-way robot decisions with calibrated language-model confidence](https://arxiv.org/abs/2611.31694) | 2026-11-23 | cs.RO | A language-model robot agent must decide whether to execute, question or refuse an instruction, and an unsafe execution costs far more than an unneed… |
| 29 | [COGENT: A Modular Cognitive Architecture for Agentic User Simulation](https://arxiv.org/abs/2611.31559) | 2026-11-23 | cs.AI | LLM-based user simulation can support interface design, accessibility research, and interactive-agent evaluation, but standard computer-use agents ar… |
| 30 | [Oops!... I Parsed It Again: Tool-Call Smuggling Against LLM Agents](https://arxiv.org/abs/2611.30624) | 2026-11-23 | cs.CR | LLM agents act through tool calls: the model writes the arguments of a call as JSON, a guard decides whether the call may run, and an executor runs i… |

## 📂 历史归档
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
