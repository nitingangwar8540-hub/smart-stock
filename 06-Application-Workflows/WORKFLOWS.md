# Smart Stock workflow map

## Open the dashboard and read state

```mermaid
flowchart LR
  Browser["app.js refresh()"] --> State["GET /api/state"]
  State --> Server["server.c request()"]
  Server --> Snapshot["app.c app_state()"]
  Snapshot --> Render["app.js render()"]
```

`run_app_server()` serves the page and script. `refresh()` asks for wallet state, and `request()` in the C server calls `app_state()` with the app mutex held. The JavaScript `render()` formats the resulting cash and updates the tables. A failed request sets a disconnected status.

## Buy, sell, and save

The form in `web/app.js` builds JSON and calls `send()`. The C server checks the local request headers and calls `app_command()`. This checks symbol, confirmation, session, and quote freshness and rejects trades if the confirmed price has changed. A buy calls `buy_stock()`; a sale calls `sell()` to sell the whole holding. The backend records the trade and calls `commit()`, which calls `app_save()` or restores the previous snapshot on failure. On success the browser renders updated state.

## Watchlist, risk settings, and automatic sales

The same form submits `/api/watch` and `/api/thresholds`. The former stores an entry cap and the latter updates stop-loss and target settings. `app_state()` can report BUY when the current eligible price is at or below an entry cap. The watch alert does not place a purchase. Separately, `/api/monitor` toggles automatic sales. `app_poll()` checks eligible newer quotes against thresholds and records qualifying sales. Monitor state starts paused on restart.

## View chart history

The stock and time-range controls call `loadHistory()` in `web/app.js`, which reads `GET /api/candles`. The handler in `src/server.c` returns cached data and selects a range to refresh. The server loop calls `fetch_candle_range()`, which gets the historical rows and, for minute and daily ranges, tries to add intraday rows. The next browser poll reads the cache. `historyCandles()` validates, sorts, and deduplicates rows before `drawCandles()` renders them. Candle selection calls `showReading()`.

## View news

`loadCompanyNews()` asks for `GET /api/news`. `company_news()` maps the instrument to a company and returns cached headlines or queues work. `news_worker()` calls `fetch_company_news()` using the server-side GNews key. Browser polling picks up the result and renders article links and publication times. A missing key or a provider failure displays an error. A prior successful response can remain available if a refresh fails.

## Review trades and export

`app_state()` includes the ledger. The history view in `render()` shows the newest 100 entries. The export button builds a CSV from the full history returned to the browser.

## Restart

`main()` calls `app_open()`. That function locks the active wallet, then reads the JSON snapshot if it exists. `restore()` validates and replays ledger entries before the server begins serving requests.
