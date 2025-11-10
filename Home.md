nofx待完善功能
# 1.待完善功能
## 1.1追踪止损止盈（完成✅）
> > 下单条件变更时及时修改止损和止盈单，随价格的的变化提高或降低止损或止盈单。
> > > ### 1. Added new interface methods (trader/interface.go)
> > > ```go
> > > CancelStopLossOrders(symbol string) error      // Only cancel stop-loss orders
> > > CancelTakeProfitOrders(symbol string) error    // Only cancel take-profit orders
> > > CancelStopOrders(symbol string) error          // Deprecated (cancels both)
> > > ```

> > > ### 2. Implemented for all 3 exchanges

> > > **Binance (trader/binance_futures.go)**:
> > > - `CancelStopLossOrders`: Filters `OrderTypeStopMarket | OrderTypeStop`
> > > - `CancelTakeProfitOrders`: Filters `OrderTypeTakeProfitMarket | OrderTypeTakeProfit`
> > > - Full order type differentiation 

> > > **Hyperliquid (trader/hyperliquid_trader.go)**:
> > > - ⚠️ Limitation: SDK's OpenOrder struct doesn't expose trigger field
> > > - Both methods call `CancelStopOrders` (cancels all pending orders)
> > > - Trade-off: Safe but less precise

> > > **Aster (trader/aster_trader.go)**:
> > > - `CancelStopLossOrders`: Filters `STOP_MARKET | STOP`
> > > - `CancelTakeProfitOrders`: Filters `TAKE_PROFIT_MARKET | TAKE_PROFIT`
> > > - Full order type differentiation 

> > > ### 3. Usage in auto_trader.go
> > > When `update_stop_loss` or `update_take_profit` actions are implemented, they will use:
> > > ```go
> > > // update_stop_loss:
> > > > at.trader.CancelStopLossOrders(symbol)  // Only cancel SL, keep TP
> > > > at.trader.SetStopLoss(...)

> > > // update_take_profit:
> > > > at.trader.CancelTakeProfitOrders(symbol)  // Only cancel TP, keep SL
> > > > at.trader.SetTakeProfit(...)

## 1.2被动止损或止盈后剩余止盈或止损单需要及时撤掉(完成✅)
   持仓单被动止盈或止损后剩下的另一个止盈或止损单不会主动撤掉。
## 1.3提示词条中山寨币开仓仓位与思维链中的审核有冲突，具体参考deepseek中的解答（完成✅）

## 1.4长期趋势改为2小时k线，由于持仓时间短目前的4小时k线不适合

## BUGS
> (1)追踪止损，导致损失扩大
>（2）追踪止损，无法撤销旧的止损单。


功能完善参考 https://github.com/zhouyongyou/nofx