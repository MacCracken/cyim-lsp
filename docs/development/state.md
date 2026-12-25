# cyim-lsp — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**1.5.6** — Toolchain `6.7.18` → `6.7.24`, and the client against a real
server. 2026-12-24. The receive path keeps what it has read between two calls:
until now a frame that arrived in two pieces was lost, and an answer of more
than 16 KB never came through at all, which is what `:lsp-find-refs` got for a
common function. A request waits up to 5 seconds for its answer, not for 5000
looks at an empty pipe, which were over in a few milliseconds. Starting and
stopping a server have limits too. One that does not exit is ended, and so is
`cyrius-lsp` in the middle of a compile that takes longer than a second. The
start takes only the answer that carries the id of its request. A write to a
server that is gone raises no SIGPIPE, which matters to a consumer without a
guard of its own; cyim has had one since 1.11.0. The server starts with an empty
signal mask, and an edit does not start it again after a failed start; cyim had
asked for both. Details and measurements in [`CHANGELOG.md`](../../CHANGELOG.md).

**1.5.5** — Toolchain `6.6.2` → `6.7.18`, no source change. 2026-12-10.

**1.5.4** — Toolchain `6.5.18` → `6.6.2`, no source change. 2026-09-11.

**1.5.3** — **LSP starts.** Shipped 2026-08-23. `_lsp_proc_exec` declared
`var argv[4]` — **four bytes** for four 64-bit pointers, so every spawn
overran it and `lsp_client_start_default()` has answered -1 for every
consumer since v0.2.0. `var fallback[1]` was the same mistake. Sized to
`argv[32]` / `fallback[8]`.

The symptom was silence: `execve` got a clobbered vector, failed, and the
child fell through to `sys_exit(127)` — so nothing reached stderr, because
`env` was never there to complain it couldn't find `cyrius-lsp`. Every
plausible cause pointed elsewhere (the server answers a hand-fed `initialize`
fine; its banner goes to stderr, not the protocol stream).

**cyim's `tests/smcyr/lsp_fold.smcyr`: 4 passed / 9 failed → 13 passed / 0
failed** against a real `cyrius-lsp` — cyim's BUG-002, closed. cyim picks this
up with a `[deps.cyim-lsp].tag` bump and **no source change of its own**.

Why eight releases of CI missed it: `tests/subprocess.tcyr` only ever spawned
`/bin/cat` with `arg1 = arg2 = 0`, which writes 16 bytes rather than 32 — a
smaller overrun that happened not to break that exec. **The bug needs a real
argument to bite.** The suite now spawns `/usr/bin/env cat` with one and two
arguments (24 assertions, was 16); restoring `argv[4]` fails 4 of them.

Third slot-vs-byte bug in this ecosystem and the **second in this file** —
`lsp_proc_close`'s `var status_buf[1]` was fixed at 1.5.2, and that sweep
missed the exec buffer 150 lines above it.

**1.5.2** — Toolchain pin bump cyrius `6.2.11` → `6.5.18` + the agnos
capability gate it exposed. Shipped 2026-08-11. The spawn half is compiled out
of the agnos build behind matched `#ifdef`/`#ifndef` arms rather than left
unreachable; three functions that reached the kernel by raw Linux syscall
number are branched per target (agnos assigns 0/2/3/72 to different calls);
`json` dropped from stdlib leaves, `args` added. Fixed `lsp_proc_close`'s
`var status_buf[1]` — a 4-byte kernel status word in a 1-byte slot.

**1.5.1** — Toolchain pin bump cyrius `5.10.20` → `6.2.11` shipped 2026-06-15. Pure pin change mirroring cyim's 6.2.11 move — no `[lib]` source, glue, or protocol delta. First cut across the 5.x → 6.x boundary; `lib/` re-synced via `cyrius lib sync` (97 modules). Cut as a patch (no public surface change). Distfile regenerated under 6.2.11 (2425 lines, banner-only delta). Gates green: 48 + 6 assertions pass, 7 src files lint/fmt-clean.

**1.5.0** — Open-in-split for `:lsp-find-refs` shipped 2026-05-09. Consumer-side activation against cyim 1.6.6's `plugin_buf_load_file_split` ABI. Two new ex-commands: `:lsp-find-refs-split` (horizontal) and `:lsp-find-refs-vsplit` (vertical) — both share the existing find/parse/display flow via a new `_cyim_lsp_ex_find_refs_with_mode(s, mode)` helper that sets a module-level `_cyim_lsp_ref_split_mode` global. The single `_cyim_lsp_on_ref_select` callback branches on the mode at jump time, routing to `plugin_buf_load_file` (mode 0; existing behaviour preserved byte-for-byte) or `plugin_buf_load_file_split(..., SPLIT_HORIZONTAL/SPLIT_VERTICAL)` (modes 1/2). `[lib]` bundle source **unchanged from 1.4.0** — banner-only distfile delta (2425 lines, byte-identical otherwise). Same convention as 1.1.0/1.2.0 example-glue activations. Cut as a minor so consumers can track the new ex-command surface via the version delta. Minimum cyim version for the new glue: 1.6.6. Public API freeze (ADR 0001) holds — no [lib] symbol changed shape. Closes the long-deferred "open-in-split" carry-over from cyim's 1.5.x polish list — cyim 1.6.7 picks up.

**1.4.0** — `lsp_ref_preview(uri, line, max_chars)` shipped 2026-05-09. Source-line previews in the `:lsp-find-refs` quickfix picker. Second real `[lib]` bundle source change in the 1.x line (after 1.2.1's `lsp_uri_decode`). Public helper in `src/lsp_position.cyr` reads the file via `file_read_all` (the first 1 MiB of it; a line behind that has no preview), walks to line N (0-indexed, LSP wire convention), strips leading whitespace and trailing CR, caps at caller-controlled `max_chars`. Reference glue's `_cyim_lsp_label_for_ref` formatter appends the snippet after `filename:line:col` separated by two spaces. Cut as a minor per ADR 0001's freeze envelope (additive symbol). 14 new test assertions; 210 total. Distfile 2305 → 2425 lines (+120 = `lsp_ref_preview` body + header). Closes the "reference previews" carry-over from cyim's 1.5.x deferred polish list — cyim 1.6.5 picks up.

**1.3.0** — Toolchain pin bump cyrius `5.9.16` → `5.10.10` shipped 2026-05-09. Catch-up cut mirroring cyim's 1.6.1 toolchain move. Pure pin change — no `[lib]` source modifications, no example-glue changes, no protocol or behaviour delta. Cut as a minor (1.2.x → 1.3.0) because consumers pinning cyim-lsp need to know the toolchain expectation moved (same convention vyakarana followed at its 2.2.0 cut). cyim's 1.6.1 already moved cyim-lsp's `[package].cyrius` value in-tree; 1.3.0 publishes that as a tag so cyim 1.6.3 can consume via `[deps.cyim-lsp].tag = "1.3.0"`. Distfile regenerated under 5.10.10 — 2305 lines (banner-only delta vs 1.2.1; no symbol changes). All gates green: 7 test suites / 196 assertions / 1 fuzz / 10 src files lint-clean (per-file iteration, fix mirrored from cyim 1.6.2's lint-correctness pass).

**1.2.1** — `lsp_uri_decode(uri)` shipped 2026-05-07. First
real `[lib]` bundle source change since 1.0.3 — closes cyim's
F-CO-4 closeout finding (URL-encoded `file://` URIs failed
cross-file goto-def / refs quickfix). Public helper in
`src/lsp_position.cyr`; reference glue in
`docs/examples/cyim_glue.cyr` calls it from the cross-file
branches. 16 new test assertions; 190 total. Distfile 2228 →
2305 lines (+77).

**1.2.0** — `:lsp-find-refs` / `gr` becomes a navigable quickfix
picker shipped 2026-05-07. `[lib]` bundle source unchanged across
1.0–1.2 series; dist regenerated with 1.2.0 banner.
`docs/examples/cyim_glue.cyr` now consumes cyim 1.5.0's
`plugin_list_display` ABI: rewritten `_cyim_lsp_ex_find_refs`
parses the response into parallel `(uri, line, char)` vecs,
builds `filename:line:col` labels, and displays the picker.
on_select loads the file via `plugin_buf_load_file` and
`buf_move`s to the destination. Empty-result case still surfaces
a status message. Minimum cyim version: **1.5.0**. URL-encoded
URIs + reference previews + open-in-split remain deferred (cyim
1.6+ work).

**1.1.0** — Reference glue activates cyim 1.4.2 ABIs shipped
2026-05-07. `[lib]` bundle source unchanged; dist regenerated
with new banner. `docs/examples/cyim_glue.cyr` now consumes
`plugin_register_normal_prefix_key` (binds `gd` / `gr`) and
`plugin_buf_load_file` (cross-file goto-def). cyim 1.4.3+ picks
this up; cyim 1.4.2 is the minimum host version. URL-encoded
paths in URIs and the find-refs quickfix list remain deferred
(quickfix awaits cyim 1.5.0's `plugin_list_display`).

**1.0.3** — Subprocess env passthrough shipped 2026-05-07.
`_lsp_proc_exec` now populates `envp` from `/proc/self/environ`
so children inherit cyim's full environment. Fixes the broken
`/usr/bin/env cyrius-lsp` lookup that v1.0.0–v1.0.2's empty
envp caused. Surfaced by cyim 1.4.1's `tests/smcyr/lsp_fold.smcyr`
end-to-end smoke. Audit doc § 5 framing corrected (envp scope
isn't a command-injection defense — argv hygiene is, unchanged).
174 assertions still PASS, fuzz/lint clean. Distfile +65 lines
(2163 → 2228) for the new helper.

**1.0.2** — Bundle shape correction shipped 2026-05-07. The v1.0.0
freeze listed `cyim_lsp_init()` and the six hook callbacks as
frozen `[lib]` exports; they were never viable bundle exports
(unresolved cyim-side symbol refs). v1.0.2 moves them out to
consumer-side glue (`docs/examples/cyim_glue.cyr`),
parameterizes `lsp_position.cyr` and `lsp_documents.cyr` to take
flat `(content_ptr, content_len)` instead of cyim buffer
handles, and renames the public position/path helpers without
the underscore prefix. See ADR 0001's v1.0.2 amendment.

**1.0.1** — Audit-finding repairs (F-1/F-2/F-3 defense-in-depth).

**1.0.0** — Public API freeze (broken; see 1.0.2 above).

**0.7.0** — M7 (closeout audit). 30-function dead-code floor
recorded; security re-scan clean.

**0.6.0** — M6 (navigation) shipped 2026-05-06. Ex-commands
`:lsp-goto-def` and `:lsp-find-refs`. Synchronous request/
response helper. Position conversions.

**0.5.1** — M5 (inline diag highlighting) shipped 2026-05-06.

**0.5.0** — M4 (diagnostics counts).

**0.4.0** — M3 (document sync).

**0.3.0** — M2 (subprocess lifecycle).

**0.2.0** — M1 (JSON-RPC framing).

**0.1.0** — scaffolded.

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`). A consumer
  of the bundle needs 6.7.22 or later (`sys_clock_monotonic_ns`; `alloc_push`,
  `alloc_pop` and `memmove` since 6.7.19).
- **cyim ABI target** (consumer-side glue): cyim 1.6.6 or later (`plugin_buf_load_file_split`); the surface is frozen by [ADR 0004](https://github.com/MacCracken/cyim/blob/main/docs/adr/0004-plugin-abi-freeze.md)
  and stable across cyim 1.x. The bundle itself
  has no cyim version coupling; only `docs/examples/cyim_glue.cyr`
  references the cyim plugin ABI.

## Source

**[lib] bundle modules** (in dependency order):

- `src/jsonrpc.cyr` — JSON-RPC framing. Public:
  `jsonrpc_version`, `jsonrpc_next_id`,
  `jsonrpc_build_notification`, `jsonrpc_build_request`,
  `jsonrpc_parse_frame`.
- `src/subprocess.cyr` — bidirectional-pipe primitives. Public:
  `lsp_proc_spawn`, `lsp_proc_send`, `lsp_proc_recv`,
  `lsp_proc_close` (idempotent), `lsp_proc_kill`, `lsp_proc_pid`,
  `lsp_proc_set_nonblock`, `lsp_proc_recv_nb`, `lsp_have_subproc`.
  32 B handle struct; two pipe pairs for bidirectional traffic. A write
  to a server that is gone answers -EPIPE and raises no SIGPIPE (Linux).
  `lsp_proc_close` waits for the child as long as it runs; the client ends
  its server with the internal `_lsp_proc_end`, which goes from a wait over
  SIGTERM to SIGKILL.
- `src/lsp_diags.cyr` — publishDiagnostics walker. Public:
  `lsp_diags_handle_frame`, `lsp_diags_lookup`, `lsp_diags_count`,
  `lsp_diags_format_status`, `lsp_diags_entry_count`,
  `lsp_diags_entry_tuple`, `lsp_diag_tuple_line/severity/msg`.
  Defines `_lsp_diags_find` / `_lsp_diags_count_pattern` /
  `_lsp_diag_parse_int` / `_lsp_diag_parse_string` (used by
  lsp_position too).
- `src/lsp_client.cyr` — LSP protocol client. Public:
  `lsp_client_start(cmd_path)`, `lsp_client_start_default()`,
  `lsp_client_stop`, `lsp_client_running`, `lsp_client_proc`,
  `lsp_client_describe`. Internal: `_lsp_initialize`,
  `_lsp_shutdown_handshake`, `_lsp_detach`, `_lsp_send_all` (no limit, for
  documents), `_lsp_send_by` (with one), `_lsp_request_sync`,
  and `_lsp_drain_frames` over one receive buffer that grows from 16 KB
  to at most 32 MiB. cyim's glue calls `_lsp_drain_frames` once per frame
  it draws.
- `src/lsp_state.cyr` — per-buffer state vec of 32 B entries
  `{buf_ptr (opaque key), version, opened, uri}`. Linear lookup.
  Public: `lsp_state_init/lookup/create/bump_version/mark_opened/
  is_opened/version/uri/buf/count`.
- `src/lsp_position.cyr` — line↔char/offset on flat (ptr, len).
  Public: `lsp_pos_offset_to_lc`, `lsp_pos_lc_to_offset`,
  `lsp_pos_extract_uri`, `lsp_pos_extract_first_line`,
  `lsp_pos_extract_first_character`, `lsp_uri_decode`,
  `lsp_ref_preview`. v1.0.2: parameterized to
  take `(content, content_len)` instead of opaque `b`; renamed
  to drop underscore prefix.
- `src/lsp_documents.cyr` — didOpen/didChange/didSave/nav senders.
  Public: `lsp_content_to_json_string`, `lsp_path_to_uri`,
  `lsp_path_is_cyr`, `lsp_doc_lazy_start`, `lsp_doc_send_did_open`,
  `lsp_doc_send_did_change`, `lsp_doc_send_did_save`,
  `lsp_nav_request_sync`, `lsp_streq`. Internal: builders
  (`_lsp_doc_build_*`, `_lsp_nav_build_params`), helpers
  (`_lsp_jesc_byte`, `_lsp_doc_itoa`, `_lsp_append`). v1.0.2:
  no consumer-side refs; previous editor-facing handlers
  (`lsp_doc_did_change(s)`, etc.) moved to consumer glue.

**[build] entry**:

- `src/main.cyr` — standalone driver (NOT in `[lib].modules`;
  for ad-hoc smoke / framing tests without cyim).
- `src/test.cyr` — `cyrius test` smoke (3 assertions).
- `src/version_str.cyr` — auto-generated from `VERSION` by
  `scripts/version-bump.sh`.

**Consumer-side reference glue (NOT in [lib], NOT shipped to
consumers as code — copied verbatim into the consumer's tree):**

- `docs/examples/cyim_glue.cyr` — cyim's reference glue. Hooks,
  ex-commands, buffer materialization, response handling.
- `docs/examples/README.md` — explains the consumer-side
  fold-in pattern.

## Build artifacts

- `build/cyim-lsp` — standalone driver binary
- `dist/cyim-lsp.cyr` — bundled distfile, **2844 lines** (v1.5.6),
  produced by `cyrius distlib` together with its list of stdlib leaves,
  `dist/cyim-lsp.deps`. It holds no reference to cyim-side symbols
  (`editor_*`, `buf_get`, `buf_len`, `plugin_register_*`, `DIAG_*`,
  `ACT_NONE`, `diag_new`). cyim consumes it via
  `include "lib/cyim-lsp.cyr"` after `cyrius deps`.

## Tests

| Suite | Assertions | Covers |
|---|---|---|
| `src/test.cyr` (`[build].test`) | 3 | smoke |
| `tests/cyim-lsp.tcyr` | 2 | smoke |
| `tests/jsonrpc.tcyr` | 24 | framing |
| `tests/subprocess.tcyr` | 43 | spawn, pipes, non-blocking reads, kill, close, against `/bin/cat` and `/usr/bin/env cat` |
| `tests/lsp_diags.tcyr` | 47 | diagnostics walker and table |
| `tests/lsp_documents.tcyr` | 50 | escape, message builders, document table |
| `tests/lsp_position.tcyr` | 72 | positions, Location parser, URI decoding, previews |
| `tests/lsp_client.tcyr` | 301 + 29 | the client against scripted servers: split and large frames, stray text, waits, a server that dies, hangs or does not read, signals, allocator scopes. The 29 run in three processes of their own |
| `tests/real_server.tcyr` | 24 | the client against the `cyrius-lsp` on `PATH` |

- `cyrius test` runs all nine. `tests/real_server.tcyr` fails when no
  `cyrius-lsp` is on `PATH`; the toolchain ships one.
- `fuzz/jsonrpc.fcyr` feeds 5000 random buffers to the frame parser.
  `tests/cyim-lsp.fcyr` is still the empty harness of the scaffold.
- `tests/cyim-lsp.bcyr`: four benchmarks (frame header, a frame of ten
  diagnostics, the escape of 10,000 bytes, a frame through a pipe and back).
- cyim's `tests/smcyr/lsp_fold.smcyr` drives the bundle inside cyim and is a
  CI step there.

## Dependencies

Direct (declared in `cyrius.cyml`):

- stdlib — `syscalls`, `alloc`, `fmt`, `io`, `string`, `str`,
  `vec`, `assert`, `process`

The bundle itself needs `syscalls`, `string`, `alloc`, `io`, `vec` and
`fnptr`; a consumer gets them through `dist/cyim-lsp.deps`.

## Consumers

| Consumer | Status |
|---|---|
| **cyim 1.13.2** | ships 1.5.5 on cyrius 6.7.18. Picking up 1.5.6 takes the tag in `[deps.cyim-lsp]` and a toolchain pin of 6.7.22 or later; its glue needs no edit. |
| cyim 1.9.1 – 1.13.1 | shipped against cyim-lsp 1.5.3 – 1.5.4, the first with a server that starts. |
| cyim 1.8.1 – 1.9.0 | shipped against cyim-lsp 1.5.2. Compiles and folds in cleanly; **LSP is non-functional on Linux** (BUG-002). The editor is unaffected — LSP is opt-in, and the failure is loud (`:lsp-status` reports "(not attached)"). |
| cyim 1.6.7 – 1.8.0 | shipped against cyim-lsp 1.5.0. Same latent argv bug. |
| cyim 1.5.3 – 1.6.6 | shipped against cyim-lsp 1.2.1 – 1.4.0 (URL-decode, reference previews). Same latent argv bug — present since v0.2.0. |
| cyim 1.4.0 – 1.5.2 | shipped against cyim-lsp 1.0.2 – 1.2.0 reference glue. |
| cyim 1.3.x | not applicable (no plugin pickup). |

## Next

What is open, and what it waits for, is in [`roadmap.md`](roadmap.md)
§ Open.
