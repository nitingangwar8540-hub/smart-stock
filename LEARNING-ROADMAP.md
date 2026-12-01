# Learning roadmap

Work on one module at a time. Attempt the exercise before requesting a solution. Demonstrate the expected outcome before marking completion.

## 01 · Read the dashboard

[Open module](01-Project-Understanding/README.md)

- **Topic** — Read the dashboard.
- **Prerequisites** — None.
- **Files to inspect** — `web/index.html`, `web/app.js` (`refresh`, `request`, `render`), `src/server.c` (`request`), `src/app.c` (`app_state`).
- **Concepts** — Browser, local server, HTTP GET, JSON, paise.
- **Exercise** — Trace `GET /api/state` in browser developer tools. In a scratch file, write a JavaScript function that accepts integer paise and returns rupees. Try `0`, `105`, and `5000000`.
- **Questions** — Which layer owns the balance? Where do paise become rupees? What can the browser show if the server is down?
- **Outcome** — Explain the trip from opening the page to seeing the cash amount.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 02 · Connect tools to responsibilities

[Open module](02-Technology-Stack/README.md)

- **Topic** — Connect tools to responsibilities.
- **Prerequisites** — Module 01.
- **Files to inspect** — `Makefile`, `src/main.c`, `scripts/run_live.py`, `scripts/start_dashboard.ps1`.
- **Concepts** — C17, GCC, Make, pkg-config, libmicrohttpd, libcurl, cJSON, pthread, HTML/CSS/JS, Python, PowerShell, VBScript and WSL.
- **Exercise** — Read the build command from the Makefile. List which dependencies compile the C program, which libraries it links, and which scripts merely start it.
- **Questions** — Who compiles the binary? Which library serves browser requests? Which library makes requests to data providers?
- **Outcome** — Describe how the source becomes a running Windows-accessible dashboard.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 03 · Draw the system boundaries

[Open module](03-Software-Architecture/README.md)

- **Topic** — Draw the system boundaries.
- **Prerequisites** — Modules 01–02.
- **Files to inspect** — `src/main.c`, `src/server.c` (`run_app_server`, `news_worker`), `include/app.h`, `web/app.js`.
- **Concepts** — Browser/server boundary, process, worker thread, mutex, in-memory cache.
- **Exercise** — Draw the browser, server, providers, and wallet on paper. Label which arrows are HTTP and which touch disk.
- **Questions** — Which path can work if Upstox quotes fail? Why can the news worker make its request without holding the wallet mutex?
- **Outcome** — Draw the system and explain which layer owns each responsibility.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 04 · Find the right file fast

[Open module](04-Folder-Structure/README.md)

- **Topic** — Find the right file fast.
- **Prerequisites** — Modules 01–03.
- **Files to inspect** — `src/`, `include/`, `web/`, `scripts/`, `tests/`, `Makefile`, `.gitignore`.
- **Concepts** — Source and headers, generated binaries, runtime files, fixture data.
- **Exercise** — Find where to edit a chart label, change a purchase rule, and add a quote parser test. Record the paths before looking for a solution.
- **Questions** — Why is `include/portfolio.h` useful to files outside `src/portfolio.c`? Which folders are generated or private?
- **Outcome** — Locate a change and its most relevant test without guessing.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 05 · Walk through a virtual purchase

[Open module](05-Code-Walkthrough/README.md)

- **Topic** — Walk through a virtual purchase.
- **Prerequisites** — Modules 01, 03, 04.
- **Files to inspect** — `web/app.js` (form submission, `send`), `src/server.c` (`request`), `src/app.c` (`app_command`, `commit`), `src/portfolio.c` (`buy_stock`, `wallet_pay`).
- **Concepts** — Validation, integer arithmetic, mutation, error return, rollback.
- **Exercise** — Write a small scratch C function that rejects invalid quantity and insufficient cash before deducting a purchase. Test exact balance and one paise short.
- **Questions** — Why does the backend recheck the confirmed quote? What happens after a failed save?
- **Outcome** — Trace success and two different rejection paths from the form to the response.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 06 · Trace state, charts, news and trades

[Open module](06-Application-Workflows/README.md)

- **Topic** — Trace state, charts, news and trades.
- **Prerequisites** — Modules 01 and 03–05.
- **Files to inspect** — `web/app.js`, `src/server.c`, `src/app.c`, `src/stock_api.c`.
- **Concepts** — Request/response, polling, stale responses, worker queues, automatic stops.
- **Exercise** — Pick a route and draw a sequence diagram with both success and failure. Compare it with the workflow map after attempting your own version.
- **Questions** — How does a chart response differ from a trade response? Why can the watchlist display BUY without spending virtual cash?
- **Outcome** — Explain the full request and data path for each major feature.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 07 · Separate local routes from provider APIs

[Open module](07-API-Understanding/README.md)

- **Topic** — Separate local routes from provider APIs.
- **Prerequisites** — Modules 01 and 06.
- **Files to inspect** — `src/stock_api.c` (`fetch_market_quotes`, `fetch_normal_session`, `fetch_candle_range`, `fetch_company_news`), `src/server.c`, `web/app.js`.
- **Concepts** — HTTP GET/POST, status codes, JSON parsing, API credentials, timeouts and cache.
- **Exercise** — Look at a local `GET /api/state` response. In a scratch file, parse a small synthetic response and handle a missing price field.
- **Questions** — Which credential belongs to which provider? What conditions can make a chart available while trading is blocked?
- **Outcome** — Describe both directions of HTTP traffic and why credentials stay with the backend.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 08 · Understand the JSON wallet

[Open module](08-Database-Understanding/README.md)

- **Topic** — Understand the JSON wallet.
- **Prerequisites** — Modules 03 and 05.
- **Files to inspect** — `src/app.c` (`snapshot`, `app_save`, `restore`, `app_open`), `src/portfolio_json.c`.
- **Concepts** — Serialization, JSON snapshot, ledger, file locks, atomic replacement.
- **Exercise** — Create a synthetic wallet JSON in a scratch folder. Manually replay a purchase and a sale and compare the resulting cash with your saved total.
- **Questions** — Why flush and rename a temporary file? Why does restore replay the ledger? What can go wrong if two processes write one wallet?
- **Outcome** — Explain how a change survives restart and how a bad save is handled.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 09 · Understand the data representations

[Open module](09-Programming-Concepts/README.md)

- **Topic** — Understand the data representations.
- **Prerequisites** — Modules 02 and 05.
- **Files to inspect** — `include/portfolio.h`, `include/app.h`, `src/portfolio.c`, `src/app.c` (`candle_push`).
- **Concepts** — C structs, arrays, pointers, integer paise, basis points, circular buffer.
- **Exercise** — Implement a tiny three-slot circular buffer in a scratch C file. Then calculate a 2% stop in integer paise and test an amount that requires rounding.
- **Questions** — What is one basis point? Why does the buffer wrap? What is the difference between a `Stock` and a `Stock *`?
- **Outcome** — Explain how precision, array bounds and pointers affect the application.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 10 · Find the first failed boundary

[Open module](10-Debugging/README.md)

- **Topic** — Find the first failed boundary.
- **Prerequisites** — Modules 03, 06 and 07.
- **Files to inspect** — `web/app.js` (`request`, `loadHistory`), `src/server.c`, `src/app.c` (`eligible`, `app_poll`), `src/stock_api.c`.
- **Concepts** — Symptom, hypothesis, observation, cause, verification.
- **Exercise** — In a scratch mock process with a temporary wallet, compare a healthy API response with a request to the wrong port. Write down what changed and how you diagnosed it.
- **Questions** — How would you distinguish a stopped server, a rejected provider token, an old quote, and a closed market?
- **Outcome** — Diagnose a failure with evidence and reproduce the fix safely.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 11 · Test rules at the right layer

[Open module](11-Testing/README.md)

- **Topic** — Test rules at the right layer.
- **Prerequisites** — Modules 05 and 10.
- **Files to inspect** — `tests/test_portfolio.c`, `tests/test_stock_api.c`, `tests/test_app.c`, `tests/test_hybrid.py`, `Makefile`.
- **Concepts** — Unit tests, HTTP integration tests, deterministic mock data, fixtures.
- **Exercise** — Run existing tests only in a scratch copy. Add a case to your scratch implementation for a boundary condition, then make it fail deliberately and fix it.
- **Questions** — Which test proves that a failed save rolls back? Which uses HTTP? Which tests can run without provider credentials?
- **Outcome** — Select a test level and show a failing case followed by a passing one.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 12 · Build a small practice slice

[Open module](12-Independent-Implementation/README.md)

- **Topic** — Build a small practice slice.
- **Prerequisites** — Modules 05, 08, 09 and 11.
- **Files to inspect** — `src/portfolio.c`, `include/portfolio.h`, `tests/test_portfolio.c`, `src/app.c` (`eligible`).
- **Concepts** — Requirements, contracts, incremental design, input validation.
- **Exercise** — Build a separate command-line wallet with one operation. Write the input contract, implement a debit in integer paise, then add tests for zero shares, insufficient funds, and exact balance. Attempt each step before requesting review.
- **Questions** — What state changes on success? What stays unchanged on failure? Which invariants do your tests prove?
- **Outcome** — Implement and explain a small subsystem independently.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).

## 13 · Explain the system clearly

[Open module](13-Interview-Preparation/README.md)

- **Topic** — Explain the system clearly.
- **Prerequisites** — Modules 01–12.
- **Files to inspect** — `src/main.c`, `src/server.c`, `src/app.c`, `src/stock_api.c`, `web/app.js`, `tests/`.
- **Concepts** — Tradeoffs, evidence-based answers, limitations, concise explanation.
- **Exercise** — Record a 90-second explanation of the project. Answer the questions in order, then point to one function or test for each claim.
- **Questions** — Beginner: what happens at startup? Intermediate: why are paise integers and how does persistence work? Advanced: how would you test, debug, and improve quote errors or cache contention?
- **Outcome** — Describe architecture, stack, data, errors, credentials, tests, and one improvement with evidence.

- [ ] Explain this module in my own words.
- [ ] Complete the exercise and answer the questions.
- [ ] Record evidence in the [learning log](LEARNING-LOG.md).
