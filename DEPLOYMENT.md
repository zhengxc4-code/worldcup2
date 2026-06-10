# 成品网站部署与自动更新

## 一句话结论

可以做到全自动更新，但前提是接入合法、稳定的数据源。比赛赛程、比分、排名、阵容、伤病、赔率、新闻都可以由 API/RSS 自动写入；内讧、伤病传闻、首发预测这类高风险信息建议保留来源和可信度，不建议无审核直接当事实展示。

## 免费优先：Vercel + GitHub Actions

如果目标是免费发布，推荐 Vercel。项目已经包含：

- `vercel.json`：静态发布配置，把 `/api/site-data` 映射到 `/data/site-data.json`。
- `.github/workflows/sync-site-data.yml`：GitHub Actions 每 30 分钟同步一次数据并提交。
- `scripts/sync-data.js`：同步数据，不启动常驻服务器。

这个方案不需要 persistent disk，也不需要数据库。同步流程是：

```text
GitHub Actions 定时抓取数据 -> 更新 data/site-data.json -> 提交到 main -> Vercel 自动重新部署
```

详细步骤见：[VERCEL_FREE_DEPLOY.md](/Users/chenzhengxiang/Documents/世界杯预测/VERCEL_FREE_DEPLOY.md)

## 推荐发布方式：Render

如果你愿意用付费 persistent disk，Render 更像传统服务器。项目已经包含 `render.yaml`，可以直接用 Render Blueprint 部署。这个配置会：

- 以 Node Web Service 运行网站。
- 绑定平台要求的 `0.0.0.0` 和 `PORT`。
- 添加 1GB persistent disk，保存自动同步后的 `site-data.json`。
- 自动生成 `ADMIN_TOKEN`，保护公网手动同步接口。
- 默认开启 BBC / Guardian / Sky Sports 足球新闻 RSS 和 Guardian 友谊赛结果同步。

操作：

1. 把整个项目上传到 GitHub 仓库。
2. 打开 Render，选择 `New` -> `Blueprint`。
3. 连接这个 GitHub 仓库，选择根目录里的 `render.yaml`。
4. 第一次部署完成后，Render 会给你一个 `https://xxx.onrender.com/` 网址。
5. 如果你有授权数据源，把 `SQUADS_SOURCE_URL`、`SITE_DATA_SOURCE_URL`、`API_FOOTBALL_*` 或 `SPORTMONKS_*` 填到 Render 的环境变量里。

注意：Render 的 persistent disk 是付费服务；没有持久磁盘时，自动同步的数据在重启或重新部署后会回到项目内置快照。

## 本地运行

```bash
npm start
```

默认地址：

```text
http://127.0.0.1:8765/
```

这个地址就是当前可使用的网站预览地址，只在你的电脑上可访问。自己使用不需要发布；如果要发给朋友、手机或公开访问，需要部署到公网服务器并配置域名 / HTTPS。

## 自动更新机制

网站启动后会：

- 托管前端页面。
- 提供 `GET /api/site-data` 给前端读取数据。
- 提供 `POST /api/sync` 手动触发同步。
- 每 `SYNC_INTERVAL_MINUTES` 分钟自动同步一次。
- 每天在 `DAILY_SYNC_HOUR` 指定小时执行一次完整情报同步。
- 同步结果写入 `data/site-data.json`。
- 如果设置 `DATA_FILE` 或 `DATA_DIR`，同步结果会写入指定的持久化路径，适合服务器和 Render/Railway Volume。
- 如果配置 `SQUADS_SOURCE_URL`，会同步最终大名单，并让前端自动过滤未入选球员。

## 配置数据源

复制 `.env.example` 为 `.env`：

```bash
cp .env.example .env
```

可配置：

- `HOST`：本地可以用 `127.0.0.1`，公网部署必须用 `0.0.0.0`。
- `PORT`：部署平台通常会自动注入，代码会优先读取平台值。
- `DATA_FILE` / `DATA_DIR`：同步数据保存位置。公网部署建议指向持久磁盘。
- `SITE_DATA_SOURCE_URL`：你自己的统一数据 API，返回和 `data/site-data.json` 一样的结构。
- `SQUADS_SOURCE_URL`：最终大名单 API，可返回 `{ "squads": { "英格兰": {...} } }` 或直接返回 `{ "英格兰": {...} }`。
- `NEWS_RSS_URLS`：新闻 RSS，多个用英文逗号分隔。
- `FRIENDLIES_RESULTS_URL`：赛前友谊赛结果页；本地默认用 Guardian 赛果页，生产建议换授权 API。
- `DAILY_SYNC_HOUR`：每日完整同步小时，默认 7。
- `API_FOOTBALL_KEY` + `API_FOOTBALL_FIXTURES_URL`：API-Football / API-Sports 数据。
- `SPORTMONKS_API_TOKEN` + `SPORTMONKS_FIXTURES_URL`：Sportmonks 数据。
- `ADMIN_TOKEN`：保护 `POST /api/sync`，正式部署建议开启。

## 推荐数据源组合

- 比赛、排名、阵容、伤病：Sportmonks 或 API-Football。
- 最终大名单：优先 FIFA / 各足协官方 / 授权 roster API；未接入完整名单的队伍不生成具体核心球员。
- 赔率：如果要显示中国体育彩票，应使用官方可授权数据或人工审核录入，不建议抓取官方动态页面。
- 新闻：官方球队新闻、赛事官方新闻、可信媒体 RSS。
- 近期友谊赛：Guardian 赛果页可做本地快照，正式产品建议使用授权赛果 API。
- 舆情/内讧风险：只做“风险监控”，展示来源、时间和可信度，不自动写成确定事实。
- 历史比赛：优先使用 FIFA、UEFA、各足协官方赛果；友谊赛权重低于世界杯、欧洲杯、美洲杯等国际大赛。
- 传闻：可以抓取和展示，但必须标明“待核实”和可信度，不能和确认伤病、确认内讧混写。

## 智能判断逻辑

- 先过最终大名单：未入选球员不会成为核心球员，也不会进入战术依赖。
- 再看主帅习惯：不同对手使用不同 tactical plan，例如英格兰对克罗地亚更重视中场保护，对加纳/巴拿马更主动拉宽边路。
- 再叠加新闻和伤停：热身赛表现、训练缺席、发布会和可信媒体会改变近期状态、可用性和风险评分。
- 传闻只影响风险提醒，不直接写成事实。

## 部署建议

如果不用 Render，也可以用 Docker / VPS：

1. 买一台轻量服务器。
2. 安装 Node.js 18+。
3. 上传整个项目。
4. 配置 `.env`。
5. 设置 `HOST=0.0.0.0`，并把 `DATA_FILE` 指向一个会长期保留的目录。
6. 用 `npm start` 跑起来。
7. 用 Nginx + HTTPS 反向代理到 `127.0.0.1:8765`。

Docker 方式：

```bash
docker build -t world-cup-forecast .
docker run -d \
  -p 8765:8765 \
  -v "$(pwd)/storage:/app/storage" \
  --env-file .env \
  world-cup-forecast
```

更稳：

- 用 PM2 守护进程。
- 每天备份 `data/site-data.json`。
- 给 `/api/sync` 加 `ADMIN_TOKEN`。
- 把同步失败日志接入告警。

## 生产注意

- 不要把 API key 写进前端。
- 不要绕过官方站点访问限制。
- 彩票赔率必须标注“仅作信息参考，不构成投注建议”。
- 自动新闻流要显示来源链接。
- 传闻和风险必须显示可信度。
