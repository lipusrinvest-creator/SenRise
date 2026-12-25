# SenRise 策略候选库

[打开 Invest Buddy 策略中心](https://invest-buddy-2.lipuifa.chatgpt.site/#strategies)

2026-12-25 · 20 项研究候选。点击上方入口即可筛选和收藏，GitHub 仅供查阅。市场标签代表研究方向。未回测、未启用，不自动下单。参考思路经改写，未复制第三方代码。

|编号|策略|品种|市场|风格|周期|来源|
|---|---|---|---|---|---|---|
|S6|涨停后次日承接|个股|A股|事件|日内|Invest Buddy|
|S7|美股财报跳空|个股|美股|事件|日内|Invest Buddy|
|E1|ETF 相对强弱轮动|ETF|A股、美股、港股|轮动|月度|Invest Buddy|
|S1|开盘区间突破|个股|A股、美股、港股|突破|日内|[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading/blob/master/Dual%20Thrust%20backtest.py)|
|O1|保护性看跌|期权|美股|对冲|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C1|EMA 交叉与平均K线|加密|现货|趋势|5分钟|[freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies/blob/main/user_data/strategies/Strategy001.py)|
|S2|双均线交叉|个股|A股、美股、港股|趋势|日线|[kernc/backtesting.py](https://github.com/kernc/backtesting.py)|
|O2|备兑看涨|期权|美股|权利金|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C2|强趋势回调观察|加密|现货|反转|5分钟|[freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies/blob/main/user_data/strategies/Strategy004.py)|
|S3|股票配对偏离|个股|A股、美股、港股|相对价值|日线|[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading/blob/master/Pair%20trading%20backtest.py)|
|O3|牛市看涨价差|期权|美股|趋势|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C3|跨交易所价差|加密|现货|相对价值|盘口|[hummingbot/hummingbot](https://github.com/hummingbot/hummingbot)|
|S4|布林带收窄突破|个股|A股、美股、港股|突破|日线|[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading/blob/master/Bollinger%20Bands%20Pattern%20Recognition%20backtest.py)|
|O4|领口保护|期权|美股|对冲|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C4|超卖锤头反转|加密|现货|反转|5分钟|[freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies/blob/main/user_data/strategies/Strategy002.py)|
|S5|MACD 动量转向|个股|A股、美股、港股|趋势|日线|[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading/blob/master/MACD%20Oscillator%20backtest.py)|
|O5|买入跨式|期权|美股|波动率|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C5|盘口做市价差|加密|现货|做市|盘口|[hummingbot/hummingbot](https://github.com/hummingbot/hummingbot)|
|O6|铁鹰区间|期权|美股|波动率|到期|[goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy)|
|C6|永续合约资金费率|加密|永续合约|持仓成本|结算周期|Invest Buddy|

## S6 涨停后次日承接

前一日收盘封住涨停后，对比次日开盘价、前半小时成交量和分时均价，观察强势能否延续。

需要对应板块及当日有效涨停价、交易日历、分时量价、同期成交量。一字板不代表可成交。停牌、无涨跌幅限制或无法核实涨停价时跳过。

涨停观察 

## S7 美股财报跳空

按财报公布时间定位首个常规交易时段，对照前收盘价看跳空幅度和首小时缺口回补情况。

需要实际披露时刻、纽约交易日历、除权调整、常规时段开盘和首小时价格。盘后报价和次日开盘可能相差很大。披露时间不明、拆股未校正时暂停。

财报事件 

## E1 ETF 相对强弱轮动

每月末对比同市场 ETF 近20期和60期的表现，列出两个周期排名都靠前的品种。

需要同币种、同市场 ETF 池，完整61个交易日的分红调整收盘价和成交额。排名靠前也可能亏损。剔除历史不足或流动性不达标标的，池内不足两只即暂停。

同市场比较 

## S1 开盘区间突破

用前几日的波幅给今天开盘价画出上下界，越界时提醒。

需要前期日线高低收、今日开盘及盘中价。震荡时容易反复穿线。除权日若价格口径不一致就暂停。

Dual Thrust Apache-2.0

## O1 保护性看跌

持股同时买入看跌期权，比较不同保护底价要花多少钱。

需要持股数量与成本、看跌期权卖价、行权价、到期日、合约乘数。保护有期限，权利金会降低收益。持仓与合约不匹配时不能显示全额保护。

protective_put AGPL-3.0

## C1 EMA 交叉与平均K线

20期指数均线上穿50期线，同时平均K线收阳且收在20期线上方，提示趋势转强。

需要5分钟开高低收，预热20、50、100期指数均线。平均K线并非成交价。震荡时会滞后，未收盘不触发。

Strategy001 GPL-3.0

## S2 双均线交叉

10日均线上穿或下穿20日均线时记录交叉，区别于持续走强。

需要至少21期同口径日收盘价。横盘期误报多。与已有方向判断重叠，建议作为可选提醒。

SmaCross AGPL-3.0

## O2 备兑看涨

持有足量股票并卖出对应看涨期权，测算权利金和上涨收益上限。

需要持股数量、看涨期权买价、行权价、到期日、乘数、分红。下跌仍会亏损，美式期权还可能提前被指派。持股不足时暂停。

covered_call AGPL-3.0

## C2 强趋势回调观察

先检查趋势强度，再观察超卖后的随机指标交叉和成交量，筛选反弹候选。

需要5分钟开高低收与成交量、ADX、CCI、随机指标。单边下跌可能持续超卖。原成交量门槛依赖交易对单位，需重新校准。

Strategy004 GPL-3.0

## S3 股票配对偏离

先检验两只股票的长期关系，再观察价差残差偏离均值的程度。

需要两股对齐的复权收盘价、协整检验。关系破裂时停用。仅在可配对标的间比较，不假设可以卖空。

Pair trading Apache-2.0

## O3 牛市看涨价差

同时买低行权价、卖高行权价的同到期看涨期权，比较净支出与到期收益上限。

需要同标的两档同步买卖报价、到期日、乘数、费用。上涨收益有限。缺一腿报价就停止测算，实际成交可能有滑点。

long_call_spread AGPL-3.0

## C3 跨交易所价差

原策略在一处挂单、另一处对冲。候选卡只提示扣费后仍存在的价差。

需要两家交易所同步盘口深度、可成交数量、手续费与延迟。盘口可能瞬间消失，两边未必同时成交。仅有单所行情时暂停。

cross_exchange_market_making Apache-2.0

## S4 布林带收窄突破

先找价格波动逐渐变小的股票，再观察收盘价是否突破区间。

需要连续日收盘价、20日均线、标准差与历史带宽。突然放量后可能很快回到区间。复权口径变化或窗口不足时暂停。

Bollinger Bands Pattern Recognition Apache-2.0

## O4 领口保护

持股同时买低行权价看跌、卖高行权价看涨，比较保护成本和放弃的上涨空间。

需要足额持股、同到期双腿报价、行权价、乘数、费用和分红。收益有上限，美式合约可能提前被指派。持股不匹配或缺报价时暂停。

collar AGPL-3.0

## C4 超卖锤头反转

当 RSI 低于30、慢速随机指标 K 低于20、收盘跌破布林下轨且出现锤头线时，记录反弹候选。

需要5分钟开高低收、RSI、随机指标、布林带及锤头形态。急跌中形态可能失效。数据断档或K线尚未收盘时不判断。

Strategy002 GPL-3.0

## S5 MACD 动量转向

比较快慢均线的差值和信号线，观察动量由弱转强或由强转弱。

需要复权日线、快慢指数均线、信号线和上一期数值。窄幅震荡容易连续反转。均线预热不足或缺少前值时暂停。

MACD Oscillator Apache-2.0

## O5 买入跨式

同时买入同一行权价、同一到期日的看涨和看跌，估算到期时要涨跌多少才能覆盖总权利金。

需要同标的两腿卖价、行权价、到期日、乘数和费用。波动不足可能损失全部权利金。两腿报价不同步时暂停。

long_straddles AGPL-3.0

## C5 盘口做市价差

观察买一卖一价差与挂单深度，估算扣除双边手续费后还有多少空间。

需要同一交易所现货盘口、最小报价单位、挂单费率、订单量。单侧成交后可能积累库存。盘口过期或费率不明时暂停，仅做观察。

Pure Market Making Apache-2.0

## O6 铁鹰区间

卖出中间两档看跌和看涨，在更外侧各买一份保护，观察到期盈亏区间。

需要同到期四档行权价、各腿买卖报价、合约乘数和费用。突破区间会产生损失。缺腿或提前指派会改变风险，停止按完整组合估算。

iron_condor AGPL-3.0

## C6 永续合约资金费率

对照下一期预估资金费率与过去30天同结算周期的分布，提示多空持仓成本异常。

需要同一平台、同一合约、结算间隔、历史已结算费率和最新预估值。预估值可变，极端费率不代表价格即将反转。结算规则变动或历史不足时暂停。

资金费率观察 
