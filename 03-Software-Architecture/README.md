# Draw the system boundaries

The browser speaks HTTP to a loopback-only C server. The server owns wallet state. Chart data and news use provider responses held in memory, and the news worker has its own lock.

## Read the source

Start at `src/main.c`, `src/server.c` (`run_app_server`, `news_worker`), `include/app.h`, `web/app.js`.

## Try it yourself

Draw the browser, server, providers, and wallet on paper. Label which arrows are HTTP and which touch disk.

## Check your understanding

Which path can work if Upstox quotes fail? Why can the news worker make its request without holding the wallet mutex?

Completion means you can draw the system and explain which layer owns each responsibility.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
