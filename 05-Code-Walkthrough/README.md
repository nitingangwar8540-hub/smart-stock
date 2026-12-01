# Walk through a virtual purchase

`app_command()` checks the symbol, confirmation and quote. `buy_stock()` applies portfolio rules. `commit()` uses the earlier snapshot to restore the wallet when a mutation or save fails.

## Read the source

Start at `web/app.js` (form submission, `send`), `src/server.c` (`request`), `src/app.c` (`app_command`, `commit`), `src/portfolio.c` (`buy_stock`, `wallet_pay`).

## Try it yourself

Write a small scratch C function that rejects invalid quantity and insufficient cash before deducting a purchase. Test exact balance and one paise short.

## Check your understanding

Why does the backend recheck the confirmed quote? What happens after a failed save?

Completion means you can trace success and two different rejection paths from the form to the response.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
