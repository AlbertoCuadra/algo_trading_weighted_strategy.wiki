### Settings BTC/USDT 4H Binance

<p align="left">
    <img src="https://github.com/AlbertoCuadra/algo_trading/blob/main/Examples/example_BTC_USDT_Binance_4H.svg" width="1400">
</p>
<p align="left">
    <img src="https://github.com/AlbertoCuadra/algo_trading/blob/main/Examples/example_BTC_USDT_Binance_4H_results.svg" width="1400">
</p>

Trading type
* Longs: true
* Shorts: true

Datastamp
* Since 01/01/2021

Stop loss
* StopLoss: true
* Movestoploss: TP-2 
* Movestoplosstoentry: false
* Stop loss %: 6
* Move stop loss factor: -
* Stop source: hl2

Take profit
* Take profits: true
* Long - take profit each x (%): 6.8
* Long- take from open position: 15
* Short - take profit each x (%): 13
* Short - take from open position: 15

Delays
* Candle delay: 1
* Candle delay Stoch RSI: 2
* Candle delay RSI: 2
* Candle delay exit: 7

Weights
* Default (same weights and at least 2 strategies must be satisfied)

Strategy 1: MACD
* MA1: 16
* MA1 type: EMA
* MA1 source: hl2
* MA2: 36
* MA2 type: EMA
* MA source: high

Strategy 2: Stoch RSI
* Exit SRSI long: 70
* Exit SRSI short: 27
* default...

Strategy 3: RSI
* Exit RSI long: 77
* Exit RSI short: 30

Strategy 4: Supertrend
* ATR period: 2
* Source: hl2
* ATR multiplier: 2.4
* change ATR calculation method: true

Strategy 5: MA CROSS
* MA1: 50
* MA1 type: EMA
* MA1 source: close
* MA2: 88
* MA2 type: EMA
* MA source: close