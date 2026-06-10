# 微信小程序迁移操作说明

建议路线：先做“小程序原生 + 云开发”，不要直接用 web-view 套这个网页。原因是小程序审核、域名、性能、分享和数据更新都会更稳。

## 1. 准备账号和工具

1. 注册微信小程序账号，拿到 AppID。
2. 下载微信开发者工具。
3. 开通云开发环境，建议用 CloudBase / 微信云开发。
4. 如果不用云开发而用自己的服务器，需要准备 HTTPS 域名、SSL 证书，并在小程序后台配置 request 合法域名。

## 2. 页面拆分

把当前网页拆成 4 个小程序页面：

- `pages/index`：比赛预测首页，显示比赛列表、概率、赔率、核心理由。
- `pages/match`：单场详情，显示球员级分析、战术依赖、伤病和风险。
- `pages/bracket`：小组排名榜 + 32 强晋级图。
- `pages/settings`：数据源状态、刷新时间、人工录入入口。

## 3. 数据结构

当前网页已经统一到 `data/site-data.json`。小程序建议建这些集合：

- `matches`：单场比赛、赔率、预测因子、球员和风险。
- `groupStandings`：A-L 小组排名。
- `knockoutSlots`：32 强 bracket 固定槽位。
- `syncLogs`：每次自动更新的时间、来源、成功/失败状态。
- `reviewQueue`：伤病、内讧、首发预测等需要人工确认的高风险情报。

## 4. 自动更新

推荐流程：

```text
数据源 / 人工录入
  -> 云函数定时任务 syncWorldCupData
  -> 写入 matches、groupStandings、syncLogs
  -> 小程序 wx.request 或云数据库读取
  -> 页面 onShow / 定时器刷新
```

注意：

- 体彩赔率如果没有明确开放 API，不建议前端直接抓页面。
- 赔率、伤病、首发、舆情信息要标注来源和更新时间。
- 高风险情报先进入 `reviewQueue`，人工确认后再发布。

## 5. 前端转换要点

HTML / CSS / JS 对应关系：

- `index.html` -> `.wxml`
- `styles.css` -> `.wxss`
- `app.js` 的纯计算函数可以搬到 `utils/predict.js`
- DOM 操作改为 `setData`
- `fetch` 改为 `wx.request` 或云数据库 `db.collection().get()`

示例：

```js
Page({
  data: {
    matches: [],
    groupStandings: [],
    updatedAt: ""
  },

  onShow() {
    this.refreshData()
  },

  refreshData() {
    wx.request({
      url: "https://你的域名/api/site-data",
      success: (res) => {
        this.setData({
          matches: res.data.matches || [],
          groupStandings: res.data.groupStandings || [],
          updatedAt: res.data.updatedAt || ""
        })
      }
    })
  }
})
```

## 6. 上线检查

- 所有接口必须走 HTTPS。
- 域名要配置到小程序后台的 request 合法域名。
- 不要在小程序前端保存 AppSecret、爬虫 token、后台密钥。
- 如果涉及彩票赔率展示，页面文案要强调“信息参考，不构成投注建议”。
- 伤病和舆情类内容要显示来源和更新时间，避免把传闻当事实。
