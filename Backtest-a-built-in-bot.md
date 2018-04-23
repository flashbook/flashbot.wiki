

Let's start with the built-in GDAX market data for now. This connects to the GDAX REST and WebSocket APIs and saves order book data to disk in real time. Leave the following command running in a shell.
```bash
$ java -jar flashbot.jar ingest --exchanges=gdax --dataDir=/my/data/dir
```