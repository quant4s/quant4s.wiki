# CS API
## 订阅数据
* 订阅Bar数据
* 订阅Tick数据
* 订阅技术指标数据

支持的技术指标有DEMA、EMA、LWMA、SMA、T3MA、TMA、TEMA、AROON震荡指标、ADI、ADMIR、ATR、Bolling、Kaufman自适应、MACD、SAR、RSI、SD、随机指标（更多的等待）。

## 股票交易
* 买入股票
交易指定数量的股票
```
Buy("000001.XSHE", 100, 10); // 默认使用编号为1的交易接口 
Sell("000001.XSHE", 100, 10, 2); // 使用编号为2的交易接口 
```
交易指定仓位百分比的股票
```
Order("000001.XSHE", 0.5, 10); // 默认使用编号为1的交易接口,保持仓位在50%
```



* 卖出股票

## 选股