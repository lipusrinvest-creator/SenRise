# SenRise 策略候选库

2026-12-25 · 研究版 0.1 · 未接入、未回测、不下单。星数为 GitHub 仓库页面近似快照，不能证明收益。仅收录原创摘要与上游链接，未复制第三方代码。

## S1 开盘区间突破 · 股票 · 优先

用前几日的波幅给今天开盘价画出上下界，越界时提醒。

所需数据为前期日线高低收、今日开盘及盘中价。震荡时容易反复穿线。除权日若价格口径不一致就暂停。

[je-suis-tm/quant-trading / Dual Thrust](https://github.com/je-suis-tm/quant-trading/blob/master/Dual%20Thrust%20backtest.py) · ★ 11.5k · Apache-2.0

## S2 双均线交叉 · 股票 · 备选

10期均线上穿或下穿20期均线时提醒，区分刚交叉与持续走强。

所需数据为至少21期同口径收盘价。横盘期误报多。与已有方向判断重叠，建议作为可选提醒。

[kernc/backtesting.py / SmaCross](https://github.com/kernc/backtesting.py) · ★ 9.5k · AGPL-3.0

## S3 股票配对偏离 · 股票 · 研究

先检验两只股票的长期关系，再观察价差残差偏离均值的程度。

所需数据为两股对齐的复权收盘价、协整检验。关系破裂时停用。仅在可配对标的间比较，不假设可以卖空。

[je-suis-tm/quant-trading / Pair trading](https://github.com/je-suis-tm/quant-trading/blob/master/Pair%20trading%20backtest.py) · ★ 11.5k · Apache-2.0

## O1 保护性看跌 · 期权 · 优先

持股同时买入看跌期权，比较不同保护底价要花多少钱。

所需数据为持股数量与成本、看跌期权卖价、行权价、到期日、合约乘数。保护有期限，权利金会降低收益。持仓与合约不匹配时不能显示全额保护。

[goldspanlabs/optopsy / protective_put](https://github.com/goldspanlabs/optopsy) · ★ 1.6k · AGPL-3.0

## O2 备兑看涨 · 期权 · 备选

持有足量股票并卖出对应看涨期权，测算权利金和上涨收益上限。

所需数据为持股数量、看涨期权买价、行权价、到期日、乘数、分红。下跌仍会亏损，美式期权还可能提前被指派。持股不足时暂停。

[goldspanlabs/optopsy / covered_call](https://github.com/goldspanlabs/optopsy) · ★ 1.6k · AGPL-3.0

## O3 牛市看涨价差 · 期权 · 研究

同时买低行权价、卖高行权价的同到期看涨期权，比较净支出与到期收益上限。

所需数据为同标的两档同步买卖报价、到期日、乘数、费用。上涨收益有限。缺一腿报价就停止测算，实际成交可能有滑点。

[goldspanlabs/optopsy / long_call_spread](https://github.com/goldspanlabs/optopsy) · ★ 1.6k · AGPL-3.0

## C1 均线交叉与蜡烛确认 · 加密 · 优先

20期指数均线上穿50期线，同时平均K线收阳且收在20期线上方，提示趋势转强。

所需数据为5分钟开高低收，预热20、50、100期指数均线。平均K线并非成交价。震荡时会滞后，未收盘不触发。

[freqtrade/freqtrade-strategies / Strategy001](https://github.com/freqtrade/freqtrade-strategies/blob/main/user_data/strategies/Strategy001.py) · ★ 5.7k · GPL-3.0

## C2 强趋势回调观察 · 加密 · 备选

先检查趋势强度，再观察超卖后的随机指标交叉和成交量，筛选反弹候选。

所需数据为5分钟开高低收与成交量、ADX、CCI、随机指标。单边下跌可能持续超卖。原成交量门槛依赖交易对单位，需重新校准。

[freqtrade/freqtrade-strategies / Strategy004](https://github.com/freqtrade/freqtrade-strategies/blob/main/user_data/strategies/Strategy004.py) · ★ 5.7k · GPL-3.0

## C3 跨交易所价差 · 加密 · 研究

原策略在一处挂单、另一处对冲。候选卡只提示扣费后仍存在的价差。

所需数据为两家交易所同步盘口深度、可成交数量、手续费与延迟。盘口可能瞬间消失，两边未必同时成交。仅有单所行情时暂停。

[hummingbot/hummingbot / cross_exchange_market_making](https://github.com/hummingbot/hummingbot) · ★ 21.9k · Apache-2.0

选择仅保留在本页，刷新后清空。数据缺失、过期或时间不一致时暂停判断。期权需另核行情权限。接入前须固定源码版本、核查许可、做样本外回测并计入费用与滑点。

上游链接跟随默认分支，入口名称可在仓库中搜索。此目录不能直接导入生产系统。

下载本目录并用浏览器打开 index.html 即可筛选，candidates.json 保存结构化索引。
