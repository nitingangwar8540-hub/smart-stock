# Project overview

Smart Stock serves a local web dashboard for Indian equities. It uses C17 for its backend, HTML/CSS/JavaScript in the browser, GCC and Make for the build, and Python, PowerShell and VBScript for startup. libmicrohttpd serves HTTP, libcurl calls external providers, cJSON converts JSON, and pthread protects shared state.

`main()` in `src/main.c` opens the wallet and starts `run_app_server()` in `src/server.c`. The default port is 8080. The Windows launcher starts WSL and invokes `scripts/run_live.py`. The Makefile defaults to live mode. The binary accepts `--mock` for offline quote and trade practice.

| Area | Where to read |
|---|---|
| Frontend | `web/index.html`, `web/style.css`, `web/app.js` |
| Backend and HTTP | `src/main.c`, `src/server.c`, `src/app.c` |
| Portfolio and JSON | `src/portfolio.c`, `src/portfolio_json.c`, `include/` |
| Market data and news | `src/stock_api.c` |
| Startup | `Makefile`, `Start Smart Stock.vbs`, `scripts/` |
| Tests | `tests/` |

Wallet state persists in local JSON snapshots. Upstox quote, session, and candle requests use an environment-provided bearer token. GNews uses an environment-provided API key in a request header. No learner login is part of the local application. `SMART_STOCK_PORT` and `SMART_STOCK_DATA_DIR` configure isolated instances.

A previous runtime check returned candles and news while Upstox rejected live quotes. Treat that as an observation, since provider access may change. Use the source and Makefile when the original README describes an older flow.

[Trace a workflow](06-Application-Workflows/WORKFLOWS.md)
