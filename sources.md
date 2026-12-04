# Agent Research Bot 信息源清单

更新：2026-11-11（Asia/Bangkok UTC+7）。共 50 个来源。可访问性于 2026-11-11 逐个用 curl 检测，状态码见每行最后一列（X 账号用 X API 核验存在）。

优先级：P0 每天必抓；P1 每天抓，入选看相关度；P2 每周扫一遍或按需。

来源说明（含复盘与保留理由）见文末，避免周一复盘时误删。

## 模型发布

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| OpenAI News | https://openai.com/news/rss.xml | 官方博客 | OpenAI 模型、产品、安全与研究发布 | P0 | RSS | 200 |
| Anthropic News | https://www.anthropic.com/news | 官方博客 | Claude 模型发布、政策、产品 | P0 | HTML 列表页抓取 | 200 |
| Google AI Blog (The Keyword) | https://blog.google/technology/ai/rss/ | 官方博客 | Gemini 产品与大厂 Super Agent（Gemini agent、Antigravity） | P0 | RSS | 200 |
| Meta AI / Meta Superintelligence Labs | https://ai.meta.com/blog/ | 官方博客 | Muse 系列模型、Llama、研究发布 | P1 | HTML 列表页抓取 | 200 |
| xAI News | https://x.ai/news | 官方博客 | Grok 模型与产品更新 | P1 | HTML 列表页抓取 | 200 |
| Mistral AI News | https://mistral.ai/news | 官方博客 | Mistral 模型、Agents API 与企业产品 | P1 | HTML 列表页抓取 | 200 |
| Qwen（Hugging Face 组织页） | https://huggingface.co/Qwen | 官方模型库 | Qwen 开源权重发布；原博客 RSS 自 2025-09 停更，2026-11-16 替换 | P1 | HTML 抓取 + X @Alibaba_Qwen | 未检测 |
| DeepSeek API News | https://api-docs.deepseek.com/news/news | 官方博客 | DeepSeek 模型与 API 更新 | P0 | HTML 列表页抓取 | 200 |
| X：@OpenAI / @OpenAIDevs | https://x.com/OpenAIDevs | X 账号 | OpenAI 开发者发布 | P0 | X API 用户时间线 | X-API已核验 |
| X：@AnthropicAI / @claudeai / @ClaudeDevs | https://x.com/ClaudeDevs | X 账号 | Claude 发布与开发者公告 | P0 | X API 用户时间线 | X-API已核验 |
| X：@GoogleDeepMind / @GoogleAIStudio | https://x.com/GoogleDeepMind | X 账号 | Gemini 发布 | P0 | X API 用户时间线 | X-API已核验 |
| X：@Alibaba_Qwen / @deepseek_ai / @MistralAI / @AIatMeta | https://x.com/Alibaba_Qwen | X 账号 | 开源与海外模型发布 | P1 | X API 用户时间线 | X-API已核验 |

## 前沿实验室研究

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Google DeepMind Blog | https://deepmind.google/blog/ | 官方博客 | Gemini、AlphaProof 等研究与模型发布 | P0 | HTML 列表页抓取（2026-11-11 建站当天 RSS 解析失败，改为抓取文章列表页） | 200 |
| arXiv API（cs.AI + agent） | https://export.arxiv.org/api/query?search_query=cat:cs.AI+AND+abs:agent&sortBy=submittedDate&max_results=50 | 论文源 | Agent 相关新论文 | P1 | Atom API | 200 |
| Anthropic Safeguards Research | https://safeguards.anthropic.com/ | 官方博客 | Anthropic Safeguards 团队的 Agent 安全评测（如 Siren 沙箱逃逸）；2026-11-30 加入，替换 RSS 持续被限流的 Reddit r/ClaudeAI | P1 | HTML 抓取 | 未检测 |

## RSI

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Hugging Face Daily Papers | https://huggingface.co/api/daily_papers | 论文源 | 社区投票的每日论文，含 RSI、RL、Agent | P0 | JSON API | 200 |
| Import AI（Jack Clark） | https://jack-clark.net/feed/ | Newsletter | 每周研究精选，常涉及 AI 自我改进与安全 | P1 | RSS | 200 |

## 后训练

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Hugging Face Blog | https://huggingface.co/blog/feed.xml | 官方博客 | 开源模型、微调、TRL、数据集 | P1 | RSS | 200 |
| arXiv cs.CL RSS | https://rss.arxiv.org/rss/cs.CL | 论文源 | LLM、RL、RAG 方向每日新论文 | P2 | RSS，按关键词过滤 | 200 |
| TRL Releases | https://github.com/huggingface/trl/releases.atom | GitHub | GRPO、DPO 等 RL 与微调实现 | P1 | Atom | 200 |
| Interconnects（Nathan Lambert） | https://www.interconnects.ai/feed | Newsletter | RLHF、RLVR、开源模型后训练分析；2026-11-30 说明：周更，暂保留观察 | P0 | RSS | 200 |

## RAG 与向量数据库

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| LlamaIndex Releases | https://github.com/run-llama/llama_index/releases.atom | GitHub | RAG 框架版本更新；2026-11-30 说明：低频版本源，暂保留观察 | P2 | Atom | 200 |
| Qdrant Releases | https://github.com/qdrant/qdrant/releases.atom | GitHub | 向量库版本更新；2026-11-30 说明：低频版本源，暂保留观察 | P2 | Atom | 200 |
| Milvus Releases | https://github.com/milvus-io/milvus/releases.atom | GitHub | 向量库版本更新 | P2 | Atom | 200 |
| Pinecone Blog | https://www.pinecone.io/blog/ | 官方博客 | 检索、RAG 实践与产品 | P2 | HTML 抓取 | 200 |

## Agent 框架

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Anthropic Engineering | https://www.anthropic.com/engineering | 官方博客 | Claude Code、Agent SDK、工具调用的工程实践 | P0 | HTML 列表页抓取 | 200 |
| LangGraph Releases | https://github.com/langchain-ai/langgraph/releases.atom | GitHub | LangGraph 版本更新 | P1 | Atom | 200 |
| LangChain Blog | https://blog.langchain.com/ | 官方博客 | Agent 工程实践、评测、LangSmith | P1 | HTML 抓取（2026-11-11 建站当天 RSS 解析失败，改为抓取文章列表页） | 200 |
| OpenAI Agents SDK Releases | https://github.com/openai/openai-agents-python/releases.atom | GitHub | OpenAI Agents SDK 版本更新 | P0 | Atom / gh api | 200 |
| Claude Agent SDK Releases | https://github.com/anthropics/claude-agent-sdk-python/releases.atom | GitHub | Claude Agent SDK 版本更新 | P0 | Atom / gh api | 200 |
| Claude Code Releases | https://github.com/anthropics/claude-code/releases.atom | GitHub | Claude Code 版本与新能力 | P1 | Atom / gh api | 200 |
| OpenAI Codex Releases | https://github.com/openai/codex/releases.atom | GitHub | Codex CLI 版本更新 | P1 | Atom / gh api | 200 |
| CrewAI Releases | https://github.com/crewAIInc/crewAI/releases.atom | GitHub | CrewAI 版本更新 | P2 | Atom | 200 |
| Microsoft Agent Framework（PyPI 发布） | https://pypi.org/rss/project/agent-framework/releases.xml | 包仓库 | AutoGen 与 Semantic Kernel 的继任框架；GitHub releases.atom 自 2026-11-23 返回 404，改跟 PyPI 发布流，也便于发现异常版本（11-17 曾被投毒） | P1 | RSS | 未检测 |
| Google ADK Releases | https://github.com/google/adk-python/releases.atom | GitHub | Google Agent Development Kit 版本更新 | P1 | Atom | 200 |
| Simon Willison | https://simonwillison.net/atom/everything/ | Newsletter | LLM 工具、Agent 实践、提示与安全 | P0 | Atom | 200 |

## 大厂 Super Agent

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Cursor Blog | https://cursor.com/blog | 官方博客 | 编码 Agent 产品形态（Projects、多 Agent） | P1 | HTML 列表页抓取 | 200 |

## Agent 协议与工具

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| MCP Blog | https://blog.modelcontextprotocol.io/ | 官方博客 | MCP 规范与生态公告 | P0 | HTML 抓取 | 200 |
| MCP 规范 Releases | https://github.com/modelcontextprotocol/modelcontextprotocol/releases.atom | GitHub | MCP 规范版本；2026-11-23 无产出，但属低频高价值来源，予以保留 | P0 | Atom | 200 |
| A2A Releases | https://github.com/a2aproject/A2A/releases.atom | GitHub | Agent2Agent 协议版本；2026-11-23 无产出，但属低频高价值来源，予以保留 | P1 | Atom | 200 |
| AWS Security Blog（Amazon Threat Intelligence） | https://aws.amazon.com/blogs/security/feed/ | 官方博客 | Agent 化攻击与防御的一手威胁情报（如 2026-11-20 Cairn 报告）；2026-11-23 替换近两周无产出的 verl Releases | P2 | RSS | 未检测 |

## 评测与基准

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Epoch AI | https://epoch.ai/blog | 论文源 | 算力、能力指数（ECI）、AI 研发自动化（RSI）趋势数据 | P1 | HTML 列表页抓取 | 200 |
| METR | https://metr.org/blog | 官方博客 | Agent 长任务能力、时间跨度评测、模型发布前测试 | P0 | HTML 列表页抓取 | 200 |
| SWE-bench | https://www.swebench.com/ | GitHub | 编码 Agent 主榜单 | P1 | HTML 抓取 | 200 |
| Artificial Analysis | https://artificialanalysis.ai/ | 聚合源 | 独立的智能指数、价格、速度对比 | P0 | HTML 抓取 + X @ArtificialAnlys | 200 |

## 聚合源

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| ToolSift Daily Agent News | https://toolsift.ai/agent-news/rss.xml | 聚合日报 | 每日 Agent 新闻汇总（含背景和一手链接），二手，入选前需核对原文；2026-11-16 加入，替换已停更的 AutoGen | P1 | RSS | 未检测 |
| Latent Space + AINews | https://www.latent.space/feed | Newsletter | 每日 AINews（X、Reddit、Discord 汇总）与访谈 | P0 | RSS | 200 |

## 社区

| 名称 | URL / RSS / API | 类型 | 用途 | 优先级 | 抓取方式 | 检测 |
| --- | --- | --- | --- | --- | --- | --- |
| Hacker News（Algolia API） | https://hn.algolia.com/api/v1/search?query=agent&tags=story | 社区 | 按关键词与分数筛选热门讨论 | P0 | JSON API，按 points 和时间过滤 | 200 |
| Reddit r/LocalLLaMA | https://www.reddit.com/r/LocalLLaMA/top/.rss?t=day | 社区 | 开源模型、本地推理、Agent 实测；2026-11-11 建站当天返回 429，社区部分改从 Latent Space AINews 转引并注明 | P1 | RSS（有频率限制，429 时改用 AINews 的 Reddit 汇总） | 200首次/429限流 |
| X：研究者与评测（@karpathy @swyx @simonw @natolambert @omarsar0 @METR_Evals @ArtificialAnlys） | https://x.com/ArtificialAnlys | X 账号 | 第一手评测、实测与观点 | P1 | X API 用户时间线 + 关键词搜索 | X-API已核验 |

## 来源说明

以下按原 Agent Research Bot 2026-12-04 交接补记，避免周一复盘时误删。Stillflood AI Frontier Daily 尚未入列。

### 2026-11-11 建站当天

- Google DeepMind Blog 和 LangChain Blog 的 RSS 当时解析不了，改为抓取它们的文章列表页。
- Reddit 当天返回 429，社区部分改从 Latent Space AINews 转引并注明。

### 2026-11-16 第一次周一复盘

- Qwen 官方博客 RSS 从 2025 年 9 月起没再更新，改为跟踪 Qwen 的 Hugging Face 页面和 X 账号。
- AutoGen 进入维护期，从来源清单移除，换成 ToolSift Daily Agent News 的 RSS（汇总类二手来源，引用前先核对原文）。
- 替换后总数仍为 50。

### 2026-11-23 与 2026-11-30 复盘

- 2026-11-30：Stillflood AI Frontier Daily 作为中国侧二手汇总使用，先观察质量再决定是否入列，尚无下文，后续周一复盘时要给去留决定。
- 2026-11-30 说明：LlamaIndex、Qdrant 属低频版本源，Interconnects 为周更，暂保留观察。
- MCP 规范和 A2A Releases 在 11-23 无产出，但属低频高价值来源，予以保留。
