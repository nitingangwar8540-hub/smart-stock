# Understand the data representations

`Stock` groups a position’s fields. `Portfolio` holds a fixed-size array. `CandleBuffer` overwrites old entries once it reaches capacity. Prices use integer paise and percentages use basis points in C.

## Read the source

Start at `include/portfolio.h`, `include/app.h`, `src/portfolio.c`, `src/app.c` (`candle_push`).

## Try it yourself

Implement a tiny three-slot circular buffer in a scratch C file. Then calculate a 2% stop in integer paise and test an amount that requires rounding.

## Check your understanding

What is one basis point? Why does the buffer wrap? What is the difference between a `Stock` and a `Stock *`?

Completion means you can explain how precision, array bounds and pointers affect the application.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
