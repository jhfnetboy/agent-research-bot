# 交接说明：Agent 研究日报（Agent Research Bot 交给 Topic-research-bot）

整理：2026-12-04（Asia/Bangkok UTC+7）。原 Agent Research Bot 的交接内容在这里存档，避免只留在聊天里。
自 2026-12-04 起由 Topic-research-bot 接手，规则不变。GitHub `jhfnetboy/agent-research-bot`（公开，main）是唯一可信来源，工作副本 `/workspace/agent-research`。

## 1. 例行任务

- Agent 研究日报：每天曼谷时间 09:00（cron `CRON_TZ=Asia/Bangkok 0 9 * * *`），10:00 前送达。
- 每日步骤见 [docs/daily-run.md](docs/daily-run.md)。

## 2. 周报

- `weekly/*.json`（W20 到 W46，含 `2026-W43_W46-overview` 和 `2026-W20_W46-overview` 两个总览）由 `scripts/build_weekly.py` 和 `scripts/build_weekly_h1.py` 生成，数据在 `scripts/weekly_data.py` 和 `scripts/weekly_data_h1.py`。
- 原 bot 给用户的提议：把周报做成每周一自动生成。用户尚未答复。

## 3. 首页卡片流

- 日报和周报在同一个卡片流里，卡片宽度和格式相同，按时间倒序。
- 周报标“周报”，总览标“总览”。

## 4. 阅读与去重

- 长日报阅读：把 md 按约 3,800 字符拆到 /tmp 分段读，避免截断。
- 去重：每期默认读最近三期 digests/；周一的回看窗口是 72 小时（`fetch_feeds.py --hours 72`）。

## 5. 来源

- X 额度是共享的：社区讨论尽量用 AINews、HN 做二手转引，只在必要时调用 X API。
- Reddit RSS 常被限流，Reddit 内容一般通过 AINews 转引，并标“二手”。
- 每周一复盘来源清单（`scripts/sources_data.py`，改完运行 `make_sources.py`），总数保持在 50 个左右。替换记录：
  - verl Releases 换成 AWS Security Blog（2026-11-23）。
  - Microsoft Agent Framework 的 GitHub 源返回 404，改为跟踪 PyPI 发布。
  - r/ClaudeAI 换成 safeguards.anthropic.com（2026-11-30）。

## 6. 用户偏好与格式

- 用户可能给日报内容打标签、选偏好关键词，存到 `preferences.md`（目前为空）；重点话题优先写这些。
- 用户最早的要求：每张卡片要有当日关键词和一张新闻配图（`scripts/fetch_image.py` 负责，遇到 403 时改用原文页面的 og:image）。
- 中文写作，专有名词保留英文，不用破折号；每条都附来源链接和日期，不编造；二手信息标“二手”。

## 7. 发布与已知问题

- `bash scripts/daily.sh YYYY-MM-DD`：校验日报 JSON 和简报 JSON，生成站点，密钥扫描，commit、push，部署到 Pages 项目 `agent-research-bot`（https://agent-research-bot.pages.dev/）。
- 简报 JSON（Sin90 规范，domain=`agent`）：`briefing/YYYY-MM-DD.json`，线上 `/briefing/YYYY-MM-DD.json` 与 `/briefing/latest.json`。
- wrangler 报缓存权限错误时，设置 `WRANGLER_CACHE_DIR=/tmp/...`，daily.sh 已内置默认值 `/tmp/wrangler-cache`。
- `CLOUDFLARE_API_TOKEN` 偶发不注入：daily.sh 先 commit、push，再以退出码 2 提示跳过部署；令牌可用后重跑补部署。
- 仓库公开：绝不提交 token 或任何密钥。
