# Stringers（什么值得做）

面向独立开发者和小团队的 App 市场情报站。每天追踪哪些小产品突然涨起来、为什么涨，并收录 50 多万个 App 的收入估算、榜单、评论和广告数据。

- 主页：<https://stringers.io/>，英文版 <https://stringers.io/en/>
- 语言：中文、英文
- 核实日期：2026-12-28

## 适合查什么

- 今天哪些小产品突然涨了，原因是什么
- 哪些 App 赛道有新人进场并且赚到钱
- 哪些新 App 已经有收入，还没人跟进
- 某个 App 的收入估算、下载、评论、榜单和广告
- 获客、冷启动和变现的具体做法，附真实案例

它还有付费墙流程、UI 风格、动效、商店页和过审检查等资料，做 App 时可以查。

## 怎么读

### 1. 直接读网页的 Markdown 版

不需要登录，适合快速浏览。

| 想知道什么 | 地址 |
|---|---|
| 今日机会和市场动态 | `https://stringers.io/index.md` |
| 各榜单当天的前几名 | `https://stringers.io/today.md` |
| 增长和变现打法 | `https://stringers.io/plays/index.md` |
| 实战指南目录 | `https://stringers.io/playbooks/index.md` |
| 独立开发者收入统计 | `https://stringers.io/stats/indie-revenue.md` |
| 全站索引 | `https://stringers.io/llms.txt` |

多数页面都有 Markdown 版：把网址里的 `.html` 换成 `.md`，目录页在末尾加 `index.md`。App 库（`/appdb/`）和市场动态列表页（`/feed/`）没有，用下面的接口查。

### 2. 用试查接口查数据库

不需要登录，每天 20 次。请求格式固定，换 `tool` 和 `args` 就能查不同内容：

```bash
curl -s -X POST https://stringers.io/mcp/trial/call \
  -H 'Content-Type: application/json' \
  -d '{"tool":"feed","args":{"limit":10}}'
```

| 想知道什么 | `tool` | `args` 示例 |
|---|---|---|
| 最新一天的市场动态 | `feed` | `{"limit":10}` |
| 某个主题的市场动态 | `feed` | `{"q":"TikTok","limit":10}` |
| 热门赛道 | `list_waves` | `{"q":"记账","limit":10}` |
| 一条赛道的完整分析 | `get_wave` | `{"key":"赛道的 key"}` |
| 已有收入、还没人跟进的新 App | `list_early_apps` | `{"limit":10}` |
| 按功能或名字找 App | `search_apps` | `{"query":"AI 记账","limit":10}` |
| 一个 App 的档案 | `get_app` | `{"key":"App 名称、商店链接或 key"}` |
| 按获客方式找案例 | `plays` | `{"case_q":"Reddit","limit":10}` |

列表结果里带有 `key`，用它继续查详情。

### 3. 领免费 API Key，使用全部工具

在 [stringers.io/start.html](https://stringers.io/start.html#key) 用手机号或 Google 账号登录领取，公测期免费。有了 Key，额度更高，还能批量读差评、对比竞品和运行 SQL 查询。

接入 Claude Code，把 `<token>` 换成自己的 Key：

```bash
claude mcp add --transport http --scope user stringer https://stringers.io/mcp/<token>
```

也可以安装 [官方 Skill](https://github.com/komako-workshop/stringers)，支持 Claude Code、Cursor 和 Codex 等工具：

```bash
npx skills add komako-workshop/stringers
```

## 注意事项

- 收入和下载量多为估算值，引用时写明“估算”和数据日期。各数据库的来源和覆盖范围见[数据说明](https://stringers.io/about.md)。
- 市场动态里的上涨原因有些是推断，原文会标明，转述时保留。
- 试查接口返回 429 表示当天次数用完，返回 403 表示这个工具需要 API Key。
- `https://stringers.io/apps/index.md` 接近 1 MB，`github/index.md` 约 500 KB。查具体产品用试查接口，不要整页读取。
- API Key 相当于密码，MCP 地址里也包含它，不要写进公开的仓库或对话。
