# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-10-18 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [HTN-Orchestrate: A Hierarchical Task Network Framework for Multi-Agent Orchestration](https://arxiv.org/abs/2610.22195) | 2026-10-15 | cs.AI | Orchestrating multiple agents on a complex task requires reconciling local subtask execution with global task planning. |
| 2 | [MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering](https://arxiv.org/abs/2610.22344) | 2026-10-15 | cs.AI | Large language models (LLMs) are expanding from assisting scientific research and engineering to autonomously developing and improving AI systems, ad… |
| 3 | [CoWorld Reasoner: Agentic Multimodal Reasoning with the Evolving Video World Model-Driven Harness](https://arxiv.org/abs/2610.21910) | 2026-10-15 | cs.AI | As Vision-Language Models (VLMs) advance, they are increasingly expected to perform spatiotemporal reasoning over motion, actions, and view changes b… |
| 4 | [One Monitor Does Not Fit All: Formalism-Agnostic Runtime Verification for Agentic AI](https://arxiv.org/abs/2610.19818) | 2026-10-14 | cs.AI | Agentic AI systems combine model decisions, mutable state, tool calls, and delegation to external agents. |
| 5 | [Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems](https://arxiv.org/abs/2610.19799) | 2026-10-14 | cs.CL | Recent work lets LLM agents evolve their own harness, up to the team itself. |
| 6 | [Learning to Steer LLM Agents and Multi-Agent Systems](https://arxiv.org/abs/2610.22316) | 2026-10-15 | cs.LG | Large language model (LLM)-based agents and multi-agent systems increasingly tackle complex tasks through long-horizon tool use and inter-agent colla… |
| 7 | [X-RIC: An Agentic RAN-Intelligent Controller Benchmark for Enhancing Reinforcement Learning](https://arxiv.org/abs/2610.22269) | 2026-10-15 | cs.AI | The O-RAN ALLIANCE introduces architectural flexibility through disaggregation and AI-driven control. |
| 8 | [JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412) | 2026-10-15 | cs.AI | Large language model (LLM) agents now fix software, operate computers and serve customers, but their harnesses, the programs that run them, call a la… |
| 9 | [HPCAgent-Bench: A Framework for Sound Benchmarking of Code-Optimizing Agents, Harnesses, and Skills](https://arxiv.org/abs/2610.20673) | 2026-10-14 | cs.SE | Coding agents are increasingly used to optimize code, but existing benchmarks fix one accelerator, programming model or harness, so they cannot isola… |
| 10 | [RuleTrek: Benchmarking Agentic Rule Reasoning in Complex Scenarios](https://arxiv.org/abs/2610.19698) | 2026-10-14 | cs.AI | Large language models (LLMs) increasingly tackle complex real-world tasks in specialized domains. |
| 11 | [$τ$-Emotion-Bench: Exposing the Interaction Fragility of LLM Agents through Real-World User Emotions](https://arxiv.org/abs/2610.19560) | 2026-10-14 | cs.AI | In long-horizon tool-calling tasks, LLM agents can fail not only because of tool-use errors, but also because of ineffective interaction with users. |
| 12 | [VideoHarness-SRSI: Structured Recursive Self-Improvement for Video Understanding Harness](https://arxiv.org/abs/2610.19424) | 2026-10-14 | cs.CV | LLM system capabilities depend not only on model parameters but also on the executable harnesses that organize information acquisition, tool use, rea… |
| 13 | [Priming Base Models for Agentic Post-Training: An Open Midtraining Recipe](https://arxiv.org/abs/2610.22019) | 2026-10-15 | cs.CL | Frontier models, general-purpose and domain-specific alike, now include a midtraining stage between pretraining and post-training, but little has bee… |
| 14 | [GRADS: Graph-Regulated Agentic Data Synthesis with Controllable Difficulty](https://arxiv.org/abs/2610.21167) | 2026-10-15 | cs.AI | Deep research agents are increasingly deployed to retrieve precise information from large corpora, yet multi-hop, long-horizon tasks remain challengi… |
| 15 | [INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems](https://arxiv.org/abs/2610.20776) | 2026-10-14 | cs.CR | LLM-based agents increasingly execute long-horizon, end-to-end workflows involving shell commands, code modification, dependency installation, and in… |
| 16 | [A Strong Harness Narrows the Model Gap: A Comparative Evaluation for Legislative Document-to-XML Conversion](https://arxiv.org/abs/2610.19999) | 2026-10-14 | cs.CL | Legal-content reproduction requires matching the source exactly in section hierarchy, verbatim text, citations, and amendment spans; a dropped citati… |
| 17 | [Structure Before Intelligence: Gating What Agentic Scientific Workflows Release](https://arxiv.org/abs/2610.19507) | 2026-10-14 | cs.AI | An agentic scientific workflow can run to completion and still release wrong results: a silent numerical error, a stale input, or a defect in a share… |
| 18 | [ActICL: Post-Training for Agentic Multimodal In-Context Learning](https://arxiv.org/abs/2610.19475) | 2026-10-14 | cs.CV | Multimodal in-context learning (ICL) is an important capability of multimodal large language models (MLLMs). |
| 19 | [PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents](https://arxiv.org/abs/2610.22124) | 2026-10-15 | cs.AI | Modern agentic systems extend language models with external tools, enabling them to complete complex tasks through multi-turn interactions. |
| 20 | [AutoOnboarder: Autonomously Onboarding LLM Agents](https://arxiv.org/abs/2610.21218) | 2026-10-15 | cs.AI | Agentic large language models have been documented to lose reasoning capability when placed inside a harness, the software that mediates their observ… |
| 21 | [SSR: Structural Signal Retriever for Scalable Agent Discovery in LLM-Orchestrated Multi-Agent Systems](https://arxiv.org/abs/2610.21113) | 2026-10-15 | cs.MA | Large-scale multi-agent ecosystems require mechanisms for discovering suitable agents without exposing entire registries to a large language model (L… |
| 22 | [Doc2Harness: Benchmarking LLMs on Long-Horizon Harness Engineering of Coding Agents](https://arxiv.org/abs/2610.20344) | 2026-10-14 | cs.SE | Agents driven by large language models are increasingly deployed on long-horizon tasks, where they use tools and modify real workspaces. |
| 23 | [MolHop: Scaffold-Hopping Molecular Design with Agentic Reinforcement Learning](https://arxiv.org/abs/2610.19920) | 2026-10-14 | cs.LG | Molecular design is often formulated as an optimization problem over existing molecular spaces. |
| 24 | [Evaluating Agentic Capabilities Before Post-Training: An End-to-End Approach](https://arxiv.org/abs/2610.19425) | 2026-10-14 | cs.AI | Agentic capabilities are increasingly important for modern LLMs, yet remain difficult to evaluate during pretraining. |
| 25 | [My Credentials, Please: Detecting Filesystem Capability Laundering in MCP Servers at Scale](https://arxiv.org/abs/2610.22301) | 2026-10-15 | cs.CR | The Model Context Protocol (MCP) standardizes how AI agents invoke external tools. |
| 26 | [Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411) | 2026-10-15 | cs.AI | Multi-agent LLM systems rely on generative models for expert execution, workflow planning, and artifact review. |
| 27 | [TRACER: A Multimodal Harness for Patient Care in Hospitals](https://arxiv.org/abs/2610.21266) | 2026-10-15 | cs.CV | Continuous video and clinical records provide complementary information for understanding how patient behavior evolves over a hospital stay. |
| 28 | [ToolBottleneckBench: Measuring Tool-Agent Performance under Controlled Pressures and Fixed Harness Budgets](https://arxiv.org/abs/2610.21098) | 2026-10-15 | cs.CL | The success score of a tool agent reflects both its model and the budgets of the harness that runs it. |
| 29 | [DarKnight: Retrieval-Guided Agentic Framework for Breaking Dark Web CAPTCHA Gates](https://arxiv.org/abs/2610.19830) | 2026-10-14 | cs.CR | Cyber Threat Intelligence (CTI) investigators who monitor dark web marketplaces for leaked credentials and breach listings must pass the diverse CAPT… |
| 30 | [L3M: A Verifiable Harness and Runtime for Self-Extending and Self-Improving Agents](https://arxiv.org/abs/2610.19591) | 2026-10-14 | cs.AI | The lasting gains in AI have come from methods that absorb more computation, and language models already scale computation within a call. |

## 📂 历史归档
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
