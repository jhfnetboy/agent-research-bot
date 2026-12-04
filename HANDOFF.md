# 交接说明：Agent 研究日报（Agent Research Bot 交给 Topic-research-bot）

整理：2026-12-04（Asia/Bangkok UTC+7）。原 Agent Research Bot 的交接内容在这里存档，避免只留在聊天里。
自 2026-12-04 起由 Topic-research-bot 接手，规则不变。GitHub `jhfnetboy/agent-research-bot`（公开，main）是唯一可信来源，工作副本 `/workspace/agent-research`。
同日原 bot 又补交了 8 条说明，按其所称历史记录在对应各节，不是接手方独立核实过的结论。

## 1. 例行任务

- Agent 研究日报：每天曼谷时间 09:00（cron `CRON_TZ=Asia/Bangkok 0 9 * * *`），10:00 前送达。
- 每日步骤见 [docs/daily-run.md](docs/daily-run.md)。

## 2. 参考以太坊站点（只读）

- 参考 Ethereum Research Bot 时只读，不改动它。
- 用户 2026-11-11 原话：实现方式可借鉴共享电脑上的站点代码、部署流程和每日 routine，只换成 Agent 开发的内容和来源，并加上首页按周分页；只读它的文件，不要改动它的任何东西。
- 线上参考 https://ethereum-research-bot.pages.dev/。
- 现在两个日报都由同一个 bot 接手，这条边界仍然有效，不要为了改 Agent 站而去改以太坊仓库或它的发布脚本。

## 3. 周报

- `weekly/*.json`（W20 到 W46，含 `2026-W43_W46-overview` 和 `2026-W20_W46-overview` 两个总览）由 `scripts/build_weekly.py` 和 `scripts/build_weekly_h1.py` 生成，数据在 `scripts/weekly_data.py` 和 `scripts/weekly_data_h1.py`。
- 原 bot 给用户的提议：把周报做成每周一自动生成。用户尚未答复。
- 周报目前停在 2026-W46。半年回溯是 2026-11-11 按用户要求补到 W20 至 W46。此后因「每周一自动生成周报」提议用户未答复，W47、W48、进行中的 W49 都没有周报。若用户同意自动周报，先决定是否回补这几周及是否更新半年总览。在那之前不要擅自每周自动出周报。

## 4. 首页卡片流

- 首页按 ISO 周分页，最新一周在首页；往前翻页时，该周的周报出现在对应周页面里。
- 日报和周报在同一个卡片流里，按时间倒序。周报标“周报”，总览标“总览”。尚未结束的那一周，卡片另标「进行中」。
- 周报按当周最后一天排序；还没结束的本周，按目前覆盖到的那天排。同一天若既有周报又有日报，周报排在日报前面。
- 日报卡片最宽 1080px，左图右文。2026-11-11 曾出现周报卡片单独样式、撑满屏幕、没有配图两栏布局的问题，后已改成与日报同一套样式。以后改首页时不要再给周报单独做一套宽度。
- 建站时的页面要求（2026-11-11）：首页按周分页、每天一张卡片（日期、关键词、关键信息、一张新闻配图），点进去是当天每条信息的标题、概述、链接和日期。

## 5. 阅读与去重

- 长日报阅读：把 md 按约 3,800 字符拆到 /tmp 分段读，避免截断。
- 去重：每期默认读最近三期 digests/；周一的回看窗口是 72 小时（`fetch_feeds.py --hours 72`）。

## 6. 来源

- X 额度是共享的：社区讨论尽量用 AINews、HN 做二手转引，只在必要时调用 X API。
- Reddit RSS 常被限流，Reddit 内容一般通过 AINews 转引，并标“二手”。
- 每周一复盘来源清单（`scripts/sources_data.py`，改完运行 `make_sources.py`），总数保持在 50 个左右。保留观察的理由写在 [sources.md](sources.md) 文末「来源说明」，避免复盘时误删。
- 替换与复盘记录（原 bot 所述）：
  - 2026-11-11 建站当天：DeepMind 和 LangChain 的 RSS 解析不了，改为抓取它们的文章列表页；Reddit 当天返回 429，社区部分改从 Latent Space AINews 转引并注明。
  - 2026-11-16 第一次周一复盘：Qwen 官方博客 RSS 从 2025 年 9 月起没再更新，改为跟踪 Qwen 的 Hugging Face 页面和 X 账号；AutoGen 进入维护期，从来源清单移除，换成 ToolSift Daily Agent News 的 RSS（汇总类二手来源，引用前先核对原文）；替换后总数仍为 50。
  - 2026-11-23：verl Releases 换成 AWS Security Blog；Microsoft Agent Framework 的 GitHub 源返回 404，改为跟踪 PyPI 发布。MCP 规范和 A2A Releases 在 11-23 无产出，但属低频高价值来源，予以保留。
  - 2026-11-30：r/ClaudeAI 换成 safeguards.anthropic.com。LlamaIndex、Qdrant 属低频版本源，Interconnects 为周更，暂保留观察。Stillflood AI Frontier Daily 作为中国侧二手汇总使用，先观察质量再决定是否入列，尚无下文，后续周一复盘时要给去留决定。

## 7. 用户偏好与写作习惯

- 用户可能给日报内容打标签、选偏好关键词，存到 `preferences.md`（目前为空）；重点话题优先写这些。
- 第二个尚未答复的提议：2026-11-11 起多次请用户给出想深挖的关键词和 topic 存进 preferences.md，用户一直没答复（11-21 日报末尾又问过）。在用户给出前，不要把共享档案里的产品线（EDUAI、Agent24、Cos72）或「隐私 AI」自动当成正式偏好；它们只是背景。
- 用户最早的要求：每张卡片要有当日关键词和一张新闻配图（`scripts/fetch_image.py` 负责，遇到 403 时改用原文页面的 og:image）。
- 中文写作，专有名词保留英文，不用破折号；每条都附来源链接和日期，不编造；二手信息标“二手”。
- 厂商自报基准分数若未经独立复现，文中标明，不写成已核实事实。
- 延续性话题用「上期写过的某某有没有进展」衔接。
- 覆盖时间窗口写在日报开头，时区 Asia/Bangkok（UTC+7）。

## 8. 令牌与密钥

- 不要在聊天里要 token，用 secret 请求卡片向用户要 `CLOUDFLARE_API_TOKEN`。仓库公开，绝不能提交 token 或任何密钥。
- `CLOUDFLARE_API_TOKEN` 偶发不注入：daily.sh 先 commit、push，再以退出码 2 提示跳过部署；令牌可用后重跑补部署。

## 9. 发布与已知问题

- `bash scripts/daily.sh YYYY-MM-DD`：校验日报 JSON 和简报 JSON，生成站点，密钥扫描，commit、push，部署到 Pages 项目 `agent-research-bot`（https://agent-research-bot.pages.dev/）。
- 简报 JSON（Sin90 规范，domain=`agent`）：`briefing/YYYY-MM-DD.json`，线上 `/briefing/YYYY-MM-DD.json` 与 `/briefing/latest.json`。
- wrangler 报缓存权限错误时，设置 `WRANGLER_CACHE_DIR=/tmp/...`，daily.sh 已内置默认值 `/tmp/wrangler-cache`。
- 日报每天都发；无重要变化发简短版。部署失败不影响送达，末尾说明。用量不足导致 routine 没启动时，下一期必须写明覆盖窗口并回补。
- 已知问题（原 bot 所述）：
  - 2026-11-19、11-20 两期漏发，11-21 那期合并覆盖 11-18 到 11-21，并补报 11-17 已发布但前几期未覆盖的内容。
  - 11-21、11-22 部署因 wrangler 无法写入 root 拥有的 `/node_modules/.cache` 失败，改设 `WRANGLER_CACHE_DIR` 后成功，已写入 daily.sh（commit 664f8b1）。
  - 11-26、11-27 没出刊，11-28 回补 11-25 上午到 11-28 上午；当时 routine 没跑起来，Echo 一侧判断是账户没有可用的 Grok Bot 用量。若再出现仓库和聊天都没有当天提交或消息，优先检查用量和 routine 是否实际启动，而不是只查部署令牌。
  - 11-29 起多次缺 `CLOUDFLARE_API_TOKEN`（11-30 除外），12-01 到 12-04 的积压部署已补上。
