# 📚 arXiv 论文精选（Agent Harness 生态）

> 本页由 GitHub Actions 每周自动更新（`scripts/fetch_arxiv.py` 抓取 arXiv API，
> arXiv 限流时自动切换到 OpenAlex 备用源）。
> 覆盖范围：agent harness / LLM agent / tool use / MCP / ReAct / 多智能体 / agent 评测（广义 Agent 生态）。
> 收录的是**近 7 天滚动窗口**内的论文，因此与相邻一期可能有重叠；完整历史见下方归档。

**最近更新**: 2026-12-06 · 收录 **30** 篇（窗口: 近 7 天 · 数据源: arXiv API）

## 本期新论文

| # | 论文 | 日期 | 分类 | 简介 |
|---|------|------|------|------|
| 1 | [PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation](https://arxiv.org/abs/2612.03735) | 2026-12-02 | cs.AI | Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interp… |
| 2 | [EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents](https://arxiv.org/abs/2612.02770) | 2026-12-01 | cs.AI | Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influence… |
| 3 | [How to Create a Benchmark: Benchmark Best Practices in the Agentic Era](https://arxiv.org/abs/2612.05127) | 2026-12-03 | cs.AI | Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginnin… |
| 4 | [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163) | 2026-12-03 | cs.RO | Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. |
| 5 | [YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/abs/2612.01727) | 2026-12-01 | cs.DB | Due to the semantic complexity of graph data and the diversity of graph analysis algorithms, non-expert users struggle to effectively translate high-… |
| 6 | [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015) | 2026-12-03 | cs.AI | Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aid… |
| 7 | [FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285) | 2026-12-03 | cs.AI | Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environm… |
| 8 | [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645) | 2026-12-03 | cs.CL | Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. |
| 9 | [Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586) | 2026-12-02 | cs.CR | An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. |
| 10 | [Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries](https://arxiv.org/abs/2612.03557) | 2026-12-02 | cs.CR | Autonomous coding agents connected via the Model Context Protocol (MCP) routinely spawn shells, run test suites, edit configuration files, and open n… |
| 11 | [Understanding the Evolution of Quantum Circuits via Agentic Systems](https://arxiv.org/abs/2612.02678) | 2026-12-01 | cs.NE | Evolutionary quantum architecture search can discover parameterized quantum circuits that outperform hand-designed templates, yet the search process… |
| 12 | [Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints](https://arxiv.org/abs/2612.05769) | 2026-12-03 | cs.AI | Agentic artificial intelligence (AI) is reshaping intelligent services from single-step inference into multi-step workflows, where a high-level user… |
| 13 | [EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning](https://arxiv.org/abs/2612.05065) | 2026-12-03 | cs.AI | LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. |
| 14 | [DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](https://arxiv.org/abs/2612.03206) | 2026-12-02 | cs.AI | The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. |
| 15 | [Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](https://arxiv.org/abs/2612.02878) | 2026-12-01 | cs.CV | Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborio… |
| 16 | [Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844) | 2026-12-01 | cs.AI | LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. |
| 17 | [PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](https://arxiv.org/abs/2612.05593) | 2026-12-03 | cs.CR | Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retr… |
| 18 | [Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484) | 2026-12-03 | cs.AI | Safety alignment in large language models remains fragile under parameter changes. |
| 19 | [Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems](https://arxiv.org/abs/2612.05071) | 2026-12-03 | cs.SE | Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. |
| 20 | [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826) | 2026-12-03 | cs.CR | AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways t… |
| 21 | [Visa Agentic Commerce Benchmark](https://arxiv.org/abs/2612.03215) | 2026-12-02 | cs.MA | Shopping assistants that search, compare, and buy on a person's behalf are now part of how people shop, and they do not always shop well. |
| 22 | [GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798) | 2026-12-01 | cs.AI | Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips. |
| 23 | [StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.06134) | 2026-12-03 | cs.AI | Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them t… |
| 24 | [Uncovering Device-Effect Authorization Inconsistencies in MCP-Based IoT Systems](https://arxiv.org/abs/2612.05686) | 2026-12-03 | cs.SE | The Model Context Protocol (MCP) enables large language model (LLM) agents to interact with Internet of Things (IoT) devices through standardized too… |
| 25 | [SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits](https://arxiv.org/abs/2612.05225) | 2026-12-03 | cs.AI | Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. |
| 26 | [RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366) | 2026-12-02 | cs.AI | Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model we… |
| 27 | [ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952) | 2026-12-02 | cs.RO | Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. |
| 28 | [AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](https://arxiv.org/abs/2612.02354) | 2026-12-01 | cs.AI | Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must… |
| 29 | [Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation](https://arxiv.org/abs/2612.02084) | 2026-12-01 | cs.AI | Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than… |
| 30 | [Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches](https://arxiv.org/abs/2612.01746) | 2026-12-01 | cs.RO | Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs. |

## 📂 历史归档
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
