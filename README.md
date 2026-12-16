# 加密货币仪表盘（浏览器版）

单文件 `index.html`，无构建步骤，可直接用 GitHub Pages 发布（Settings → Pages → Deploy from a branch → `main` / root）。

## 功能

- 置顶北京时间 / 美东双时钟（每秒更新）
- 恐慌贪婪指数：今日 / 昨日 / 上周 + 五档刻度（Alternative.me）
- 市场总览：总市值、BTC/ETH 市占率、24h 成交额（CoinGecko global）
- 主流币：BTC、ETH、SOL、XRP、DOGE、ADA、LINK、AVAX
- 热门榜：CoinGecko trending 动态 8 只（标注非推荐）
- 每卡：现价 USD、24h/7d 涨跌、市值排名、近 60 日迷你日 K、自动支撑/阻力/失效位及距现价 %
- 点卡展开大图：日 K / 周 K 切换、成交量、MA20/50/200、关键位线、点按看单根 OHLC
- 红涨绿跌，手机优先

## 数据与口径

- 价格/市值/热门榜：CoinGecko 公开接口
- K 线：Binance 现货公开接口 `data-api.binance.vision`，失败时 OKX 现货接口兜底；无现货交易对或接口不可用时明示“暂取不到”，不显示示例假数据
- 关键位由日线前高前低（60/120/260 日）、MA20/50/200、斐波那契回撤自动计算，标注依据
- 公开接口数据可能延迟，非交易所实时行情
- 现货长期视角：无合约/杠杆指标，无买卖指令，非投资建议

只含公开行情，不含持仓与个人信息。
