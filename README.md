# A股行情中转 (astock-quotes)

把 GitHub 仓库当"数据中转站":GitHub Actions 云端定时取 A 股行情 → 写入 `data/quotes.json` → Claude 通过 raw 链接读取,写进研报。**你不用本地开机。**

## 一次性部署(5 步)

1. **建仓库**:在 GitHub 新建一个仓库(名字随意,如 `astock-quotes`),Public 即可(Private 也行,但 raw 链接需带 token,建议 Public)。

2. **传文件**:把本文件夹所有内容传上去(保持目录结构):
   ```
   ├── .github/workflows/update.yml
   ├── scripts/update_quotes.py
   ├── config.json
   ├── data/quotes.json
   └── README.md
   ```

3. **开权限**:仓库 → Settings → Actions → General → 底部 "Workflow permissions" → 选 **Read and write permissions** → Save。(否则 bot 推不了)

4. **首次手动跑**:仓库 → Actions 页 → 左侧 "更新A股行情" → 右侧 "Run workflow" → 绿色按钮。等 1~2 分钟,`data/quotes.json` 会被真实行情覆盖。

5. **给 Claude 链接**:
   ```
   https://raw.githubusercontent.com/<你的用户名>/astock-quotes/main/data/quotes.json
   ```
   以后对 Claude 说"用这个链接的最新行情更新报告"即可。

## 日常使用

- **改自选股**:直接编辑 `config.json` 的 `watchlist`(6 位代码,不用带交易所后缀),提交即可,下次自动生效。
- **定时频率**:默认工作日北京时间 15:05(收盘后)跑一次。想加盘中,编辑 `update.yml` 取消午盘那行注释。
- **手动刷新**:Actions 页随时 "Run workflow" 立即取一次。

## 数据源说明

- 主源 **AkShare**(免 token,爬东财快照)。GitHub Actions 的服务器在境外,能正常访问东财接口(和 Claude 容器不同,Action 环境不受白名单限制)。
- 备源 **Tushare**(可选):在 `config.json` 设 `use_tushare: true`,并在仓库 Settings → Secrets → Actions 加一个 `TUSHARE_TOKEN`。主源失败时自动切备源。

## 字段(quotes.json)

| 字段 | 含义 |
|---|---|
| 最新价 | 元 |
| 涨跌幅 | % |
| 市盈率-动态 | 动态PE |
| 市净率 | PB |
| 总市值 / 流通市值 | **亿元** |

> 数据来自公开行情快照,可能有分钟级延迟,交易前请以券商终端为准。

---

## 美股(us_quotes.json)

- 源 **yfinance**(雅虎财经,免 token)。Action 境外服务器访问无碍。
- 自选在 `config.json` 的 `us_watchlist` 维护(美股 ticker,如 NVDA、WOLF)。
- raw 链接:
  ```
  https://raw.githubusercontent.com/<用户名>/astock-quotes/main/data/us_quotes.json
  ```
- 字段:最新价(美元)、涨跌幅(%)、市盈率-TTM、总市值(**亿美元**)。

## 定时频率(已配)

| 市场 | 北京时间触发点 |
|---|---|
| A股 | 09:30 / 11:00 / 11:35 / 13:00 / 14:00 / 15:05(工作日,约每小时) |
| 美股 | 夜间 3 个采样点(美东盘中,覆盖开盘后/午盘/收盘前) |

> ⚠ GitHub Actions 的 cron **不保证准点**,高峰期常延迟 5–15 分钟、偶尔跳过。用于研报够用,勿当准点 tick。想加密到 15 分钟也行,但延迟更明显、免费额度消耗更快(公有仓库免费;私有仓库每月 2000 分钟)。
