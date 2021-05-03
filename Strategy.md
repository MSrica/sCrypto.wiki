# API-implementation

First implementations of APIs occurred when developing the trading strategy. We needed to connect to two APIs; [binance-java-api](https://github.com/binance-exchange/binance-java-api) and [TAAPI.IO](https://taapi.io/). Both of those APIs use 2 parameters which denotes the same thing in both of them: interval and currency. In order to use them from the same java class, [BinanceTaapiDataConverter.java](https://github.com/MSrica/sCrypto/blob/strategy/src/test/java/strategy/BinanceTaapiDataConverter.java) was coded. 

BinanceTaapiDataConverter is java class that has the purpose of converting interval and currency to fit both APIs (e.g. "1m" to "ONE_MINUTE" and "BTC/USDT" to "BTCUSDT")

After getting converted parameters, it is time to make API request.

## TAAPI.IO

In order to run TAIndicatorRequest (TaapiAPI..) (which uses NodeJS to run ), we must use process builder