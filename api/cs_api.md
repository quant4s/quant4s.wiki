# CS API
## 订阅数据
* 订阅Bar数据

    `Subscribe("601000.XSHG", TimeSpan.FromMinutes(5), OnData_000001); // 订阅5分Bar`

* 订阅Tick数据

    `Subscribe("000002.XSHE", OnData_000002_TICK); // 订阅Tick`

* 订阅技术指标数据

    `MACD("000001.XSHE",9,9,21, TimeSpan.FromMinutes(5), this.onMacd); //订阅MACD 5分的指标`

支持的技术指标有DEMA、EMA、LWMA、SMA、T3MA、TMA、TEMA、AROON震荡指标、ADI、ADMIR、ATR、Bolling、Kaufman自适应、MACD、SAR、RSI、SD、随机指标（更多的等待）。

## 股票交易
* 买入股票

```
Buy("000001.XSHE", 100, 10); // 默认使用编号为1的交易接口 
Buy("000001.XSHE", 100, 10, 2); // 使用编号为2的交易接口 
```
* 卖出股票

```
Sell("000001.XSHE", 100, 10, 2); // 使用编号为2的交易接口 
```
* 保持仓位

```
Order("000001.XSHE", 0.5, 10); // 默认使用编号为1的交易接口,保持仓位在50%
```


## 选股