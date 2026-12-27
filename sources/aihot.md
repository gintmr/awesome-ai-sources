# AIHOT

数字生命卡兹克出品的中文 AI 资讯站，从 X、微信公众号、RSS 和官方博客等数百个信源里筛选内容，配中文摘要。

- 主页：<https://aihot.news/>
- 语言：中文，另有英文版
- 核实日期：2026-12-28

## 适合查什么

- 过去 24 小时或最近 7 天的 AI 要闻
- 某家公司、产品、模型或人物最近 7 天的动态
- 当前热点，以及一个热点事件的来龙去脉
- AI 日报、周报和月报
- 大模型排名和 API 价格

## 怎么读

首选给 Agent 的接口。它返回整理好的中文 Markdown，不需要登录或 API Key。

| 想知道什么 | 地址 |
|---|---|
| 过去 24 小时的精选 | `https://aihot.news/api/v1/agent/latest` |
| 最近一周的精选 | `https://aihot.news/api/v1/agent/latest?window=7d` |
| 只看某一类 | 在上面的地址后加参数 `category`，可选 `ai-models`、`ai-products`、`industry`、`paper`、`tip`、`opinion` |
| 按关键词查最近 7 天 | `https://aihot.news/api/v1/agent/search?q=关键词` |
| 当前热点 | `https://aihot.news/api/v1/agent/hot` |
| 最新一期日报 | `https://aihot.news/api/v1/agent/daily` |
| 指定日期的日报 | `https://aihot.news/api/v1/agent/daily/2026-12-27` |
| 最新一期周报、月报 | `https://aihot.news/api/v1/agent/weekly`、`https://aihot.news/api/v1/agent/monthly` |
| 大模型排名 | `https://aihot.news/leaderboard.md` |
| 大模型 API 价格 | `https://aihot.news/leaderboard/prices.md` |

请求时必须开启压缩，curl 要加 `--compressed`：

```bash
curl -s --compressed "https://aihot.news/api/v1/agent/latest?window=7d&category=tip"
```

中文关键词要做 URL 编码，否则返回 400。可以交给 curl 处理：

```bash
curl -s --compressed -G https://aihot.news/api/v1/agent/search --data-urlencode "q=智能体"
```

完整用法见 AIHOT 自己维护的[给 Agent 的使用说明](https://aihot.news/api/v1/agent)，两边不一致时以它为准。

其他入口：

- MCP：`https://aihot.news/api/mcp`，适合支持远程 MCP 的客户端。2026-12-28 测试时多次返回 522，未能连通，使用前先试一次
- Agent Skill：[安装说明](https://aihot.news/aihot-skill/README.md)
- RSS：[精选](https://aihot.news/feed.xml)、[日报](https://aihot.news/feed/daily.xml)
- 机器可读的站点说明：[llms.txt](https://aihot.news/llms.txt)

## 注意事项

- 网站首页依赖 JavaScript，直接用 curl 抓取拿不到正文。
- 不开压缩的接口和 RSS 请求会返回 406。
- 每个 IP 每小时合计最多 150 次请求，超出后暂停访问 1 小时。每分钟超过约 60 次会返回 429，按响应里的 `Retry-After` 等待。
- 关键词搜索覆盖最近 7 天。更早的内容查对应日期的日报，或者对应的周报、月报。
- 接口提供摘要。引用数字和原话前，打开条目里的原文链接核对。
- 个人非商业、公益非商业和组织内部使用免费。对外的商业产品、收费服务和批量再分发需要先取得书面授权，详见[公开使用规则](https://aihot.news/terms)。
