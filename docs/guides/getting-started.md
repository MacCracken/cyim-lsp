# Getting started with cyim-lsp

## Build

```sh
cyrius deps                              # resolve dependencies
cyrius build src/main.cyr build/cyim-lsp    # compile
cyrius test                              # run [build].test + tests/*.tcyr
```

## Layout

- `src/*.cyr` in `[lib].modules` of `cyrius.cyml` — the bundle that consumers include.
- `src/main.cyr` — the standalone driver, not part of the bundle.
- `src/test.cyr` — top-level test entry referenced by `cyrius.cyml [build].test`. Smoke only.
- `tests/*.tcyr` — one suite per module (`cyrius test` finds them), and two for the client: `lsp_client.tcyr` against scripted servers, `real_server.tcyr` against the `cyrius-lsp` of the toolchain. The second needs `~/.cyrius/bin` on `PATH`.
- `tests/cyim-lsp.bcyr` — benchmarks (`cyrius bench`).
- `fuzz/jsonrpc.fcyr`, `tests/cyim-lsp.fcyr` — fuzz harnesses (`cyrius fuzz`).

## Adding a feature

1. Edit the module in `src/`; a new module goes into `[lib].modules` in dependency order.
2. Add a test case to that module's suite in `tests/`.
3. Run `cyrius test`, and `cyrius distlib` to regenerate the bundle.
4. Bump `VERSION` and add a CHANGELOG entry before tagging.

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
