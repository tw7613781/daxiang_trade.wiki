The dependency of class is demonstrate as below

![system modularity](https://github.com/tw7613781/daxiang_trade/blob/master/resource/system%20modularity.png)

1. how to add a new strategy
```python
# in Strategy class, add a new strategy method.
# interface: input->panda dateframe with ohlvc data, output->signal, 'Buy', or 'Sell', or 'Nothing'
class Strategy:
    def NEW_STRATEGY(self, df):
        pass

# in Portfolio class, edit run method
class Portfolio:
# Control your amount or control the order based on your current position and the signal from strategy
    def portfolio_new_strategy(self):
        ohlcv = self.data.get_latest_ohlcv(self.bin, 50)
        signal = self.strategy.NEW_STRATEGY(ohlcv)
        current_position = self.data.get_current_position()[0]
        if signal == 'Buy':
            if current_position != 0:
                self.data.order(-current_position)
            qty = self.get_qty()
            self.data.buy(qty)
        elif signal == 'Sell':
            if current_position != 0:
                self.data.order(-current_position)
            qty = self.get_qty()
            self.data.sell(qty)
        else: pass
# important: this is for web dashboard
        self.update_balance()

#main.py
#Finally using the portfolio at main loop
   while True:
        if round(time()) % s.INTERVAL[s.BIN_SIZE] == 1:
            portfolio.portfolio_new_strategy()
        sleep(0.5)
```

2. how to customize the system  
By changing the follow params, your can customize the system
```python
# Instrument.
SYMBOL = "XBTUSD"
# Candle interval for ohlcv data
# Available size:'1m','5m','1h','1d'
BIN_SIZE = "1m"
# Interval
INTERVAL = {
    '1m': 1 * 60,
    '5m': 5 * 60,
    '1h': 60 * 60,
    '1d': 24 * 60 * 60
    }
# Leverage x
LEVERAGE= 5
# rate = order amount / total balance
RATE = 0.5
```
