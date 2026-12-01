# Trace state, charts, news and trades

Read [Workflow map](WORKFLOWS.md) after attempting a trace. Follow function names in the original checkout to verify the map.

## Read the source

Start at `web/app.js`, `src/server.c`, `src/app.c`, `src/stock_api.c`.

## Try it yourself

Pick a route and draw a sequence diagram with both success and failure. Compare it with the workflow map after attempting your own version.

## Check your understanding

How does a chart response differ from a trade response? Why can the watchlist display BUY without spending virtual cash?

Completion means you can explain the full request and data path for each major feature.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
