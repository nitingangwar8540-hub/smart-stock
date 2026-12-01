# Test rules at the right layer

`make test` runs the three C test binaries. The Python integration test starts a mock server on port 18081 with a temporary wallet and checks selection, candle data, trades, and persistence.

## Read the source

Start at `tests/test_portfolio.c`, `tests/test_stock_api.c`, `tests/test_app.c`, `tests/test_hybrid.py`, `Makefile`.

## Try it yourself

Run existing tests only in a scratch copy. Add a case to your scratch implementation for a boundary condition, then make it fail deliberately and fix it.

## Check your understanding

Which test proves that a failed save rolls back? Which uses HTTP? Which tests can run without provider credentials?

Completion means you can select a test level and show a failing case followed by a passing one.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
