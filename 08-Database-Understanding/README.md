# Understand the JSON wallet

The app persists separate `live.json` and `mock.json` files. It writes and flushes a temporary file, then renames it into place. A lock guards the wallet and restore validates it. Storage uses files rather than a database engine.

## Read the source

Start at `src/app.c` (`snapshot`, `app_save`, `restore`, `app_open`), `src/portfolio_json.c`.

## Try it yourself

Create a synthetic wallet JSON in a scratch folder. Manually replay a purchase and a sale and compare the resulting cash with your saved total.

## Check your understanding

Why flush and rename a temporary file? Why does restore replay the ledger? What can go wrong if two processes write one wallet?

Completion means you can explain how a change survives restart and how a bad save is handled.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
