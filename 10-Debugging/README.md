# Find the first failed boundary

Start at the browser Network tab. A successful local response can still report a provider error. Follow evidence through the server, quote/session checks, data provider, and wallet as appropriate.

## Read the source

Start at `web/app.js` (`request`, `loadHistory`), `src/server.c`, `src/app.c` (`eligible`, `app_poll`), `src/stock_api.c`.

## Try it yourself

In a scratch mock process with a temporary wallet, compare a healthy API response with a request to the wrong port. Write down what changed and how you diagnosed it.

## Check your understanding

How would you distinguish a stopped server, a rejected provider token, an old quote, and a closed market?

Completion means you can diagnose a failure with evidence and reproduce the fix safely.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
