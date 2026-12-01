# Connect tools to responsibilities

Make calls GCC. libmicrohttpd handles incoming HTTP, libcurl handles outgoing HTTP, and cJSON reads and writes JSON. The Windows launcher starts the Linux binary through WSL and Python.

## Read the source

Start at `Makefile`, `src/main.c`, `scripts/run_live.py`, `scripts/start_dashboard.ps1`.

## Try it yourself

Read the build command from the Makefile. List which dependencies compile the C program, which libraries it links, and which scripts merely start it.

## Check your understanding

Who compiles the binary? Which library serves browser requests? Which library makes requests to data providers?

Completion means you can describe how the source becomes a running Windows-accessible dashboard.

Return to the [roadmap](../LEARNING-ROADMAP.md) and record your evidence in the [learning log](../LEARNING-LOG.md).
