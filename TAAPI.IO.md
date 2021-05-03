# Overview
TAAPI.IO is a developer-friendly API that provides investors and traders easy and automated access to technical analysis data.  
At this moment, the nodeJS script it is used to connect to TAAPI.IO. A message can be sent requesting information about a certain currency, indicators, etc.
Taapi.io provides data from multiple cryptocurrency exchange sites, including Binance, BitMex, CoinEx, and many more.

The reason we have chosen Taapi is that it provides very useful information and indicators about a number of cryptocurrencies. It's quite easy to implement and use. It can be implemented in many programming languages, but we've chosen nodeJS because we found it to be the most simple way.

# Installation
1. Install [Node.JS](https://nodejs.org/en/)
2. Open Command Prompt or terminal and paste the following commands (in the directory where you wish to implement Taapi.io):
    * `npm init -f`
    * `npm install taapi --save`
3. Run the script!
    * `node index.js`

# Usage
First, the client must be set up with authentication. 
In nodeJS that will look like:

```
const client = taapi.client("YOUR_API_KEY");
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

## Solved problems


### TAAPI.IO API-key

Not always does problem have to be big and complex to cause time loss, and we can see that in solving [this](https://github.com/MSrica/sCrypto/commit/7b24fcaa1b520b3f97b51985ba164d931c958ca0) commit. It took us few hours to figure out why on one computer it works and on other two it does not. We weren't getting any specific errors or warnings, so we started debugging it. We realized that one of us is using Windows and other two Linux, so we went in that direction. Somehow we came to an idea to compare our API keys in "key.txt" file (after some thinking this doesn't make any sense..). Difference couldn't be seen with a naked eye, but we still somehow suspected that the only possible problem could be that API key was on Windows was different then on Linux. Test code was written to compare both keys, and it turned out they are not the same. 

Fix for that was implemented shortly after the discovery, but the thing is. While writing this part, I realized that that problem occurred only because "key.txt" was written on and uploaded from Windows to Github by mistake, meaning that if there are any Linux users of sCrypto after finishing it, and they copy the API key to "key.txt" then will never get the additional "\n", so 

```
if (process.platform === 'linux') {
    key = key.replace('\n', '');
}
```

never gets executed. Nice way to lose a few hours.
