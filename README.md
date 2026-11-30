# tg-sentiment-trader

监控 Telegram 散户投机群的聊天记录，用大模型做**群体情绪分析**，作为反向交易（contrarian）的参考信号。

所有分析结果**只发给你自己**（自建 Bot 私聊，或 Telegram「已保存消息」），**绝不发到群里** —— 纯只读监控，不会在群内留下任何痕迹。

## 核心：四档情绪分析漏斗

实时监控按每 `SENTIMENT_BATCH_SIZE`(默认 20) 条消息触发一次。先用一次轻量评分（不调行情）打分，再按**情绪绝对值**决定分析深度，逐级递增成本：

| 情绪绝对值 | 档位 | 分析内容 | 调实时行情 | 单票分析 |
|---|---|---|---|---|
| `< 0.5` | 轻量 | 情绪总览（分数 + 一句点评），只落库不推送 | ❌ | ❌ |
| `0.5 ~ 0.6` | 🔍 简单分析 | 深度情绪剖析（分歧/群体行为/Top资产） | ❌ | ❌ |
| `0.6 ~ 0.65` | 👀 进入监控区 | 深度剖析 + 行情视角（斐波那契/ORB） | ✅ | ❌ |
| `>= 0.65` | 🔥 主要监控 | 上面全部 + Top3 资产逐个单票分析 | ✅ | ✅ |

> 阈值都可在 `.env` 调（见下方配置）。轻量评分负责决定是否进入复核；深度分析完成后会按最终分数重新确认档位，避免低分结果误挂监控区。

### 实时告警：深度复核达到门槛才推送

每批结果都会落库（Dashboard 可看），但只有深度复核后 `|score| >= ALERT_MIN_ABS_SCORE`(默认 0.5) 或 `heat >= ALERT_MIN_HEAT`(默认 0.85) 才推送。同一个群 `ALERT_COOLDOWN_MINUTES`(默认 30) 分钟内只推一次，除非这次强度比上次高出 `ALERT_ESCALATION_DELTA`(默认 0.05)。冷却状态在内存里，重启清零。

推送出口：配置了 `TELEGRAM_BOT_TOKEN` 就由自建 Bot 私聊推给你（手机会响铃；需先给 bot 发一次 `/start`，chat_id 用 `TG_MY_USER_ID`）；没配则退回「已保存消息」。日报、发言追踪、排行榜等定时报告和分析失败通知走同一出口，长文本会自动分段。

### 黑话词典自动学习

每批消息额外跑一次轻量资产识别：群里出现词典（`assets.json`）里没有的**俗称**（外号、谐音、错别字变体；正式名、代码、指数不算），先用 Yahoo 验证代码真实存在，再由 Bot 静音推一条「🆕 新黑话待确认」，带 ✅/❌ 按钮。点 ✅ 写入数据库 `asset_aliases`，下一批分析立刻生效；点 ❌ 以后不再问。`assets.json` 不会被改写，手工条目和学到的条目在读取时合并。需要配置 `TELEGRAM_BOT_TOKEN` 才能一键确认，否则候选只落库。按钮点击由监听进程接收，非运行时段（晚上、周末）点的按钮会在下次启动时补处理；Telegram 只保留 24 小时内的点击，超过 24 小时仍未决定的候选会在启动时带新按钮重发一次。

### 行情交叉验证

每条情绪告警末尾附两类对照，用来区分"群里瞎激动"和"市场真在动"：

- **📐 价格背离**：群内恐慌但日经（`REPORT_BENCHMARKS` 第一个）跌不到 1% → 情绪可能过度反应；群内亢奋但涨不到 0.5% → 追高力量可能衰竭。
- **🧭 群内读数**：方向、烈度和一句话总结，放在对照块最上面，方便和下面的市场数据直接比。
- **🌡️ 波动率**：VIX（Yahoo）和日经 VI（日经官方每日 CSV，前一交易日收盘）。VIX≥25 或日经 VI≥30 算恐慌。
- **📊 市场温度**（替代 CNN 恐惧贪婪指数，后者拦截程序访问）：日经相对 25 日均线乖离率（≥+5% 过热、≤-5% 超卖）和标普 500 相对 125 日均线（CNN 指数的动量分项，≥+8% 过热、≤-2% 超卖）。
- 任一外部指标恐慌即算外部恐慌，至少一半偏放松/过热才算外部放松；与群内同向时标「✅ 双重确认」，最后一行 💡 把背离和外部共振合成一句结论。
- **提及异动**推送也附群里对该股的看法（看多/看空/中性/分歧计数）和原话。

阈值集中在 `src/market-signals.ts`。

### 提及量异动

每批识别出的资产提及按 Yahoo symbol 归一落库（`asset_mentions`）。近 `MENTION_WINDOW_MINUTES`(30) 分钟被提 ≥ `MENTION_SPIKE_MIN_COUNT`(8) 次，且是过去 `MENTION_LOOKBACK_DAYS`(7) 天里"有人说话的同长度时段"平均值的 `MENTION_SPIKE_RATIO`(4) 倍以上，就推送「🗣️ 提及异动」。同一只票冷却 `MENTION_COOLDOWN_MINUTES`(120) 分钟，期间提及数翻倍才再推。`MENTION_WATCHLIST` 可只盯指定 symbol（如 `8035.T,6857.T,NVDA`）。提及记录不足 1 天时只记录不推送（基线预热）。

### 告警事后验证

每次推送告警都会记下当时的日经和相关个股价格（`alert_outcomes`），之后回填告警后第 1、第 5 个交易日收盘的涨跌：监听进程工作日 16:30 跑一次，19:05 日报顺带跑一次，也可手动 `pnpm outcomes`（同时打印汇总）。Dashboard「告警事后验证」面板按恐慌/亢奋/提及异动分类，显示平均涨跌和 5 日反转率，用来校准上面的门槛。

行情上下文走 Yahoo Finance（实时报价 / 斐波那契回撤 / ORB 开盘区间 / 新闻），全程带缓存和失败降级；取不到数据时会明确约束模型**不许编造价位**。

## 独立日报脚本

除了实时监控，还有两条互相独立的按需分析命令（同样只发给你自己：Bot 私聊或「已保存消息」）：

- **`pnpm panic`** — 👻 鬼叫指数日报：区分交易鬼叫与全群烈度，结合真实大盘行情给出稳定性评分和条件式行情推演。
- **`pnpm summary`** — 📋 今日综合总结：一次性分析当天 JST 09:00 至执行时刻的全部群消息，并结合配置的大盘行情总结普通讨论、情绪和市场状态；不包含鬼叫指数或个股详情。
- **`pnpm user-report`** — 👤 发言追踪：只看 `TG_WATCH_USER_IDS` 里指定成员的发言，整理他提到的股票、态度和原话，对带代码的前 3 个标的结合实时行情做对照分析，并附上全部原文。默认统计当天 00:00 至当前，可用 `--since 12:00 --until 19:00` 指定区间。监听运行期间想定时触发，请设 `USER_REPORT_CRON`（如 `0 12 * * 1-5`），由监听进程复用同一连接发送。

## 快速开始

```bash
pnpm install

# 1. 配置环境变量
cp .env.example .env   # 然后填入你的凭证（见下）

# 2. 登录 Telegram（首次，会让你输手机号/验证码，session 存到 session.txt）
pnpm auth

# 3.（可选）列出你加入的群，方便拿到群 username / chat id
pnpm list-groups

# 4.（可选）提前初始化 SQLite；启动监控时也会自动初始化
pnpm init-db

# 5. 启动实时监控
pnpm start          # 或 pnpm dev（带热重载）
```

## 数据持久化

监控数据保存在本地 SQLite 文件 `data/tg-sentiment.db`，不需要单独启动数据库服务。当前包含三张核心表：

- `messages`：每条 Telegram 原始消息，使用 `group_id + tg_message_id` 去重。
- `batches`：一次情绪分析的分数、档位、摘要、结果和状态。
- `batch_messages`：记录一次分析具体使用了哪些消息。

消息到达后会先写入 `messages`，再进入内存 batch。原始消息通过 Telegram ID 幂等写入，不会因为重启而重复；每次启动会为当天全部消息新增一次 `preheat` 总结快照，启动后的实时消息才按 batch size 分析。`data/` 默认不会提交到 Git。

### 定期清理旧数据

```bash
pnpm prune --dry-run          # 预演：只统计会清理多少
pnpm prune                    # 保留最近 6 个月，更早的批次和消息先归档再删除
pnpm prune --months 3         # 自定义保留月数
```

清理前会把要删除的数据导出到 `data/archive/prune-*.jsonl.gz`（gzip 压缩的 JSON Lines），归档文件默认保留 12 个月（`--archive-months` 可调）。跨越截止线的批次会整批保留，连同它引用的来源消息，避免详情里丢消息。

不需要手写 SQL 就能检查数据库：

```bash
pnpm db:inspect
```

该命令通过 `db.ts` 的查询函数显示数据量、最近消息和最近分析批次。查询层目前提供：

- `getRecentMessages()`：读取最近消息。
- `searchMessages()`：按群组、关键词和时间范围搜索。
- `getBatchesInRange()`：读取指定范围的分析结果。
- `getDatabaseStats()`：统计消息、批次和关联数量。

### 历史批次规则回放

先从已有 batch 生成只含 quick score、heat 和历史档位的快照，再用固定快照回放路由判断：

```bash
pnpm replay:snapshot --batch 231
pnpm replay --batch 231
pnpm replay --batch 231 --heat-deep-min 0.4
```

快照保存在 `data/replay/fixtures/batch-<id>.json`，已存在时不会覆盖；回放报告另存于 `data/replay/reports/`。读取业务数据库时使用只读连接，回放本身只读取快照并复用生产路由函数，不调用模型、不访问 Telegram，也不发送告警。默认 score/heat 门槛分别为 0.5/0.6；报告记录本次实际门槛及快照 SHA-256。历史 batch 未保存完整原始门槛，因此新旧决策不同时不能直接判定为代码回归。若新规则要求 Deep，报告只写 `deep_required`，不推测 Deep 分析或最终档位。

## MCP 查询入口

项目提供了一个最小 MCP server，用来把本地 SQLite 里的情绪记忆暴露给 agent 查询：

```bash
pnpm mcp
```

当前注册了四个只读 tools：

- `query_recent_sentiment`：返回最近的情绪分析批次，默认 5 条，最多 20 条；可选传入 `groupId` 过滤群组。
- `search_messages`：按关键词、群组或时间范围搜索历史消息。
- `query_batches`：按群组、时间范围和状态筛选分析批次。
- `explain_batch`：返回指定批次、关联来源消息、`sourceMessageIds` 和截断状态。

这个 MCP server 只读取本地数据库，不连接 Telegram，也不会调用大模型。

### 本地 MCP Agent Runner

本地 Agent runner 使用 OpenAI Responses API，把上述 MCP tools 提供给模型，并循环执行模型选择的工具：

```bash
pnpm agent "找最近已完成批次并解释依据，列出 batchId 和 sourceMessageIds"
```

一条典型的多步查询链路是：

```text
用户问题
→ LLM 选择 query_batches
→ Runner 执行 MCP tool 并回传结果
→ LLM 选择 explain_batch
→ Runner 回传来源消息
→ LLM 生成带 batchId 和 sourceMessageIds 的最终回答
```

Runner 当前具备以下边界和保护：

- 模型可以决定是否调用 tool、调用哪个 tool、传入什么参数、是否继续下一轮以及何时生成最终回答。
- 最多执行 5 个 LLM steps，超过限制后终止，避免无限 tool loop；重复的 tool 调用、最后一步仍要调用 tool、空回答也会停止。
- 每次 OpenAI 请求最多等待 30 秒；连接错误、超时、429 和 5xx 最多重试一次，不使用 SDK 自动重试。
- 每次 MCP tool 调用最多等待 15 秒。
- 每次模型请求前检查输入预算（96 KB）；单个 tool 结果超过 24 KB 时返回明确错误和缩小查询的提示，不提供截断后的部分来源。
- 取消会传播到模型请求和 MCP 调用：CLI 响应 `SIGINT` / `SIGTERM`，Dashboard 在浏览器取消或断开时中止。
- 未知 tool、请求超时和其他未处理错误会以非零退出码结束。
- MCP 的 `isError` 会随 tool result 回传给模型；成功但 `count: 0` 的空结果不会被误判为执行错误。
- 正常日志只记录 tool 名称、结果块数量和错误状态，不打印 Telegram 原始消息。
- MCP 连接始终在 `finally` 中关闭。

已手动验证：

- 无需工具的单轮回答。
- `search_messages` 返回 `count: 0` 时明确回答未找到，不编造内容。
- `query_batches` 收到非法时间范围时返回 `isError: true`，由模型解释错误。
- `query_batches → explain_batch → 最终回答` 的多步调用，最终回答包含真实来源 ID。
- 请求超时后输出明确错误并返回退出码 1。

当前 Runner 是本地 CLI，而不是 Telegram 对话 Bot。每次命令都会创建新会话；它尚未支持跨用户消息的持久化 history，也不会写入数据库或向 Telegram 发送消息。

### 运行记录与成本（trace）

每次 Agent 问答（CLI 和 Dashboard 共用）都会写入 `data/traces/<runId>.jsonl`，每行一个事件：

- `model_call`：模型、耗时、token 用量和估算费用（`estimatedCostUsd`，模型不在价格表中时缺省）。
- `tool_call`：tool 名称、耗时和状态。

失败事件记录 `errorType`、`errorCode`、`httpStatus`、`requestId`（可用于在 OpenAI 后台定位请求）和截断到 200 字的 `errorMessage`；不记录 token 或 API key。用户取消记为 `errorType: "Cancelled"`，服务端同时输出 `[agent] run <runId> cancelled by client`。

### 本地 Dashboard

```bash
pnpm dashboard
```

在浏览器打开 `http://127.0.0.1:3000`。命令会先构建 React 页面，再启动 Hono 服务。问答需要在 `.env` 中配置 `OPENAI_API_KEY`；其余页面只读取本地数据库，不调用模型。

页面功能：

- **统计与趋势**：消息和批次统计；最近 24 个批次的方向分数（左轴 −1 至 +1）与 Heat（右轴 0 至 1）折线图，点击数据点打开对应批次。
- **批次详情**：分析摘要、市场洞察、讨论主题和来源消息；打开的批次同步到 URL（`?batch=<id>`）。
- **Agent 问答**：回答旁显示本次估算费用、模型与工具调用次数，以及 Agent 实际查阅过的批次链接；进行中可取消；问题超过 2000 字时提示错误并禁止发送。
- **问答成本汇总**：最近 20 次问答的总费用与平均费用；价格未知的运行单独提示，不计入总额。

接口：

| 接口 | 作用 |
|---|---|
| `GET /api/stats` | 数据库统计 |
| `GET /api/batches?limit=` | 最近批次（1–100，默认 50） |
| `GET /api/batches/:id` | 批次详情与来源消息 |
| `POST /api/ask` | 运行 Agent 问答；客户端断开时取消 |
| `GET /api/runs/:runId` | 单次问答的 trace |
| `GET /api/costs?limit=` | 最近问答的成本汇总（1–100，默认 50） |

前端位于 `web/`（React + TanStack Query + ECharts），按 `api/`、`hooks/`、`lib/`、`components/` 组织。开发时分别运行 `pnpm dashboard:api` 与 `pnpm dashboard:dev`，通过 Vite 的 `http://127.0.0.1:5173` 预览；`pnpm --dir web format` 使用 Prettier 格式化前端代码。

服务只监听 `127.0.0.1`，页面和接口会展示原始消息，适合本机使用。可用 `DASHBOARD_PORT` 指定端口、`TG_DB_FILE` 指定 SQLite 文件。

### 资产俗称映射（可选但推荐）

把群里对资产的叫法映射到正式代码，能显著提升识别和行情命中率。复制 `assets.demo.json` 为 `assets.json` 并按需修改（存在 `assets.json` 时优先用它，否则回退到 demo）：

```json
[
  { "nickname": "苹果", "aliases": ["aapl", "apple"], "name": "Apple", "ticker": "AAPL", "exchange": "NASDAQ" },
  { "nickname": "纳指", "aliases": ["nq", "纳斯达克期货"], "name": "NASDAQ 100 Futures", "ticker": "NQ", "exchange": "CME" }
]
```

`exchange` 支持自动映射到 Yahoo 代码：东京/TSE → `.T`、韩国/KRX → `.KS`、CME 期货 `NQ`/`ES` → `=F`。

## 环境变量

| 变量 | 说明 |
|---|---|
| `TG_API_ID` / `TG_API_HASH` | Telegram API 凭证，从 https://my.telegram.org 获取 |
| `TG_TARGET_GROUPS` | 要监控的群组，逗号分隔。推荐用 username 或数字 chat id（invite link 会过期） |
| `TG_MY_USER_ID` | 你自己的 Telegram User ID（发消息给 @userinfobot 获取） |
| `ANTHROPIC_API_KEY` | Anthropic API Key（必填） |
| `OPENAI_API_KEY` | OpenAI API Key（运行本地 Agent runner 时必填） |
| `MODEL_LIGHT` / `MODEL_DEEP` / `MODEL_ALERT` | 模型分层（可选）：light 跑每批的初筛评分和提及识别（关闭思考，默认 `claude-sonnet-5`）；alert 跑达到阈值后的实时深度分析和单票分析（默认 `claude-opus-5-5`，开启服务端拒答 fallback）；deep 跑日报、鬼叫、发言追踪等定时分析（默认 `claude-sonnet-5`） |
| `SENTIMENT_BATCH_SIZE` | 每多少条消息分析一次（默认 20） |
| `SIMPLE_ANALYSIS_MIN_ABS_SCORE` | 简单分析档下限（默认 0.5）：`>=` 进入深度分析但不调行情 |
| `MONITOR_MIN_ABS_SCORE` | 监控档下限（默认 0.6）：`>=` 的深度分析会调取实时行情 |
| `ASSET_DETAIL_MIN_ABS_SCORE` | 单票分析下限（默认 0.65）：`>=` 才逐个跑 Top 资产单票分析 |
| `ASSET_DETAIL_COUNT` | 单票分析数量（默认 3） |
| `REPORT_BENCHMARKS` | `pnpm summary` 固定分析的大盘 Yahoo Finance symbol，逗号分隔（默认 `^N225`） |
| `DASHBOARD_PORT` | Dashboard 端口（默认 3000） |
| `TG_DB_FILE` | SQLite 文件路径（默认 `data/tg-sentiment.db`） |

完整示例见 [.env.example](.env.example)。

## 命令一览

| 命令 | 作用 |
|---|---|
| `pnpm auth` | 登录 Telegram，生成 `session.txt` |
| `pnpm list-groups` | 列出已加入的群组及其 id |
| `pnpm start` / `pnpm dev` | 启动实时情绪监控（`dev` 带热重载） |
| `pnpm init-db` | 初始化本地 SQLite 数据库 |
| `pnpm db:inspect` | 查看 SQLite 数据概览、最近消息和分析批次 |
| `pnpm replay:snapshot --batch <id>` | 只读提取历史 batch 的规则回放快照 |
| `pnpm replay --batch <id>` | 从快照生成独立的规则回放报告 |
| `pnpm mcp` | 启动只读 MCP 查询 server |
| `pnpm agent "问题"` | 运行本地 MCP Agent loop |
| `pnpm dashboard` | 构建前端并启动本地 Dashboard 和问答接口 |
| `pnpm dashboard:api` / `pnpm dashboard:dev` | 分别启动 Dashboard 接口和前端开发服务器 |
| `pnpm summary` | 生成今天 JST 09:00 至当前的群聊综合总结和大盘分析 |
| `pnpm panic` | 生成鬼叫指数日报 |
| `pnpm outcomes` | 回填告警事后验证并打印汇总 |
| `pnpm build` | TypeScript 编译到 `dist/` |
| `pnpm test` | 自动发现并运行 `src/*.test.ts` 全部测试 |

## 设计原则

- **只读、只发给自己**：发送出口只有 `sendToSavedMessages`（→ Telegram `"me"`）和 `sendAlert`（→ 自建 Bot 私聊 `TG_MY_USER_ID`，未配置时退回前者），是刻意设的安全边界，分析输出不会进任何群。
- **只描述情绪，不评判人**：prompt 明确禁止评价群成员的能力/智商/性格，只客观描述情绪状态、强度和变化。
- **不编造行情**：行情数据取不到时，强制模型降级为「数据不足/观望」，不许生成支撑位、压力位、目标价等具体价位。

> ⚠️ 仅供情绪研究参考，**不构成任何投资建议**。
