# Schematica review demo

A small hardware repository that shows what the
[Schematica](https://github.com/HenryCooper86/Schematica) board review does on a pull
request. Open the pull requests of this repository to see its comment: the problems a
change brings, the ones it settles, and the board before and after.

- `hardware/field-logger.net` is a netlist exported from KiCad.
- `hardware/serial-chain.schematica.json` is a board drawn in Schematica.
- `.github/workflows/board-review.yml` is the whole setup.

The designs are examples and were not built. The
[guide](https://github.com/HenryCooper86/Schematica/blob/main/docs/pull-request-review.md)
explains the options.
