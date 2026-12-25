# cyim-lsp

LSP client plugin for [cyim](https://github.com/MacCracken/cyim).
Spawns [`cyrius-lsp`](https://github.com/MacCracken/cyrius/blob/main/programs/cyrius-lsp.cyr)
as a subprocess, frames JSON-RPC over pipes, and routes diagnostics
/ didSave / didChange / definition / references through cyim's
plugin ABI.

Written in [Cyrius](https://github.com/MacCracken/cyrius).

## Status

The public API has been frozen since 1.0.0
([ADR 0001](docs/adr/0001-api-freeze.md)). The current version is in
[`VERSION`](VERSION); what each release changed is in
[`CHANGELOG.md`](CHANGELOG.md), and the state of tests, sizes and
consumers is in [`docs/development/state.md`](docs/development/state.md).

The client starts a language server on Linux. Built for agnos it
compiles and answers that no server could be started: that target has
no language server yet.

## How cyim consumes this plugin

cyim's `cyrius.cyml` has:

```toml
[deps.cyim-lsp]
git = "https://github.com/MacCracken/cyim-lsp.git"
tag = "<version>"
modules = ["dist/cyim-lsp.cyr"]
```

(the bundle needs cyrius 6.7.22 or later) and its `src/main.cyr`:

```cyrius
include "lib/cyim-lsp.cyr"
# ... cyim's plugin ABI ...
include "src/plugins/lsp_glue.cyr"
```

The bundle `dist/cyim-lsp.cyr` holds the protocol client only. It is
concatenated by `cyrius distlib` from the `[lib].modules` listed in
`cyrius.cyml` and names no editor symbol. The code that registers the
hooks, `cyim_lsp_init()`, belongs to the consumer; the reference for
cyim is [`docs/examples/cyim_glue.cyr`](docs/examples/cyim_glue.cyr).

## Build / test (standalone)

```sh
cyrius deps                                  # resolve stdlib deps
cyrius build src/main.cyr build/cyim-lsp     # compile standalone driver
build/cyim-lsp                               # smoke output
cyrius test                                  # run [build].test + tests/*.tcyr
cyrius fuzz                                  # run the fuzz harnesses
cyrius bench                                 # run the benchmarks
cyrius distlib                               # produce dist/cyim-lsp.cyr
```

`tests/real_server.tcyr` talks to the `cyrius-lsp` of the toolchain, so
`~/.cyrius/bin` has to be on `PATH`.

The standalone driver exists for ad-hoc smoke + JSON-RPC framing
tests without needing cyim. The actual plugin shipping happens
via the distlib bundle.

## Hooks the reference glue registers

| LSP feature | cyim registration | Callback |
|---|---|---|
| `textDocument/didSave` | `post_save_hook` | `_cyim_lsp_post_save` |
| `textDocument/didChange` | `post_change_hook` | `_cyim_lsp_post_change` |
| diagnostic counts | `status_segment` | `_cyim_lsp_status_segment` |
| `publishDiagnostics` | `diagnostic_provider` | `_cyim_lsp_diagnostic_provider` |
| `gd` (definition) / `gr` (references) | `normal_prefix_key` | `_cyim_lsp_gd` / `_cyim_lsp_gr` |
| `:lsp-goto-def` / `:lsp-find-refs` | `ex_command` | `_cyim_lsp_ex_goto_def` / `_cyim_lsp_ex_find_refs` |
| `:lsp-find-refs-split` / `:lsp-find-refs-vsplit` | `ex_command` | `_cyim_lsp_ex_find_refs_split` / `_cyim_lsp_ex_find_refs_vsplit` |
| `:lsp-restart` / `:lsp-status` | `ex_command` | `_cyim_lsp_ex_restart` / `_cyim_lsp_ex_status` |

## License

GPL-3.0-only
