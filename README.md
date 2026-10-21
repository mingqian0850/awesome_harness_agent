# Awesome Harness Agent

[主题最新进展 · 2026-10-21 · 中文](basics/topic-progress-2026-10-21.zh-CN.md) · [English](basics/topic-progress-2026-10-21.en.md)

[数据与工业操作学习补充 · 中文](basics/robot-execution-traces.zh-CN.md) · [English](basics/robot-execution-traces.en.md)

精选 **Agent Harness（智能体脚手架）** 生态的 arXiv 论文、开源框架、协议标准与学习资源。

> **Harness** 指模型之外的"脚手架"：agent 循环、工具调用、上下文管理、沙箱与安全、
> 评测与可观测性等一切把 LLM 变成可用智能体的工程组件。这也是 SWE-bench 等榜单上
> 高分系统（OpenHands、Claude Code 等）与裸模型拉开差距的关键。

- 📚 **论文精选**：`papers/README.md` 每周自动更新（GitHub Actions + arXiv API）
- 📖 **基础知识**：`basics/` 人工维护的概念、术语与学习路径
- 🧰 **开源项目**：下方按类别精选，所有链接均已逐一验证（2026-09 复核）

---

## 📚 每周论文精选（自动更新）

- 人工精选：[2026-10-08：Harness 成本、模块演化与训练数据](papers/curated-2026-10-08.md)（独立于自动周报，标题已由 arXiv API 核验）。

- 最新一期：[papers/README.md](papers/README.md)
- 历史快照：[papers/archive](papers/archive/)
- 更新机制：每周日 00:00 UTC 自动运行 [weekly-digest.yml](.github/workflows/weekly-digest.yml)，
  抓取近 7 天 arXiv 上与 agent harness 生态相关的论文（含完整摘要快照），也可在
  Actions 页面手动触发。
- 稳健性：arXiv API 限流（HTTP 429）时会自动退避重试、冷却后再试一次；
  若抓取仍失败或结果异常偏少，脚本会**中止并保留上一期内容**，不会写入空结果。
- 备用数据源：arXiv API 不可用时会自动切换到 **OpenAlex**（索引 arXiv 预印本的第三方数据库）。
  该通道下"分类"列显示的是 OpenAlex 学科领域（如 Artificial Intelligence），而非 arXiv 分类号。
- 手动运行：`python3 scripts/fetch_arxiv.py --days 7 [--source openalex]`（`--per-topic` 可切换查询策略）。

## 🧰 开源项目精选

> ⭐ 数据取自 GitHub API，2026-09-28 复核。

> 2026-10-05 增量核验：新增 Codex、Deep Agents 与 `anomalyco/opencode`，星标为当日快照；原 `opencode-ai/opencode` 已归档，其 README 指向后继项目 [Crush](https://github.com/charmbracelet/crush)。两个 OpenCode 仓库应分别识别。

### 1. 编码 Agent（终端 / IDE）

| 项目 | 说明 | ⭐ |
|------|------|---|
| [Claude Code](https://github.com/anthropics/claude-code) | Anthropic 官方终端编码 agent（commercial harness 标杆） | 148k |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | 全自动软件工程 agent，SWE-bench 领先方案之一 | 89k |
| [Cline](https://github.com/cline/cline) | 自主编码 agent：SDK + IDE 插件 + CLI | 69k |
| [Goose](https://github.com/aaif-goose/goose) | 可扩展开源 agent：安装/执行/编辑/测试，支持任意 LLM | 55k |
| [Aider](https://github.com/Aider-AI/aider) | 终端结对编程 agent，git 原生集成、diff 审查工作流 | 49k |
| [Continue](https://github.com/continuedev/continue) | 开源编码 agent，IDE 深度集成 | 36k |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | 论文同源实现：agent-计算机接口（ACI），NeurIPS 2024 | 20k |
| [Codex](https://github.com/openai/codex) | OpenAI 开源终端编码 agent，可作为研究工具执行与本地开发工作流的 harness 实现 | 127.9k |
| [OpenCode](https://github.com/anomalyco/opencode) | 开源编码 agent，提供终端、桌面与 IDE 使用入口 | 211.8k |
| [OpenCode（旧 Go 项目，已归档）](https://github.com/opencode-ai/opencode) | 历史实现；原作者与 Charm 团队继续维护 Crush，见仓库迁移说明 | 13.8k |

### 2. 通用 Agent 框架与 SDK

| 项目 | 说明 | ⭐ |
|------|------|---|
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek 官方插件式 agent harness，基于 Cordis；MIT；最新核查发布为 dsh-v0.2.1-rc.2，仍是候选版本，实验性接口需按版本验证（2026-10-21 核验） | — |
| [Deep Agents](https://github.com/langchain-ai/deepagents) | 基于 LangGraph 的 agent harness：隔离上下文的子 agent、文件系统、上下文压缩、持久记忆与人工介入 | 30.0k |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 多 agent 软件公司范式（角色分工流水线） | 71k |
| [AutoGen](https://github.com/microsoft/autogen) | 微软多 agent 对话/协作框架 | 61k |
| [CrewAI](https://github.com/crewAIInc/crewAI) | 角色化（Role/Goal/Backstory）多 agent 协作框架 | 59k |
| [LangGraph](https://github.com/langchain-ai/langgraph) | 图状态机式 agent 编排，持久化与人工介入支持完善 | 42k |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | LLM 驱动的多 agent 协作软件开发（ChatDev 2.0） | 34k |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | OpenAI 官方 agent 编排 SDK：handoffs、guardrails、tracing | 30k |
| [smolagents](https://github.com/huggingface/smolagents) | Hugging Face 极简 code-first agent 库（代码即行动） | 30k |
| [Mastra](https://github.com/mastra-ai/mastra) | TypeScript agent 框架（Next.js 生态友好） | 28k |
| [Vercel AI SDK](https://github.com/vercel/ai) | TypeScript 全栈 AI/agent 工具包 | 27k |
| [Letta](https://github.com/letta-ai/letta) | 有状态 agent 平台：类 MemGPT 记忆分层，可自我改进 | 25k |
| [Google ADK](https://github.com/google/adk-python) | Google 官方 Agent Development Kit（A2A 协议原生支持） | 22k |
| [PydanticAI](https://github.com/pydantic/pydantic-ai) | 类型安全（Pydantic）的 Python agent 框架 | 20k |
| [ElizaOS](https://github.com/elizaOS/eliza) | 开源 agent 操作系统（AI16Z 团队，多 agent 运行时） | 20k |
| [CAMEL](https://github.com/camel-ai/camel) | 多 agent 协作框架与"Agent 规模定律"研究 | 18k |
| [AG2](https://github.com/ag2ai/ag2) | AutoGen 社区延续版（原 autogen 改名），持续活跃 | 5.0k |

### 3. 协议与标准

| 项目 | 说明 | ⭐ |
|------|------|---|
| [MCP Servers](https://github.com/modelcontextprotocol/servers) | 官方 MCP 服务器参考实现（filesystem/git/slack 等） | 91k |
| [Model Context Protocol (MCP)](https://github.com/modelcontextprotocol/modelcontextprotocol) | 模型上下文协议：工具/资源/提示标准化接入；[规范文档](https://modelcontextprotocol.io/) | 9.3k |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | MCP 官方 Python SDK（server + client） | 24k |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | 最快最 Pythonic 的 MCP server/client 构建库 | 28k |
| [Agent2Agent (A2A)](https://github.com/google/A2A) | Google 主导的企业级 agent 互操作协议（与 MCP 互补） | 26k |
| [AGENTS.md](https://github.com/agentsmd/agents.md) | agent 指令文件规范（"agent 界的 .gitignore"）；[agents.md](https://agents.md/) | 25k |
| [Agent Client Protocol (ACP)](https://github.com/agentclientprotocol/agent-client-protocol) | IDE 与编码 agent 的标准化通信协议 | 4.3k |

### 4. 评测 Harness 与基准实现

| 项目 | 说明 | ⭐ |
|------|------|---|
| [OpenAI Evals](https://github.com/openai/evals) | OpenAI 官方评测框架 + 基准注册表 | 20k |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | LLM 少样本评测事实标准（EleutherAI） | 14k |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | 真实 GitHub issue 修复基准（编码 agent 事实标准） | 5.9k |
| [AgentBench](https://github.com/THUDM/AgentBench) | 多环境 LLM-as-Agent 综合评测（ICLR 2024） | 3.8k |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | 真实计算机环境多模态 agent 评测（NeurIPS 2024） | 3.2k |
| [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) | 英国 AI 安全研究所官方评测框架（agent eval 优先） | 2.9k |
| [MLE-bench](https://github.com/openai/mle-bench) | ML 工程 agent 评测（Kaggle 竞赛环境） | 1.8k |
| [WebArena](https://github.com/web-arena-x/webarena) | 真实网页环境自主 agent 评测环境 | 1.6k |
| [τ-bench](https://github.com/sierra-research/tau-bench) | 工具-用户交互真实场景基准（含用户模拟） | 1.4k |

### 5. 沙箱与执行环境

| 项目 | 说明 | ⭐ |
|------|------|---|
| [Daytona](https://github.com/daytonaio/daytona) | 安全弹性基础设施：运行 AI 生成代码的沙箱/开发环境 | 72k |
| [E2B](https://github.com/e2b-dev/E2B) | 开源安全执行环境：面向企业级 agent 的真实工具沙箱 | 14k |

### 6. 可观测性、评测与安全平台

| 项目 | 说明 | ⭐ |
|------|------|---|
| [Langfuse](https://github.com/langfuse/langfuse) | 开源 AI 工程平台：tracing、LLM evals、prompt 管理（OTel 集成） | 35k |
| [Phoenix](https://github.com/Arize-ai/phoenix) | AI 可观测性与评测（Arize 开源版） | 12k |
| [AgentOps](https://github.com/AgentOps-AI/agentops) | agent 监控 SDK：成本追踪、基准测试、会话回放 | 5.8k |
| [Langtrace](https://github.com/Scale3-Labs/langtrace) | OpenTelemetry 标准的 LLM 端到端可观测性 | 1.2k |

### 7. 更多 Awesome 列表（聚合入口）

> 以下列表更全（其中 Picrew 版 350+ 条），适合查漏；本仓库侧重中文学习路径与论文自动化。

| 列表 | 说明 | ⭐ |
|------|------|---|
| [awesome-agent-harness (Picrew)](https://github.com/Picrew/awesome-agent-harness) | 实现优先的 agent harness 工程清单，350+ 条，9 大分类，含中英双语 | 1.8k |
| [awesome-agent-harness (AutoJunjie)](https://github.com/AutoJunjie/awesome-agent-harness) | harness 工程指南 + 全生命周期平台/编排器/运行时分类 | 525 |
| [Awesome-Agent-Harness (Gloriaameng)](https://github.com/Gloriaameng/Awesome-Agent-Harness) | 论文与系统并重的 harness 清单 | 361 |
| [awesome-agent-harness (RUCAIBox)](https://github.com/RUCAIBox/awesome-agent-harness) | 人大 AI Box：harness 论文/系统集 | 204 |
| [Awesome-Agent-Harness (HKUST-KnowComp)](https://github.com/HKUST-KnowComp/Awesome-Agent-Harness) | 港科大 KnowComp：agent harness 研究资源 | 70 |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | 最流行的 AI agent 通用清单 | 30k |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | MCP 服务器大全（900+） | 96k |
| [Awesome-MCP-ZH](https://github.com/yzfly/Awesome-MCP-ZH) | MCP 中文精选（中文社区维护） | 7.7k |
| [awesome-llm-agents](https://github.com/kaushikb11/awesome-llm-agents) | LLM agent 框架/工具清单 | 1.6k |
| [awesome-llm-powered-agent](https://github.com/hyp1231/awesome-llm-powered-agent) | LLM 驱动 agent 的框架/论文/教程清单 | 2.2k |

## 📖 经典论文（入门必读）

| 论文 | 主题 | arXiv |
|------|------|-------|
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | 推理 + 行动交替循环，agent 范式鼻祖 | 2210.03629 |
| [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) | 自监督工具学习 | 2302.04761 |
| [ToolLLM](https://arxiv.org/abs/2307.16789) | 大规模真实 API 上的工具学习 | 2307.16789 |
| [Language Agent Tree Search](https://arxiv.org/abs/2310.04406) | 树搜索 + ReAct 的统一推理/规划/行动 | 2310.04406 |
| [SWE-bench](https://arxiv.org/abs/2310.06770) | 真实 GitHub issue 上的编码 agent 评测 | 2310.06770 |
| [WebArena](https://arxiv.org/abs/2307.13854) | 真实网页环境中的自主 agent 评测 | 2307.13854 |
| [OSWorld](https://arxiv.org/abs/2404.07972) | 真实计算机环境的多模态 agent 评测 | 2404.07972 |
| [AgentBench](https://arxiv.org/abs/2308.03688) | 多环境 LLM-as-Agent 综合评测 | 2308.03688 |
| [GAIA](https://arxiv.org/abs/2311.12983) | 通用 AI 助手基准（人类级问题） | 2311.12983 |
| [τ-bench](https://arxiv.org/abs/2406.12045) | 工具-用户交互真实场景基准（含"用户模拟"） | 2406.12045 |
| [MLE-bench](https://arxiv.org/abs/2410.07095) | ML 工程 agent 评测（Kaggle 竞赛环境） | 2410.07095 |
| [A Survey on LLM-based Autonomous Agents](https://arxiv.org/abs/2308.11432) | LLM 自主 agent 综述（架构/应用/评估全景） | 2308.11432 |

## 🎓 学习资源

| 资源 | 说明 |
|------|------|
| [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | 经典论断："少写框架、多写简单可组合的循环" |
| [Anthropic: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) | 编码 agent 提示工程实践 |
| [Anthropic: How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/built-multi-agent-research-system) | 多 agent 编排真实案例 |
| [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 长任务 agent 的状态/恢复/可靠性 |
| [OpenAI: A Practical Guide to Building Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) | OpenAI 官方 34 页实战指南（模式/工作流/防幻觉） |
| [OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/) | 用 harness 约束与验证构建可靠 agent 软件 |
| [MCP 官方文档](https://modelcontextprotocol.io/) | 协议规范、SDK 与示例 |
| [DeepLearning.AI: AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) | LangChain 官方免费课程 |
| [anthropics/courses](https://github.com/anthropics/courses) | Anthropic 官方课程仓库 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | OpenAI 官方 cookbook（Agents SDK 示例） |

> 注：openai.com 对非浏览器访问一律返回 403（反爬机制），链接本身有效。

## 📖 基础知识

见 [basics/](basics/)：学习路径、[核心概念](basics/concepts.md)、[术语表](basics/glossary.md)、
[研究前沿](basics/research-frontiers.md)（安全 / Harnessed RL / 自演化 / 记忆与技能 / 评测基准）、
[学习资源](basics/resources.md)。

## 🤝 参与贡献

- 想收录某个框架/论文/资源？欢迎提 Issue 或 PR。
- 想手动触发论文更新？仓库 Actions 页面 → **weekly-arxiv-digest** → **Run workflow**。
- 开源项目链接与 ⭐ 数据在每次人工维护时复核（2026-09-28 复核过一轮）。

## 📄 License

[MIT](LICENSE)
