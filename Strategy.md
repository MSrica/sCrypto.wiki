# API-implementation

First implementations of APIs occurred when developing the trading strategy. We needed to connect to two APIs; [binance-java-api](https://github.com/binance-exchange/binance-java-api) and [TAAPI.IO](https://taapi.io/). Both of those APIs use 2 parameters which denotes the same thing in both of them: interval and currency. In order to use them from the same java class, [BinanceTaapiDataConverter.java](https://github.com/MSrica/sCrypto/blob/strategy/src/test/java/strategy/BinanceTaapiDataConverter.java) was coded. 

BinanceTaapiDataConverter is java class that has the purpose of converting interval and currency to fit both APIs (e.g. "1m" to "ONE_MINUTE" and "BTC/USDT" to "BTCUSDT")

After getting converted parameters, it is time to make API request.

## TAAPI.IO

In order to run TAIndicatorRequest (TaapiAPI..) (which uses NodeJS to run), we must use process builder, set its parameters to run "node" command and then run [index.js](https://github.com/MSrica/sCrypto/blob/strategy/src/test/resources/taapi_api/index.js) which then starts the process that executes the request.

```
ProcessBuilder pb = new ProcessBuilder();
pb.command("node", "./src/test/resources/taapi_api/index.js",endpoint,currency,interval);
Process proces = pb.inheritIO().start();
```

For now, the data is logged to "/results.txt".

## binance-java-api

Executing binance-java-api request is far more easier:

```
CandlesticksCache candlestickRaw = new CandlesticksCache(convertedData.tradingPairB, intervalB);
```

