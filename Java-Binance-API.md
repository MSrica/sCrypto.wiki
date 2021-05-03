# Overview
binance-java-api is a lightweight Java library for interacting with the Binance API, providing complete API coverage, and supporting synchronous and asynchronous requests, as well as event streaming using WebSockets.
It has support for synchronous and asynchronous REST requests to all General, Market Data, Account endpoints, and User stream endpoints, and also support for User Data, Trade, Kline, and Depth event streaming using Binance WebSocket API.

The reason we have chosen [binance-java-api](https://github.com/binance-exchange/binance-java-api) is that it is official Binance exchange java API.
# Installation

1. Install library into your Maven's local repository by running mvn install.
2. Add the following Maven dependency to your project's pom.xml:

```
<dependency>
  <groupId>com.binance.api</groupId>
  <artifactId>binance-api-client</artifactId>
  <version>1.0.0</version>
</dependency>
```

# Usage

If the selected action requires account access, security parameters as API key and API secret must be defined:

```
BinanceApiClientFactory factory = BinanceApiClientFactory.newInstance("API-KEY", "SECRET");
BinanceApiRestClient client = factory.newRestClient(); 
```

**Keep a local cache of bids/asks for a symbol:**

``` 
new CandlesticksCache("ETHBTC", CandlestickInterval.ONE_MINUTE); 
```