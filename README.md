# 世界杯预测工作台

这是一个可运行的世界杯预测网站。当前版本采用黑白极简视觉，不包含任何品牌 logo。

## 运行

```bash
npm start
```

打开：

```text
http://127.0.0.1:8765/
```

## 已包含

- 72 场 2026 世界杯小组赛赛程快照与综合预测建议
- `2026-06-08` 赛前情报日显示，所有小组赛按赛前预测处理
- 比赛选择器：可搜索球队 / 比赛，并按“赛前比赛 / 历史交锋 / 全部”、小组和日期筛选
- 默认选中美国 vs 巴拉圭，可输入“美国 / USA / Paraguay / 巴拉圭”等快速定位
- 比赛场地、城市、草皮、场馆形态和环境影响
- 最终大名单校验：只有已接入 26 人名单的球员才会进入核心球员判断
- 核心球员、战术仰仗球员、主帅用人习惯、赛季表现和风险说明
- 对手差异化战术：例如英格兰面对克罗地亚、加纳、巴拿马会生成不同 tactical plan
- 伤病/出场状态、更衣室/舆情、战术断层等潜在风险分析
- 历史交锋面板：区分友谊赛、世界杯、欧洲杯 / Nations League 等国际大赛样本
- 信息来源与传闻监控：官方来源、赔率来源、媒体/新闻源、传闻风险分层展示
- 整体实力、球员影响、伤停可用性、战术对位、近期状态、磨合、体能、场地和稳定性评分
- 中国体育彩票胜平负奖金板块
- 根据奖金计算隐含概率，并作为市场先验校准模型概率
- 可手动调整评分和体彩数据
- 可导出单场 Markdown 预测报告
- 12 个小组排名榜单
- 自动尝试读取 `data/site-data.json`，并每 60 秒刷新一次
- 后端 API：`GET /api/site-data`
- 自动同步任务：启动后定时刷新数据源，并每天在 `DAILY_SYNC_HOUR` 指定小时跑一次完整情报同步
- 生产持久化：可用 `DATA_FILE` / `DATA_DIR` 把同步结果写入服务器磁盘或 Render/Railway Volume
- 自动情报流：显示新闻、伤病、首发、主帅和球队动态
- 法国相关比赛已纳入 2026-06-08 奥利塞对北爱尔兰帽子戏法的赛前媒体情报
- 近期友谊赛结果会自动进入相关比赛页面，例如美国 vs 巴拉圭会显示美国 1-2 德国、美国 3-2 塞内加尔等赛前样本

## 体彩数据说明

当前页面使用示例数据。正式使用时，请以中国体育彩票官方页面为准：

- 竞彩足球胜平负奖金页：https://www.sporttery.cn/jc/jsq/zqspf/
- 竞彩足球玩法说明：https://www.sporttery.cn/help/2968.html?gid=9

如果要自动同步官方奖金，建议增加一个后端定时任务或人工审核录入流程。静态网页不适合直接抓取官方动态页面，也不应绕过官方访问限制。

## 自动更新说明

当前页面会优先读取后端：

```text
/api/site-data
```

如果没有启动后端，会回退到：

```text
data/site-data.json
```

如果这个 JSON 被服务器、同步任务或人工后台更新，页面会每 60 秒自动刷新一次。正式上线时建议：

- 前端读取：`https://你的域名/api/site-data`
- 后端更新：`server.js` 定时拉取比赛、赔率、伤病、排名、新闻 RSS 和友谊赛结果
- 人工审核：伤病、内讧、首发预测等高风险信息先进入审核表，再发布到前端
- 默认新闻源：BBC Football RSS、Guardian Football RSS、Sky Sports Football RSS
- 默认友谊赛源：Guardian International friendlies results；生产环境建议替换为 Sportmonks/API-Football 等授权数据 API
- 最终大名单源：可通过 `SQUADS_SOURCE_URL` 接入 FIFA/授权 API/人工审核 JSON；页面会自动过滤未入选球员

本地预览地址 `http://127.0.0.1:8765/` 只在你的电脑可访问；自己看不需要发布。要给别人打开，就需要部署到服务器、域名和 HTTPS。

当前项目已包含：

- `render.yaml`：Render Blueprint，一键部署并挂载 persistent disk。
- `Dockerfile`：用于 VPS、Railway、Fly.io 等容器部署。
- `vercel.json` + GitHub Actions：Vercel 免费静态发布，GitHub 定时同步数据。

详细配置见：[DEPLOYMENT.md](/Users/chenzhengxiang/Documents/世界杯预测/DEPLOYMENT.md)
Vercel 免费方案见：[VERCEL_FREE_DEPLOY.md](/Users/chenzhengxiang/Documents/世界杯预测/VERCEL_FREE_DEPLOY.md)

## 预测逻辑说明

当前模型不是“必中”模型，而是一个可解释的人工情报工作台：

- 内部概率：由球队 rating、球员 rating、伤停可用性、战术对位、近期状态、磨合、体能、场地适配和更衣室稳定性生成。
- 市场校准：把中国体育彩票胜平负奖金换算为隐含概率，并以 18% 权重作为 market prior。
- 风险降信心：伤病、临场首发不确定、更衣室/舆情、战术断层会提高 volatility，从而降低信心分。
- 人工核实：伤病和内讧类信息不应自动认定为事实，建议只在可靠来源确认后更新评分和文字。
- 传闻处理：低可信度传闻只进入“传闻监控”，用于提醒复核，不直接改变确定性描述。

## 小组积分说明

页面只保留 12 个小组积分榜。积分榜用于观察出线形势，不再显示 32 强路径图或手动晋级路径调试。

## 参考来源

- FIFA 2026 赛制说明：https://gpcustomersupportfwc2026.tickets.fifa.com/hc/en-gb/articles/28784798873117-10-What-is-the-format-for-the-FIFA-World-Cup-2026-tournament
- FIFA 2026 官方赛程与场地：https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/match-schedule-fixtures-results-teams-stadiums
- FIFA 2026 最终大名单：https://www.fifa.com/en/articles/fifa-world-cup-2026-squads-confirmed
- NBC Sports 2026 全 48 队 confirmed squads：https://www.nbcsports.com/soccer/news/2026-world-cup-squads-confirmed-rosters-for-all-48-teams
- HNS 克罗地亚最终大名单：https://hns.team/en/news/31252/head-coach-dalic-confirms-croatias-final-world-cup-squad/
- FourFourTwo 英格兰 2026 大名单跟踪：https://www.fourfourtwo.com/features/england-world-cup-2026-squad-thomas-tuchel-roster-line-up-xi-final-uk
- FIFA 美国赛程页：https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/usa-world-cup-2026-fixtures-stadiums-matches
- FIFA 美国 vs 巴拉圭赛前页：https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/usa-paraguay-preview-live-stream-team-news-tickets
- Cadena SER 奥利塞帽子戏法报道：https://cadenaser.com/nacional/2026/06/08/olise-avisa-antes-del-mundial-hat-trick-en-el-ultimo-partido-de-preparacion-de-la-seleccion-francesa-cadena-ser/
- UEFA EURO 2024 西班牙 2-1 德国：https://www.uefa.com/uefaeuro/history/news/028f-1b4c0eace715-d70920033715-1000--spain-2-1-germany-after-extra-time-late-merino-header-sends-/
- FIFA 法国 4-3 阿根廷 2018：https://www.fifa.com/en/tournaments/mens/worldcup/articles/france-argentina-fifa-world-cup-2018
- England Football 英格兰 vs 巴西赛果页：https://www.englandfootball.com/england/mens-senior-team/fixtures-results/2023-24/england-v-brazil-international-match-saturday-23-march-2024-match-centre
- Arntzen & Hvattum, 2021，team ratings + player ratings 预测比赛结果：https://doi.org/10.1177/1471082X20929881
- Constantinou, 2019，Dolores 跨联赛足球预测模型：https://link.springer.com/article/10.1007/s10994-018-5703-7
- Mills et al., 2024，机器学习足球结果预测与特征工程：https://link.springer.com/article/10.1186/s40537-024-01008-2
- Rossi et al., 2023，足球训练负荷与伤病风险建模：https://pmc.ncbi.nlm.nih.gov/articles/PMC9919698/

## 文件结构

- `index.html`：页面结构
- `styles.css`：视觉样式
- `app.js`：预测模型、交互和导出逻辑
- `server.js`：网站服务、API 和自动同步任务
- `package.json`：运行脚本
- `.env.example`：数据源配置示例
- `data/site-data.json`：自动更新数据入口示例
- `DEPLOYMENT.md`：部署和自动更新说明
