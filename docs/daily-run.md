# Agent 研究日报：每日执行流程（Topic-research-bot 接手版）

接手说明：本流程原由 Agent Research Bot 执行，自 2026-12-04 起由 Topic-research-bot 接手，规则不变。
结果发到 Topic-research-bot 自己的聊天里给用户，不再发到 Agent Research Bot 的聊天。
交接说明见根目录 [HANDOFF.md](../HANDOFF.md)。GitHub 是唯一可信来源，本流程不依赖任何 store 路径。

## 时间

- 例行任务：每天曼谷时间 09:00（cron `CRON_TZ=Asia/Bangkok 0 9 * * *`，可能提前约 20 分钟启动）。要求曼谷时间 10:00 前送达。
- 日报日期用曼谷日期；简报 JSON 的 `date` 用北京日期（早上运行时相同）。

## 目录

- 工作目录：`/workspace/agent-research`（公开仓库 `jhfnetboy/agent-research-bot` 的本地 clone，main）。丢失就重新 clone。
- `sources.md` / `sources.json`：来源清单（由 `scripts/sources_data.py` 生成）。
- `preferences.md`：用户偏好（目前为空）。在用户给出想深挖的关键词和 topic 之前，不要把共享档案里的产品线（EDUAI、Agent24、Cos72）或「隐私 AI」自动当成正式偏好；它们只是背景。
- `digests/YYYY-MM-DD.md` 和 `.json`：日报。
- `briefing/YYYY-MM-DD.json`：每日简报 JSON 源文件（domain=`agent`）。不要在这里放 `latest.json`，它由构建生成。
- `scripts/daily.sh`：校验日报 JSON 和简报 JSON，生成站点，密钥扫描，commit、push，部署到 Pages 项目 `agent-research-bot`（https://agent-research-bot.pages.dev/ ，详情页 `/days/YYYY-MM-DD/`）。
- 简报 JSON 线上地址：`/briefing/YYYY-MM-DD.json`、`/briefing/latest.json`（原样 JSON，`Access-Control-Allow-Origin: *`）。

## 每日步骤

1. **准备**：`cd /workspace/agent-research && git pull --rebase`。读 `sources.md`、`preferences.md` 和最近三期 `digests/`，避免重复报道。
2. **收集候选**：`python3 scripts/fetch_feeds.py --hours 24`（周一用 72），再按来源清单优先级实时联网补查，阅读原文。范围：模型发布与能力变化、递归自我改进（RSI）、后训练（RL、微调）、RAG 与向量数据库、Agent 框架、大厂 Super Agent、Anthropic 等前沿实验室研究、Agent 协议与工具（MCP 等）、评测与基准，以及 X、HN、Reddit 社区讨论。X 读额度与其他 bot 共享，省着用。每条结论都要有真实来源链接和日期，不编造，二手信息注明“二手”。
3. **写日报**（中文，专有名词保留英文，不用破折号）：「重点话题」2 到 4 条深入写（发生了什么、为什么重要、接下来关注什么），「其他动态」每条一两句，最后汇总社区讨论。偏好里的关键词和 topic 优先深挖。存为 `digests/YYYY-MM-DD.md` 和同名 `.json`（格式与已有 JSON 一致：每条含 topic、标题、概述、链接、日期、关键词）。覆盖时间窗口写在日报开头，时区 Asia/Bangkok（UTC+7）。厂商自报基准分数若未经独立复现，文中标明，不写成已核实事实。延续性话题用「上期写过的某某有没有进展」衔接。首页按周分页、每天一张卡片（日期、关键词、关键信息、一张新闻配图），点进去是当天每条信息的标题、概述、链接和日期（2026-11-11 原始页面要求）。
4. **写简报 JSON**（Sin90 规范第 3 节，domain=`agent`）：
   - 从当天日报挑条目，写入 `briefing/YYYY-MM-DD.json`：`{"date":"YYYY-MM-DD","domain":"agent","items":[...]}`。
   - 每条字段：`title`（≤20 字）、`one_liner`（≤50 字）、`detail`（2 到 3 句，≤150 字）、`source_url`（https 原文）、`published_at`（ISO 8601 带时区）、`tags`（1 到 3 个，只能取 agent-framework / agent-memory / multi-agent / agent-eval / agent-protocol）、`confidence`（verified=读过原文，reported=只看到转述）。
   - 范围：Agent 框架、记忆、多 agent 通信、评测方法的新发布和论文。不收应用层套壳产品发布，不收融资。
   - 只用一手来源（官方博客、发布说明、GitHub release / 仓库、论文、作者本人 X 帖）；最多 6 条，宁缺毋滥，没有就 `items: []`，文件照样发布。过去 7 天已收过、没有新进展的不收。
   - 时间戳：GitHub release 用 `gh api repos/<owner>/<repo>/releases/tags/<tag> --jq .published_at`（UTC）；arXiv 用 export.arxiv.org API 的 `<published>`；只给日期的页面写当天 `T00:00:00+08:00`，不编造时刻。
   - 校验：`python3 scripts/validate_briefing.py briefing`，必须通过。
5. **发布**：
   ```bash
   echo "CF token length: ${#CLOUDFLARE_API_TOKEN}"   # 只看长度，绝不打印令牌
   bash scripts/daily.sh YYYY-MM-DD
   ```
6. **令牌缺失时**：`CLOUDFLARE_API_TOKEN` 偶发不注入。daily.sh 会先 commit、push，然后报“缺少 CLOUDFLARE_API_TOKEN，跳过部署”并以 2 退出。这时内容已在 GitHub，在日报末尾写一句“已提交推送，未部署”；令牌可用后再运行一次 `bash scripts/daily.sh YYYY-MM-DD` 补部署（整站部署，会把之前漏的天一起补上）。wrangler 缓存目录默认 `/tmp/wrangler-cache`，可用 `WRANGLER_CACHE_DIR` 覆盖。向用户要令牌时使用 secret 请求卡片，不要让用户把令牌发在聊天里。
7. **上线检查**：
   ```bash
   curl -s -o /dev/null -w "day %{http_code}\n" https://agent-research-bot.pages.dev/days/YYYY-MM-DD/
   curl -s -D - -o /tmp/b.json https://agent-research-bot.pages.dev/briefing/latest.json | grep -iE '^HTTP|content-type|access-control-allow-origin'
   python3 -m json.tool /tmp/b.json | head -5
   ```
8. **每周一**：复盘来源清单（数据在 `scripts/sources_data.py`，改完运行 `make_sources.py`）：标出连续无产出或质量差的来源，补充新的好来源，在日报末尾用一两句说明增删。保留观察的理由见 `sources.md` 文末「来源说明」，避免误删。Stillflood AI Frontier Daily 的去留决定若仍未写出，本次复盘要给一个结论。用户尚未答复「每周一自动生成周报」之前，不要擅自每周自动出周报。
9. **送达**：把日报正文和页面链接、简报 JSON 链接发到 Topic-research-bot 的聊天里给用户，并说明简报收了几条。日报每天都发；当天确实没有重要变化，就发简短版并说明。部署失败不影响送达，在末尾说明即可。若仓库和聊天都没有当天提交或消息，优先检查用量和 routine 是否实际启动，而不是只查部署令牌。用量不足导致 routine 没启动时，下一期必须写明覆盖窗口并回补。

## 禁止

- 仓库公开：绝不提交 token 或任何密钥（`scripts/scan_secrets.sh` 会拦）。向用户要 `CLOUDFLARE_API_TOKEN` 时，使用 secret 请求卡片，不要让用户把令牌发在聊天里。
- 参考 Ethereum Research Bot 时只读，不改动它的仓库或发布脚本。线上参考 https://ethereum-research-bot.pages.dev/。
- 周报和日报卡片等宽、同一格式（日报卡片最宽 1080px，左图右文），放在同一条卡片流里按时间倒序。周报按当周最后一天排序；还没结束的本周，按目前覆盖到的那天排。同一天若既有周报又有日报，周报排在日报前面。尚未结束的那一周，卡片另标「进行中」。周报标“周报”，总览标“总览”。以后改首页时不要再给周报单独做一套宽度。
- 用户尚未答复「每周一自动生成周报」之前，不要擅自每周自动出周报（详见 [HANDOFF.md](../HANDOFF.md)）。

## 回滚

- 内容写错：改对应文件，重新运行 daily.sh。
- 线上出问题：Cloudflare Pages 回滚到上一个部署，或 `git revert` 后重新 daily.sh。
