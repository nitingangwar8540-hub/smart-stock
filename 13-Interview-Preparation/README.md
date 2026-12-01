# Explain the system clearly

Use a concrete workflow rather than a list of tools. Explain the browser request, who owns the state, how it changes, and what happens when a dependency fails.

## Read the source

Start at `src/main.c`, `src/server.c`, `src/app.c`, `src/stock_api.c`, `web/app.js`, `tests/`.

## Try it yourself

Record a 90-second explanation of the project. Answer the questions in order, then point to one function or test for each claim.

## Check your understanding

Beginner: what happens at startup? Intermediate: why are paise integers and how does persistence work? Advanced: how would you test, debug, and improve quote errors or cache contention?

Completion means you can describe architecture, stack, data, errors, credentials, tests, and one improvement with evidence.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
