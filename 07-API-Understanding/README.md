# Separate local routes from provider APIs

Upstox supplies quotes, status, and candles using a bearer token. GNews supplies headlines using `X-Api-Key`. Browser requests go to the local server and receive only the app response.

## Read the source

Start at `src/stock_api.c` (`fetch_market_quotes`, `fetch_normal_session`, `fetch_candle_range`, `fetch_company_news`), `src/server.c`, `web/app.js`.

## Try it yourself

Look at a local `GET /api/state` response. In a scratch file, parse a small synthetic response and handle a missing price field.

## Check your understanding

Which credential belongs to which provider? What conditions can make a chart available while trading is blocked?

Completion means you can describe both directions of HTTP traffic and why credentials stay with the backend.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
