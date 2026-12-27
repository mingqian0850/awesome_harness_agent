# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-12-27 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368) | 2026-12-24 | cs.AI | Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold gov… |
| 2 | [Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents](https://arxiv.org/abs/2612.38804) | 2026-12-23 | cs.AI | An agent powered by a large language model (LLM) can stay within its permissions and still pursue the wrong objective. |
| 3 | [AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows](https://arxiv.org/abs/2612.38059) | 2026-12-22 | cs.CR | Containerization constrains where an AI agent executes but does not, by itself, prevent misuse of files, credentials, or network access legitimately… |
| 4 | [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397) | 2026-12-24 | cs.CR | A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. |
| 5 | [Agentic AI in Project Management](https://arxiv.org/abs/2612.40131) | 2026-12-24 | cs.AI | The rapid integration of Artificial Intelligence (AI) into organizational workflows is inducing a structural transformation in Project Management (PM… |
| 6 | [BayesReAct: A Sequential Decision-Making Framework for LLM Agents](https://arxiv.org/abs/2612.38526) | 2026-12-23 | cs.AI | In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. |
| 7 | [CatPaw: an agentic system for computational catalysis through graph engineering](https://arxiv.org/abs/2612.37106) | 2026-12-22 | cs.AI | Catalysis research increasingly employs density functional theory to uncover atomistic mechanisms and accelerate catalyst discovery, yet translating… |
| 8 | [DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy](https://arxiv.org/abs/2612.40869) | 2026-12-24 | cs.AI | Full-duplex speech models enable natural voice interaction by listening, speaking, and handling interruptions simultaneously, yet they cannot call ex… |
| 9 | [HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](https://arxiv.org/abs/2612.38990) | 2026-12-23 | cs.AI | Does evaluation awareness cause language models to underperform? |
| 10 | [The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739) | 2026-12-23 | cs.AI | Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained… |
| 11 | [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625) | 2026-12-23 | cs.AI | As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains c… |
| 12 | [SysConAgent: An LLM-Based Agentic Approach for Automated System-Level Concurrency Bug Reproduction](https://arxiv.org/abs/2612.38147) | 2026-12-23 | cs.SE | Reproducing system-level concurrency bugs is challenging because it requires failure-inducing inputs from multiple processes along with the system-ca… |
| 13 | [Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610) | 2026-12-22 | cs.RO | When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. |
| 14 | [GeoTENET: When Plans Meet Evidence in Geospatial Agentic Reasoning](https://arxiv.org/abs/2612.39907) | 2026-12-23 | cs.AI | Geospatial agents can execute valid tool calls yet answer the wrong question. |
| 15 | [A harness for evaluating coding agents that build surrogate models](https://arxiv.org/abs/2612.39727) | 2026-12-23 | cs.CE | Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasibl… |
| 16 | [The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860) | 2026-12-23 | cs.LG | In AI, general methods that scale with compute overtake hand-coded rules, a pattern known as the Bitter Lesson. |
| 17 | [Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications](https://arxiv.org/abs/2612.38436) | 2026-12-23 | cs.DC | Performance tools for parallel applications produce profiles and traces from tens of thousands of processes, attributed to calling contexts on CPUs a… |
| 18 | [BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics](https://arxiv.org/abs/2612.38052) | 2026-12-22 | cs.AI | Analyzing bacterial genomics data is a challenging task that requires computational expertise, because the analysis tools must be chained and each ha… |
| 19 | [Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems](https://arxiv.org/abs/2612.39325) | 2026-12-23 | cs.AR | AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerat… |
| 20 | [Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation](https://arxiv.org/abs/2612.38783) | 2026-12-23 | cs.AI | On-policy distillation (OPD) transfers the capabilities of language model agents through teacher supervision on student-generated interactions. |
| 21 | [Understanding API Breaking Changes in Quantum Software: From Empirical Analysis to Agentic Migration](https://arxiv.org/abs/2612.38056) | 2026-12-22 | cs.SE | Library evolution can introduce breaking changes, requiring client developers to migrate their code. |
| 22 | [StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations](https://arxiv.org/abs/2612.37361) | 2026-12-22 | cs.AI | Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and… |
| 23 | [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](https://arxiv.org/abs/2612.41273) | 2026-12-24 | cs.CV | Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. |
| 24 | [Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design](https://arxiv.org/abs/2612.40937) | 2026-12-24 | cs.AI | Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. |
| 25 | [Securing Agentic AI with OS-Level Intent-Driven Capabilities](https://arxiv.org/abs/2612.38895) | 2026-12-23 | cs.AI | AI agents are increasingly deployed to perform complex real-world tasks, enabling unprecedented levels of automation and flexibility. |
| 26 | [Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics](https://arxiv.org/abs/2612.38051) | 2026-12-22 | cs.AI | Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more ca… |
| 27 | [SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing](https://arxiv.org/abs/2612.37911) | 2026-12-22 | cs.AI | Corporate bond pricing is challenging due to wide variations in bond liquidity and high sensitivity to market volatility. |
| 28 | [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731) | 2026-12-22 | cs.PL | LLM coding agents can assist in compiler wrong-code testing, where a deterministic C program without undefined behavior prints different outputs at -… |
| 29 | [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) | 2026-12-22 | cs.LG | Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. |
| 30 | [A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis](https://arxiv.org/abs/2612.37520) | 2026-12-22 | cs.AI | Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths,… |

## 📂 历史归档
- [2026-12-27](archive/2026-12-27.md)
- [2026-12-20](archive/2026-12-20.md)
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
