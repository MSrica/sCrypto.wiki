# Overview
TAAPI.IO is a developer-friendly API that provides investors and traders easy and automated access to technical analysis data.  
At this moment, the nodeJS script it is used to connect to TAAPI.IO. A message can be sent requesting information about a certain currency, indicators, etc.
Taapi.io provides data from multiple cryptocurrency exchange sites, including Binance, BitMex, CoinEx, and many more.

The reason we have chosen Taapi is that it provides very useful information and indicators about a number of cryptocurrencies. It's quite easy to implement and use. It can be implemented in many programming languages, but we've chosen nodeJS because we found it to be the most simple way.

# Installation
1. Install NodeJS - [Node.JS](https://nodejs.org/en/)
2. Open Command Prompt (CMD) and paste the following commands (in the directory where you wish to implement Taapi.io):
    * `npm init -f`
    * `npm install taapi --save`
3. Run the script!
    * `node taapiConnector.js`

# Usage
First, the client must be set up with authentication. 
In nodeJS that will look like:

```
const client = taapi.client(//here place oyour taapi.io key);
```
Then you need to provide the information of the desired technical indicator in the following format:
```
client.getIndicator(endpoint,website,currency,interval)
```

For example:

```
client.getIndicator("rsi","binance","BTC/USDT", "1m")
```


Result from Taapi will look like this:
` { value: 57.5775447985456789 } ` .


