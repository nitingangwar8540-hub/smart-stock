# Read the dashboard

`refresh()` requests `/api/state`. The server calls `app_state()` and sends back JSON. `render()` reads `cash_paise` and formats it for display.

## Read the source

Start at `web/index.html`, `web/app.js` (`refresh`, `request`, `render`), `src/server.c` (`request`), `src/app.c` (`app_state`).

## Try it yourself

Trace `GET /api/state` in browser developer tools. In a scratch file, write a JavaScript function that accepts integer paise and returns rupees. Try `0`, `105`, and `5000000`.

## Check your understanding

Which layer owns the balance? Where do paise become rupees? What can the browser show if the server is down?

Completion means you can explain the trip from opening the page to seeing the cash amount.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
