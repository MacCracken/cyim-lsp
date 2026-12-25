# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.5.6] — 2026-12-24

Against a real `cyrius-lsp` the client lost answers. In cyim 1.13.2,
`:lsp-find-refs` and `:lsp-goto-def` on a file with 300 calls ended in "no response
from server"; the same cyim built with this bundle shows the list and jumps.
Starting a server, asking it and stopping it now end after a fixed time, also when
the server hangs. No public function changed its name, its arguments or what its
return values mean; `lsp_client_start` refuses some servers that it took before (see
Changed). "Before" below is the released 1.5.5.

### Fixed

- **A frame that arrives in two pieces is no longer lost.** `_lsp_drain_frames`
  started every call with an empty buffer and threw away what it had read of a
  frame when the rest was not there yet. `cyrius-lsp` writes the header and the
  body apart, so this happened by chance. The client now keeps those bytes.
- **A frame of more than 16 KB comes through.** It never did, because the buffer
  held 16 KB (8 KB during the handshakes), so `:lsp-find-refs` on a common
  function always ended without a result. One of cyim's own symbols has an answer
  of 33,657 bytes. The buffer now grows as a frame needs it, up to 32 MiB; the
  parser still refuses a body of more than 16 MiB.
- **Text that is no frame does not cost the frame behind it.** When a line that the
  server printed to its stdout came in one read with the frame behind it, the
  client dropped both. It now goes on at the next `Content-Length: `.
- **A request waits for its answer.** `lsp_nav_request_sync` looked 5000 times at
  an empty pipe and gave up, after 7 to 11 ms in five measured runs. A server
  that is still compiling the document answers later than that. It now waits up to
  5 seconds by the clock, whatever else the server sends meanwhile and also when
  the server does not read, and stops at once when the server closes its end.
- **Waiting costs no memory.** Every look took 16 KB from the heap for good: a
  request without an answer took 82 MB, fifty definition requests to a real
  server between 649 MB and 1,030 MB in three runs, in which 39 to 44 of the fifty
  were answered. The same fifty now take 33 KB, and all are answered.
  `lsp_ref_preview` took 1 MiB for each reference in the list and now reads all
  of them through one buffer.
- **A write to a server that is gone raises no SIGPIPE.** `lsp_proc_send` now
  answers -EPIPE on Linux. The default action of the signal ends the process, so a
  consumer that does nothing about it ended at its first write to a dead server.
  cyim has blocked SIGPIPE itself since 1.11.0 and was not affected. The caller's
  signal mask is as it was afterwards, and a caller that blocks SIGPIPE itself
  still finds the signal waiting. If the process has no file descriptor left at
  that moment, SIGPIPE stays blocked.
- **Starting and stopping a server end after a fixed time.** The client waited
  without a limit for the answer to `initialize`, and for the process to end when it
  stopped a server. It looked only once for the answer to `shutdown`, with a read
  that does not wait, so against `cyrius-lsp` that handshake failed in each of three
  runs and `exit` was not sent. The `initialize` handshake now has 10 seconds. A
  stop gives the server 1 second to answer `shutdown` and 1 second to exit after
  that, then sends SIGTERM and, 1 second later, SIGKILL. A server that gave no
  answer gets the SIGTERM at once. What still has no limit is the write of a
  document: once the pipe to a server that has stopped reading is full, the next
  edit waits for it, as before.
- **The server starts with a clean signal state.** It inherited the editor's
  blocked signals, and an ignored SIGPIPE. The child now empties its signal mask
  and sets SIGPIPE to its default before exec. cyim had asked for this.
- **An edit does not start a server again that would not start.**
  `lsp_doc_lazy_start` forked once per edit; cyim counted ten for ten edits. After
  a failed start it answers -1 until a server has been started by
  `lsp_client_start` or `lsp_client_start_default`, which is what `:lsp-restart`
  does. cyim had asked for this too.
- **The server gets the whole environment.** What came after the first 64 KB of it
  was cut off.
- **What the client keeps does not live in the caller's allocator scope.** The
  process handle, the receive buffer, the document table and the diagnostics come
  from the default heap when the caller has pushed a scope (`alloc_push`) of its
  own. `lsp_state_create` copies the URI it is given.
- `cyrius bench` works. `tests/cyim-lsp.bcyr` had called a `bench()` that no
  stdlib release has.

### Changed

- **Toolchain `6.7.18` → `6.7.24`.** `cyrius lib sync --full` re-vendored the
  stdlib. Nine files that 6.7.24 does not ship and nothing here includes are gone
  from `lib/`: `agnosys`, `base64`, `bigint`, `csv`, `cyml`, `linalg`, `matrix`,
  `toml` and `u128`.
- **`lsp_client_start` needs the answer to its own `initialize`.** 1.5.5 took the
  first frame from the server for it, whatever that was. The handshake now looks for
  the id of its request, as the requests for definitions and references always have:
  the text `"id":` with the number directly behind it, and only the first `"id":` in
  the message counts. A server that writes a blank there is refused after the 10
  seconds, with -1; 1.5.5 started it and then read neither its diagnostics nor its
  answers. A server that puts another `"id":` in front of its own, inside `result`
  for example, is refused too, and 1.5.5 worked with that one. `cyrius-lsp` writes
  neither.
- **A stop does not wait for a compile any more.** `cyrius-lsp` reads nothing while
  it compiles. When a stop, `:lsp-restart` right after an edit for example, comes
  more than 1 second before the compile is done, the server counts as one that gave
  no answer and gets the SIGTERM. The `cyrius check` that it had started runs on
  without it, and what the two have written to `$TMPDIR` or `/tmp` stays there:
  1.35 MB for cyim's `src/main.cyr`, 104 KB for its `lib/darshana.cyr`. 1.5.5 waited
  for the compile, 1.0 to 2.8 seconds in six runs, and nothing was left.
- **A consumer needs cyrius 6.7.22 or later**, for `sys_clock_monotonic_ns`
  (`alloc_push`, `alloc_pop` and `memmove` came with 6.7.19). With 6.7.18, cyim's
  present pin, its build stops at those four names. cyim builds with this bundle,
  for Linux and for agnos, on 6.7.22 and on 6.7.24.
- The bundle names no system call by its number any more. `lsp_proc_set_nonblock`
  uses the stdlib's `fd_set_nonblocking` and the environment comes from
  `env_block`, one definition each for all targets.
- `args` is no longer in `[deps].stdlib`; `io` brings its agnos part along since
  cyrius 6.6.6. The bundle's own list, `dist/cyim-lsp.deps`, names the same six
  leaves as before.
- Sizes, before → now: the driver 148,872 → 133,784 bytes, for agnos
  153,288 → 142,040, for aarch64 202,040 → 199,320.
- Speed, best of five alternating runs against 1.5.5 on cyrius 6.7.18, on a busy
  machine. In processor time: a frame header parsed in 82 ns (129 before), a frame
  of ten diagnostics stored in 79 µs (106), 10,000 bytes escaped in 140 µs (199).
  By the clock: a frame through a pipe to `cat` and back in 81 µs (97).
- The workflows download the toolchain's installer to a file and then run it. In
  `curl | sh` a failed download left the shell an empty script, which succeeds.
- `cyrius build` without arguments writes to `build/`, and the driver binary that
  had been committed at the root of the repository is gone.

### Added

- `tests/lsp_client.tcyr` runs the client against scripted servers and decides
  which bytes arrive when: 301 assertions, and 29 more in processes of their own.
- `tests/real_server.tcyr` opens a document with the `cyrius-lsp` on `PATH`, reads
  its diagnostics, asks for definitions and 301 references, changes and saves the
  document and stops: 24 assertions. No test here had called
  `lsp_client_start_default()` until now.
- Nineteen more assertions in `tests/subprocess.tcyr`, for `lsp_proc_kill`,
  `lsp_proc_recv_nb` and `lsp_proc_set_nonblock`, which only the client had called
  so far, and six more in `tests/lsp_position.tcyr` and `tests/lsp_documents.tcyr`.
  In all 595 assertions in nine suites, 216 in seven before.

### Documentation

- The README described the 0.1.0 scaffold. It now describes the bundle, how cyim
  takes it in and which hooks the reference glue registers.
- The roadmap begins with what is open and what each item waits for. `gd` / `gr`,
  cross-file jumps and the reference list, which shipped in 1.1.0 and 1.2.0, were
  still listed as waiting for cyim.
- `state.md`, `SECURITY.md`, `CONTRIBUTING.md`, the ADR index and the guide no
  longer name files, functions and gates that do not exist.

## [1.5.5] — 2026-12-10

### Changed

- **Toolchain `6.6.2` → `6.7.18`.** `cyrius lib sync --full` re-vendored the 6.7.18 stdlib snapshot (the
  twelve `./lib/ shadows version-pinned` warnings are gone). As a stdlib-only project, the repo gained its
  first `cyrius.lock` on the next `cyrius deps` (cyrius 6.6.9 behaviour). No source change was needed:
  there is no `!` operator anywhere in `src/`, `tests/`, `fuzz/` or `docs/examples/` (6.7.3 made a lone
  `!` real), no newly reserved word (`trait`, `const`, `true` / `false`, `do`, `dyn`; the `fncall2` in
  `src/lsp_client.cyr` is a call, and 6.6.20 reserves only definitions of that name), no narrow typed
  pointer (6.7.8), no struct (6.7.10) and no `f32` (6.7.6). The agnos-only fns in `src/subprocess.cyr`
  sit in `#ifdef` / `#ifndef` arms, so 6.6.20's "a redefined fn binds to its last definition" does not
  reach them.
- **`dist/cyim-lsp.cyr` regenerated** (`cyrius distlib --all`; `distlib --check` called the 6.6.2 bundle
  stale). The bundle gains the compile-verified `# Requires` include block that cyrius 6.6.18 added;
  every module body is byte-identical. The `dist/cyim-lsp.deps` sidecar is now derived by compiling the
  bundle on six targets, not copied from `[deps] stdlib`: it goes from ten leaves (`syscalls`, `alloc`,
  `fmt`, `io`, `string`, `str`, `vec`, `args`, `assert`, `process`) to six (`string`, `alloc`,
  `syscalls`, `vec`, `fnptr`, `io`). A consumer that got `fmt`, `str`, `args`, `assert` or `process`
  only through this sidecar must declare them itself; `fnptr` is new to the list.
- **Checks, 6.6.2 → 6.7.18:** host and `--agnos` builds of `src/main.cyr` OK → OK, and the banner prints
  the same three lines; bare `cyrius test` 6 suites / 213 assertions → 7 suites / 216, all passing (since
  6.6.17 it also runs the `[build].test` entry `src/test.cyr`, whose 3 assertions the baseline ran
  separately); CI's per-file loop gives identical counts for every file (2, 24, 47, 48, 68, 24 and 3);
  `cyrius fuzz` 2 passed → 2 passed; `cyrius lint` on `src/*.cyr` 0 warnings → 0. The binaries are
  larger (110,472 → 148,872 bytes host, 106,288 → 153,288 agnos) because the 6.7.18 stdlib modules carry
  more code.
- **Still red, unchanged by the move:** `tests/cyim-lsp.bcyr` does not build at 6.6.2 or 6.7.18. It calls
  `bench(name, &fn, n)`, which no stdlib release defines (`lib/bench.cyr` has `bench_new` /
  `bench_batch_start` / …), and `bench` is not a declared stdlib leaf. CI does not build it.

## [1.5.4] - 2026-09-11

### Changed

- **Toolchain `6.5.18` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.


## [1.5.3] — 2026-08-23

**LSP starts. `var argv[4]` was sized in pointer slots, not bytes — and that
one character is why `lsp_client_start_default()` has answered -1 for every
consumer since v0.2.0.**

cyim's `tests/smcyr/lsp_fold.smcyr` goes from **4 passed / 9 failed** to
**13 passed / 0 failed** against a real `cyrius-lsp`.

### Fixed

- **`_lsp_proc_exec` overran its argv array on every spawn** (`src/subprocess.cyr`).

  In Cyrius, `var buf[N]` reserves **N bytes**. The array holds four 64-bit
  pointers — `cmd`, `arg1`, `arg2`, `NULL` — so it needs `4 * 8 = 32`. It said
  `var argv[4]`: **four bytes**, taking up to 32 bytes of pointer writes.
  `var fallback[1]` eleven lines down was the same mistake, one byte for an
  8-byte NULL slot.

  `lsp_client_start_default()` passes `("/usr/bin/env", "cyrius-lsp", 0)`, so
  `ai` reaches 2 and the writes span `[0, 24)` — six times the declared size.
  The adjacent stack was clobbered, `execve` received a malformed vector, it
  failed, and the child fell through to its own `sys_exit(127)`.

  **The symptom was silence.** Consumers saw `lsp_client_start_default()`
  return -1 and `lsp_client_describe()` report `"(not attached)"`, with
  nothing on stderr — because `execve` never took, so `env` was never there to
  complain that it couldn't find `cyrius-lsp`. Every plausible cause pointed
  elsewhere: the server was fine, it answered a hand-fed `initialize` with a
  well-formed 374-byte frame, and its startup banner went to stderr rather
  than polluting the protocol stream.

  Proven by A/B in a single process: the bundle's `lsp_proc_spawn` and a local
  copy of the same function differing **only** in `argv[4]` vs `argv[32]`, run
  against the same arguments — the local copy gets a 397-byte `initialize`
  response, the bundle gets EOF.

  Sized correctly, with the arithmetic written down beside the declaration.

### Why the test suite did not catch it

`tests/subprocess.tcyr` spawned `/bin/cat` with `arg1 = arg2 = 0`. That leaves
`ai` at 1, so only 16 bytes are written — a smaller overrun that happened not
to break that particular exec, and the pipe round-trip passed cleanly in CI
for eight releases.

**The bug needs an actual argument to bite**, and no test passed one. Verified
in the same A/B run: the bundle spawning an absolute path with no args works
fine; the same bundle spawning `/usr/bin/env cyrius-lsp` dies.

### Added

- **`tests/subprocess.tcyr` — spawn WITH arguments** (24 assertions, was 16).
  Two new groups using `/usr/bin/env cat` as the mock: the same stdin→stdout
  pass-through as `/bin/cat`, reached through an argv that actually carries
  arguments. One-argument and two-argument forms, the second driving `ai` to 2
  and the NULL terminator to offset 24 — the deepest write the builder makes,
  and the exact shape `lsp_client_start_default` performs.

  Mutation-tested: restoring `argv[4]` / `fallback[1]` fails 4 of them, with
  `recv` returning 0 (EOF — the child died on exec) rather than the echo.

### The shape, for whoever hits it next

This is the **third** slot-vs-byte bug found in this ecosystem, and the second
in this file:

- `lsp_proc_close`'s `var status_buf[1]` — a 4-byte kernel status word, fixed
  at **v1.5.2**. Its fix comment sits ~150 lines below `_lsp_proc_exec` and
  names the exact mechanism: *"latent before cyrius 6.3.13 moved locals onto
  the stack behind a guard page."* **That sweep caught the reap buffer and
  missed the exec buffer.**
- `argv[4]` / `fallback[1]` — this cut.
- cyim's own `_cmd_ls_put_int` scratch, found by cyim's 1.8.3 audit looking
  for the *shape* rather than the symptom.

If you are adding a `var buf[N]` that will hold pointers, N is
`slots * 8`. Grepping for `var [a-z_]*\[[1-7]\]` finds the whole class in a
second.

## [1.5.2] — 2026-08-11

**Toolchain pin bump cyrius `6.2.11` → `6.5.18`, and the agnos capability gate
that pin exposed.** cyim's `--agnos` build was failing inside *this* repo's
bundle; the whole cut is that failure and everything found underneath it.

### Fixed

- **The spawn half is now gated out of the agnos build, not merely left
  unreachable.** `lsp_proc_spawn` / `_lsp_proc_exec` / `_lsp_proc_envp_from_self` /
  `lsp_proc_set_nonblock` are each written as a matched `#ifdef` / `#ifndef
  CYRIUS_TARGET_AGNOS` pair of **complete definitions**, so the agnos build
  references `sys_fork` / `sys_execve` / `sys_dup2` nowhere at all. Previously
  those three were emitted unconditionally and survived only because no consumer
  address-took an LSP handler on agnos — a warn-only "undefined function" that
  becomes a hard error the moment one does.

  ⛔ The arms wrap whole function bodies deliberately. An `#ifdef … return 0;
  #endif` early return leaves the *rest* of the function outside the conditional
  and therefore still compiled: the undefined symbol survives and only the
  runtime path changes.

- **Three functions here reached the kernel by raw Linux syscall number, and
  agnos assigns those numbers to different calls.** This was the more serious
  half of the gate — not a build error, but a silent misdirection:

  | call site | Linux | agnos |
  |---|---|---|
  | `syscall(0, …)` | `read` | `SYS_EXIT` — terminates the editor |
  | `syscall(2, …)` | `open` | `SYS_GETPID` — returns a pid, so the `fd < 0` guard **passes** |
  | `syscall(3, …)` | `close` | `SYS_SPAWN` — spawns an in-memory ELF |
  | `syscall(72, …)` | `fcntl` | `SYS_SHM_WRITE` — writes shared memory |

  `lsp_proc_set_nonblock`'s `syscall(72, read_fd, 4, flags | 2048)` — nominally
  "set O_NONBLOCK" — is `shm_write(id, user_src, size)` on agnos: a write through
  a caller-controlled pointer from a call whose stated job is to flip a flag. An
  undefined function is a loud failure; this would have been a quiet one.

- **`json` was declared in `[deps].stdlib` since v0.2.0 and never called.** Every
  LSP payload is scanned by this repo's own readers (`_lsp_diag_parse_int`,
  `_lsp_diags_find`, lsp_position's coord parsers), chosen so diagnostics parsing
  does not allocate a document tree per `publishDiagnostics`. The declaration went
  stale when cyrius folded `json` into `bayan`, leaving no `lib/json.cyr` in the
  6.5.x stdlib — and nothing broke here only because this repo's committed `lib/`
  still carried a **pre-fold `json.cyr`** (`lib sync` copies, it does not prune).
  It surfaced the instant a consumer resolved the new `dist/cyim-lsp.deps` sidecar
  against a correctly-synced stdlib: *"dep cyim-lsp requires 'json' but it is not
  in the cyrius stdlib"*. Dropped rather than repointed at `bayan` — repointing
  would fold ~5.4 KLOC into every consumer to satisfy a dependency that does not
  exist. Stale `lib/json.cyr` deleted.

- **`args` added to `[deps].stdlib` — required on agnos only.** `io.cyr`'s
  `getenv()` delegates to `args_agnos.cyr`'s `_agnos_getenv` under
  `CYRIUS_TARGET_AGNOS`, because agnos has no `/proc/self/environ` and stages envp
  on the exec init stack instead. Declaring `io` without `args` builds clean on
  Linux and leaves an undefined function on agnos.

- **`src/test.cyr` did not compile.** It includes `src/lsp_client.cyr`, which calls
  into both `subprocess.cyr` and `lsp_diags.cyr`, but included neither — the same
  defect as the `tests/lsp_documents.tcyr` entry below, in the `[build].test` entry
  CI actually runs. Includes added in `[lib].modules` order.

- **`lsp_proc_close`'s `sys_waitpid` was Linux-shaped unconditionally, breaking every
  `--agnos` build of the bundle.** The raw `sys_*` wrappers are per-target by design
  (`lib/syscalls_<arch>_<os>.cyr`) and agnos's `sys_waitpid(pid)` takes **one** argument,
  returning the child's exit code directly, against Linux's three-argument
  `sys_waitpid(pid, statusp, options)` that fills a wait-status word. cyrius only warned
  about the mismatch until **v6.5.1** escalated a wrong argument count to a hard error —
  at which point this stopped being cosmetic and started failing the build of every
  consumer that prepends the bundle. Reported from cyim, whose `--agnos` build failed at
  `lib/cyim-lsp.cyr:459`. Now `#ifdef`-branched per target, the same per-target arity
  class sigil fixed in 3.9.8 (`_sig_unlink`) and sit in 1.3.4 (`sit_mkdir`/`sit_rmdir`).

  The spawn half (`sys_fork` / `sys_execve` / `sys_dup2`) has no agnos peer at all, so no
  LSP server can actually start there; the branch exists so the bundle compiles as dead
  code on agnos, and is correct if a peer ever lands.

- **`var status_buf[1]` was a 3-byte stack overwrite on every reap.** A *function-local*
  `var X[N]` allocates N **bytes** in cyrius (module-scope is N × u64 — the units differ
  by scope), and the kernel writes a 4-byte status word into it. Now `var status_buf[8]`,
  matching the stdlib's own `wait_pid`. Latent before cyrius 6.3.13 moved locals onto the
  stack behind a guard page.

- **`tests/lsp_documents.tcyr` no longer compiles standalone.** It includes
  `src/lsp_client.cyr`, which calls into `lsp_diags`, but was the only test of the three
  that did not also include `src/lsp_diags.cyr`. Harmless while undefined functions were
  a warning; current cyrius refuses to emit a binary with reachable undefined functions.
  Added the include, matching `lsp_position.tcyr` and `lsp_diags.tcyr`. Suite **48
  passed, 0 failed** (was 5 of 6 files, one failing to compile).

- `dist/cyim-lsp.cyr` regenerated (2571 lines, was 2425 at 1.5.0) so the bundle
  carries the above, along with `dist/cyim-lsp.deps` (10 stdlib leaves — `json`
  out, `args` in).

### Added

- **`LSP_HAVE_SUBPROC` capability flag + `lsp_have_subproc()` accessor** — 0 on
  agnos, 1 elsewhere, mirroring kriya's `K_HAVE_*` pattern in `src/lib/sys.cyr`.
  Lets a consumer skip registering LSP entirely, or report "not supported on this
  system", instead of surfacing a spawn refusal as an error. On agnos
  `lsp_proc_spawn` answers 0, which `_lsp_client_start_with` has tested since
  v0.3.0 (`if (p == 0) { return 0 - 1; }`), so `lsp_client_start*` degrades to the
  ordinary "server did not start" path every consumer already handles — no new
  error path, no partial state, and no pipe fds leaked (we never open them).

- **CI now builds the `--agnos` target.** This is the gate whose absence let the
  break ship: the bundle is prepended verbatim into consumers that build for
  agnos, so an agnos-invalid call in `[lib].modules` breaks *their* build, not
  ours, and nothing here ever compiled the agnos arm. Host tests structurally
  cannot catch this class — the `#ifdef CYRIUS_TARGET_AGNOS` arms are never
  compiled on the host, so a green suite says nothing about them.

- `tests/subprocess.tcyr` asserts `lsp_have_subproc() == 1` on the host. Scoped
  honestly: a host run cannot assert the agnos value, and pretending otherwise
  would be a vacuous test. What it catches is the arms being swapped or the Linux
  arm being lost to a mispaired `#ifdef`.

### Changed

- **Toolchain pin `6.2.11` → `6.5.18`** (current cyrius release), vendored `lib/`
  re-synced via `cyrius lib sync --full` (107 modules). The stale pin is the root
  cause the arity error stayed invisible in this repo: cyrius **6.5.1** made a
  wrong argument count a hard error, but CI was still installing 6.2.11, so the
  break could only ever be discovered by a consumer.

### Verification

Suite **208 passed, 0 failed** across 7 files (was 204 in 6 files, with
`src/test.cyr` failing to compile): cyim-lsp 2, jsonrpc 24, lsp_diags 47,
lsp_documents 48, lsp_position 68, subprocess 16, `src/test.cyr` 3. Both
`cyrius build` and `cyrius build --agnos` complete with **zero warnings**.
Consumer check: cyim's `cyrius build --agnos src/main.cyr` — the failure that
opened this cut — now succeeds clean.

## [1.5.1] — 2026-06-15

**Toolchain pin bump cyrius `5.10.20` → `6.2.11`.** Catch-up cut
mirroring cyim's move to the 6.2.11 pin. Pure pin change — no
`[lib]` source modifications, no example-glue changes, no protocol
or behaviour delta. First cut across the 5.x → 6.x boundary; the
vendored stdlib (`lib/`) was re-synced via `cyrius lib sync` (97
modules; new 6.x additions — TLS stack, `simd`, `sync`, `bayan`,
`ganita` — pulled in, none of the listed `[deps].stdlib` modules
dropped). Cut as a patch (1.5.0 → 1.5.1) because consumers pinning
cyim-lsp need to know the toolchain expectation moved, but no
public surface changed. Distfile regenerated under 6.2.11 —
banner-only delta vs 1.5.0; no symbol changes. All gates green:
48 + 6 test assertions pass, 7 src files lint-clean (per-file
iteration), fmt-clean.

## [1.5.0] — 2026-05-09

**Open-in-split for `:lsp-find-refs` — consumer-side activation
against cyim 1.6.6's `plugin_buf_load_file_split` ABI.**

cyim 1.6.6 added `plugin_buf_load_file_split(s, path, direction)`
plus `SPLIT_HORIZONTAL` / `SPLIT_VERTICAL` constants — the cyim
side of the long-deferred "open-in-split" carry-over from 1.5.x
polish. cyim-lsp 1.5.0 is the consumer side: two new ex-commands
(`:lsp-find-refs-split` / `:lsp-find-refs-vsplit`) thread a mode
flag into the existing references-picker flow so that selecting
a result opens it beside the current buffer instead of replacing
it.

The **`[lib]` bundle source is unchanged at 1.5.0** — banner-only
distfile delta (2425 lines, byte-identical to 1.4.0). Same
convention as 1.1.0 / 1.2.0 cuts (consumer-side glue activation
against new cyim ABI; bundle protocol code untouched). Cut as a
minor (1.4.x → 1.5.0) so consumers pinning cyim-lsp can track
the new ex-command surface via the version delta.

Minimum cyim version for the 1.5.0 reference glue: **cyim 1.6.6**
(the version that introduced `plugin_buf_load_file_split`).
Consumers on cyim < 1.6.6 stay on cyim-lsp 1.4.0 glue and lose
nothing functional — the in-place `:lsp-find-refs` continues to
work.

### Added — `docs/examples/cyim_glue.cyr`

- **`_cyim_lsp_ref_split_mode` module-level state** (i64; default
  0). Three values: `0` = in-place (matches pre-1.5.0 behaviour
  exactly), `1` = horizontal split, `2` = vertical split. Set
  by the entering ex-command, read by `_cyim_lsp_on_ref_select`
  at jump time. Reset on every ex-command call so a `-split`
  invocation followed by plain `:lsp-find-refs` doesn't carry
  the split mode forward.
- **`_cyim_lsp_ex_find_refs_with_mode(s, mode)`** — extracted
  shared body of the three find-refs ex-commands. Sets the
  mode global, then runs the existing find/parse/display flow.
- **`_cyim_lsp_ex_find_refs_split(s)`** — registered against
  `:lsp-find-refs-split`. Calls `_cyim_lsp_ex_find_refs_with_mode(s, 1)`.
- **`_cyim_lsp_ex_find_refs_vsplit(s)`** — registered against
  `:lsp-find-refs-vsplit`. Calls `_cyim_lsp_ex_find_refs_with_mode(s, 2)`.
- **`cyim_lsp_init`** registers both new ex-commands alongside
  the existing four.

### Changed — `docs/examples/cyim_glue.cyr`

- **`_cyim_lsp_on_ref_select`** branches on `_cyim_lsp_ref_split_mode`:
  - mode 0 → `plugin_buf_load_file(s, path)` (1.4.0 behaviour
    preserved byte-for-byte).
  - mode 1 → `plugin_buf_load_file_split(s, path, SPLIT_HORIZONTAL)`.
  - mode 2 → `plugin_buf_load_file_split(s, path, SPLIT_VERTICAL)`.
  Mode-0 path remains the default; existing `:lsp-find-refs`
  consumers see no behaviour change.
- **`_cyim_lsp_ex_find_refs(s)`** thinned to a single line:
  `return _cyim_lsp_ex_find_refs_with_mode(s, 0);` — the body
  moved to the helper.
- **Header comment "cyim plugin ABI consumed"** lists the new
  cyim 1.6.6 surface (`plugin_buf_load_file_split`,
  `SPLIT_HORIZONTAL` / `SPLIT_VERTICAL`).

### Status

- **`[lib]` bundle source unchanged.** Same 7 modules, same
  symbols, same protocol code as 1.4.0. distfile regenerated to
  pick up the v1.5.0 banner; otherwise byte-identical at 2425
  lines. Same convention as 1.1.0 / 1.2.0 cuts.
- **Public API freeze (ADR 0001) holds** — no `[lib]` symbol
  changed shape. The new ex-command names are example-glue
  state, not part of the bundle's public ABI.
- **Minimum cyim version**: 1.6.6 for the new ex-commands.
  Earlier consumers (cyim 1.5.0+ on cyim-lsp 1.4.0 glue)
  continue to work without change.

### Tests

- `cyrius test` — **7 suites, 210 assertions PASS** (unchanged
  from 1.4.0; `[lib]` source untouched, example glue isn't in
  any test harness's include chain).
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 10 src files + `docs/examples/cyim_glue.cyr`,
  0 warnings each.
- `cyrfmt --check` — 10 files clean.
- `cyrius distlib` — regenerated `dist/cyim-lsp.cyr`, **2425
  lines** (banner says v1.5.0; byte-identical to 1.4.0
  otherwise).

### Verification path (cyim 1.6.7 pickup)

When cyim 1.6.7 picks up via `[deps.cyim-lsp].tag = "1.5.0"`
and updates `src/plugins/lsp_glue.cyr` to mirror this CHANGELOG's
example-glue changes, three ex-commands are available:

- `:lsp-find-refs` — picker; Enter loads in-place (unchanged).
- `:lsp-find-refs-split` — picker; Enter splits horizontal,
  loads in new pane below, focus moves there.
- `:lsp-find-refs-vsplit` — picker; Enter splits vertical, loads
  in new pane right, focus moves there.

Keymap suggestions (cyim's `cyim_lsp_init` doesn't bind these
to `g<letter>` prefixes; users can assign via `:set` or future
`.cyimrc` keymap surface): `gR` → `:lsp-find-refs-vsplit`,
keeping the current buffer beside the references; `:gR` →
`:lsp-find-refs-split` for horizontal.

## [1.4.0] — 2026-05-09

**`lsp_ref_preview(uri, line, max_chars)` — source-line previews
in the `:lsp-find-refs` quickfix picker.**

cyim-lsp 1.0.x–1.3.0 surfaced the references picker as
`filename:line:col` labels — enough to navigate, but the user has
to actually jump before knowing what's *at* each reference.
v1.4.0 closes that gap with a public bundle helper that returns
the source-line snippet for a given `(uri, line)` location,
leading whitespace stripped, capped at a caller-controlled byte
count. The reference glue's `_cyim_lsp_label_for_ref` formatter
appends the snippet after the coordinates, separated by two
spaces.

This is the **second real `[lib]` bundle source change** in the
1.x line (after 1.2.1's `lsp_uri_decode`). Cut as a minor
(1.3.0 → 1.4.0) per ADR 0001's freeze envelope: additions are
allowed, and a new public symbol on `[lib]` is the kind of
addition consumers want to see in the version delta.

Closes the **"reference previews"** carry-over item from cyim's
1.5.x deferred polish list — formally placed as cyim 1.6.5 in
the catch-up roadmap.

### Added — `[lib]` bundle (`src/lsp_position.cyr`)

- **`lsp_ref_preview(uri, line, max_chars)`** — public helper.
  Returns a fresh heap cstring; caller doesn't free (matches the
  `lsp_uri_decode` / `lsp_path_to_uri` / `lsp_pos_extract_uri`
  lifetime convention). Returns 0 on null uri, non-positive
  `max_chars`, file-read failure, line out of range, or alloc
  failure. `line` is 0-indexed (LSP wire format), matching the
  existing `_cyim_lsp_refs_lines` storage.
- Read strategy: `file_read_all` into a 1 MiB heap buffer.
  Files larger than 1 MiB fall back to no-preview (the picker
  label still surfaces `filename:line:col` and navigates
  correctly).
- Edge handling:
  - **CRLF endings**: trailing CR stripped before cap.
  - **Leading whitespace** (space + tab): stripped, since
    typical preview width doesn't justify burning bytes on
    indentation.
  - **Empty line**: returns empty cstring (caller can skip it
    via `strlen`); the label formatter omits the separator
    when `pl == 0`.
  - **Tab-indented code**: tab handling matches space —
    stripped from leading position, kept literal mid-line.

### Changed — `docs/examples/cyim_glue.cyr`

- `_cyim_lsp_label_for_ref(uri, line, char)` — calls
  `lsp_ref_preview(uri, line, 80)` and appends the result to the
  label after `filename:line:col` separated by two spaces.
  `preview_max = 80` comfortably fits typical popup widths
  without dominating; cyim's `plugin_list_display` truncates
  further if needed.
- Falls through cleanly when `lsp_ref_preview` returns 0:
  `pl > 0` guards both the separator and the copy loop, so the
  label is byte-identical to 1.3.0's output in the
  no-preview-available case (file too big / line OOB / alloc
  fail).
- Header comment "cyim-lsp bundle helpers consumed" lists the
  new helper alongside `lsp_uri_decode`.

### Tests

- `tests/lsp_position.tcyr` — **54 → 68 assertions** (+14
  across 12 new groups for `lsp_ref_preview`):
  - Plain line, leading-spaces strip, leading-tab strip,
    cap-at-max_chars (exact strlen verify), CRLF strip,
    empty-line returns empty cstring, line walk past empty
    intermediate, line out of range → 0, null uri → 0,
    `max_chars=0` → 0, `max_chars<0` → 0, missing file → 0.
  - Fixture: `/tmp/cyim-lsp-ref-preview-test.txt` written
    via `file_write_all`; 7-line layout exercises every edge.
- `cyrius test` — **7 suites, 210 assertions PASS** (was 196
  at 1.3.0).
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 10 src files, 0 warnings each (per-file
  iteration).
- `cyrfmt --check` — 10 files clean.
- `cyrius distlib` — regenerated `dist/cyim-lsp.cyr`,
  **2425 lines** (was 2305 at 1.3.0; +120 lines = `lsp_ref_preview`
  body + module header rewrite for the public-surface listing).

### Status

- **Minimum cyim version** for the 1.4.0 reference glue:
  cyim 1.5.0 (unchanged — `plugin_list_display` ABI consumer
  is the gate). Older consumers on cyim-lsp 1.0.x glue continue
  to work against cyim 1.4.0+ without picking up previews.
- **ABI freeze** (ADR 0001) holds: 1.4.0 is an additive change
  (`lsp_ref_preview` is new; no existing symbol changed shape).
  All 1.x guarantees stand.

### Verification path (cyim 1.6.5 pickup)

When cyim 1.6.5 picks up via `[deps.cyim-lsp].tag = "1.4.0"`
and updates `src/plugins/lsp_glue.cyr` to mirror this CHANGELOG's
`docs/examples/cyim_glue.cyr` change, opening a `.cyr` file with
`cyrius-lsp` on PATH and running `gr` over a symbol surfaces
`filename:line:col  source-snippet-here` for each reference,
with leading whitespace stripped and the snippet capped at 80
bytes. Files >1 MiB or out-of-range lines surface the bare
`filename:line:col` (graceful fallback), unchanged from 1.3.0.

## [1.3.0] — 2026-05-09

**Toolchain pin bump cyrius `5.9.16` → `5.10.10`.** Catch-up cut
mirroring cyim's 1.6.1 toolchain move. Pure pin change with no
`[lib]` source modifications, no example-glue changes, no
protocol or behaviour delta. Cut as a minor (1.2.x → 1.3.0)
because consumers pinning cyim-lsp need to know the toolchain
expectation moved — same convention vyakarana followed at its
2.2.0 cut.

cyim's 1.6.1 already moved cyim-lsp's `[package].cyrius` value
in-tree; 1.3.0 publishes that change as a tag so cyim 1.6.3 can
consume it via `[deps.cyim-lsp].tag = "1.3.0"` instead of the
1.2.1 distfile under a 5.9.16 banner.

### Changed

- **`cyrius.cyml`** — `[package].cyrius = "5.10.10"` (was
  `"5.9.16"`). Local toolchain conformed via `cyriusly use 5.10.10`
  per the pin-authority rule (pin authoritative; local conforms).
  cyim's 1.6.1 already made this edit in-tree; 1.3.0 is the tag
  publish.
- **`dist/cyim-lsp.cyr`** — regenerated under cyrius 5.10.10.
  Banner now reads `Version: 1.3.0`. Line count **2305**
  (byte-identical to 1.2.1 modulo the version banner; no `[lib]`
  symbol changes). Stdlib drift inherited via `cyrius deps` is
  byte-equivalent under DCE on cyim's consumer side.

### Stdlib drift inherited (informational)

The 5.9.16 → 5.10.10 cyrius window includes stdlib shape changes
that cyim-lsp inherits via `cyrius deps`:

- `lib/string.cyr` — `strlen` gained an explicit `: i64` return
  type and a word-at-a-time SWAR implementation. Functionally
  equivalent.
- `lib/string.cyr` — `println_int(n: i64)` added. cyim-lsp doesn't
  consume directly.
- `lib/str.cyr` — return-type annotations added to `str_from`,
  `str_new`, `str_from_a`, `str_new_a`. Behaviour unchanged.
- 5.10.x window broadly: SIMD primitives, multi-stack
  `#derive(...)` directives, JSON RFC 8259 §7 escape compliance,
  TLS plumbing, return-cap raise, version-lib path fix. None of
  these touch cyim-lsp's surface — JSON-RPC framing uses
  `lib/json.cyr` for parse, and cyim-lsp's own escape pass
  (`_lsp_jesc_byte`) for build.

None of these affect cyim-lsp's runtime behaviour — gates verify
identical output across both versions.

### Status

- **No code changes** in `src/`, `tests/`, `fuzz/`, or
  `docs/examples/`. Pure infrastructure cut. The 1.2.1 surface
  (`lsp_uri_decode` and friends) is preserved verbatim.
- **`[lib]` bundle source unchanged.** Same 7 modules:
  `jsonrpc`, `subprocess`, `lsp_diags`, `lsp_client`, `lsp_state`,
  `lsp_position`, `lsp_documents`. Banner-only delta in
  `dist/cyim-lsp.cyr`.
- **Minimum cyim version** for the 1.3.0 reference glue:
  cyim 1.5.0 (unchanged from 1.2.0 — the `plugin_list_display`
  ABI consumer is the gate, not the toolchain pin).

### Verification

- `cyrius test` — **7 suites, 196 assertions PASS**, 0 failures.
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 10 src files, 0 warnings each (per-file
  iteration, mirroring cyim 1.6.2's lint-correctness fix).
- `cyrfmt --check` — 10 files clean.
- `cyrius distlib` — regenerated `dist/cyim-lsp.cyr` (2305 lines).
- `cyriusly use 5.10.10` — local toolchain conformed.

### cyim consumer pickup

cyim 1.6.3 (next bite) will:
1. Bump `[deps.cyim-lsp].tag` 1.2.1 → 1.3.0 in `cyrius.cyml`.
2. Run `cyrius deps` to re-resolve.
3. Verify build / test / smoke / fuzz / bench.
4. Document the pickup in cyim's CHANGELOG.

No cyim source changes expected — banner-only consumer-side
visible delta.

## [1.2.1] — 2026-05-07

**`lsp_uri_decode(uri)` — percent-decoding for `file://` URIs.**

cyim-lsp 1.0–1.2.0 stripped `file://` with a direct byte-7 slice
and passed the result verbatim to `plugin_buf_load_file`. Files
with spaces / non-ASCII / percent-encoded paths failed to load
(the OS open() got the raw `%20` etc. bytes). v1.2.1 adds
`lsp_uri_decode(uri)` — a public bundle helper that materializes
a real filesystem path from any RFC 3986–conformant
percent-encoded URI.

This is a **real bundle source change** at 1.2.x — the first
since 1.0.3. Previous 1.1.0 / 1.2.0 cuts updated only the
example glue.

Closes cyim's
[F-CO-4 from the v1.5.2 closeout audit](https://github.com/MacCracken/cyim/blob/main/docs/audit/2026-05-07-1.5x-closeout.md)
and the matching deferred LSP polish item from cyim's roadmap.

### Added — `[lib]` bundle (`src/lsp_position.cyr`)

- `lsp_uri_decode(uri)` — public helper. Decodes `%XX` hex escapes
  (case-insensitive); literal-passes malformed sequences (`%XY`
  where `X` or `Y` isn't hex), truncated trailers (`%X` at EOL,
  bare `%` at EOL). Returns a fresh heap cstring; caller doesn't
  free (lifetime convention matches `lsp_path_to_uri`,
  `lsp_pos_extract_uri`).
- `_lsp_hex_digit(c)` — internal helper. Returns 0–15 for hex
  digit; -1 otherwise. Used by `lsp_uri_decode`.

### Changed — `docs/examples/cyim_glue.cyr`

- `_cyim_lsp_ex_goto_def(s)` cross-file branch — was
  `var dest_path = dest_uri + 7;`. Now wraps in
  `lsp_uri_decode(dest_uri + 7)`; surfaces a status message on
  decode failure (alloc only — malformed decodes literal-pass).
- `_cyim_lsp_on_ref_select(s, idx)` — same change for the refs
  quickfix on-select path.
- Header comment updated: `lsp_uri_decode` listed in the bundle
  helpers consumed.

### Tests

- `tests/lsp_position.tcyr` — 38 → 54 assertions (+16 across 13
  new test groups: passthrough, %20 → space, %2F → /, hex
  case-insensitivity, ASCII letters, UTF-8 multi-byte sequence,
  malformed `%XY`, malformed `%2X`, truncated `%X`, bare `%`,
  empty input, NULL input, mixed escapes + literals).
- `cyrius test` — 6 suites, **190 assertions PASS** (was 174 at
  1.2.0; +16 uri_decode cases).
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 0 warnings.
- `dist/cyim-lsp.cyr` regenerated, **2305 lines** (was 2228 at
  1.2.0; +77 lines = `_lsp_hex_digit` + `lsp_uri_decode` +
  comment block).

### Verification path (cyim 1.5.3+ pickup)

When cyim picks up this version via `[deps.cyim-lsp].tag = "1.2.1"`
and updates `src/plugins/lsp_glue.cyr` to call `lsp_uri_decode`,
the cross-file goto-def + refs quickfix flows handle paths like:

- `file:///home/user/projects/my%20stuff/main.cyr` (space)
- `file:///home/user/caf%C3%A9/menu.cyr` (UTF-8 'é')
- `file:///foo%2Fbar.cyr` (encoded slash)

Without the fix, the OS open() saw `my%20stuff` as a literal
directory name and returned `ENOENT`. With it, real path bytes
hit the kernel.

### Limitations (still deferred)

- **Reference previews** — labels show `filename:line:col` only;
  no source-line preview. cyim's `plugin_list_display` doesn't
  expose a preview pane (would be cyim 1.6+ work).
- **Cross-window navigation** — selecting a ref switches the
  active buffer's window. cyim-side multi-window navigation
  (e.g. open in split) is a future cyim ABI extension.

## [1.2.0] — 2026-05-07

**`:lsp-find-refs` / `gr` becomes a navigable quickfix picker.**

Closes the last deferred LSP UI gap. With cyim 1.5.0 shipping
`plugin_list_display`, the reference-count status-bar fallback
(in cyim-lsp 1.0.x and 1.1.x) is replaced by a real popup picker.
Pressing `gr` over a Cyrius symbol now: sends
`textDocument/references`, walks the response, builds
`filename:line:col` labels, and displays a bottom-anchored
quickfix list. j/k navigates, Enter loads + jumps the cursor to
the selected reference, Esc/q dismisses.

The cyim-lsp `[lib]` bundle source is **unchanged at 1.2.0** —
no protocol code, parser, or state-management updates. The dist
regenerates with a 1.2.0 banner. As with 1.1.0, the version bump
signals "consumers copying this glue get the quickfix activation
against cyim 1.5.0+; consumers copying earlier glue do not."

Minimum cyim version for the 1.2.0 reference glue: **cyim 1.5.0**.

### Changed — `docs/examples/cyim_glue.cyr`

- `_cyim_lsp_ex_find_refs(s)` — was the v1.1.0 status-bar count
  ("lsp: N references"). Now:
  1. Sends `textDocument/references` (unchanged).
  2. Walks the response array via `_cyim_lsp_parse_refs` (new),
     populating three parallel module-level vecs:
     `_cyim_lsp_refs_uris` (cstring), `_cyim_lsp_refs_lines` (i64),
     `_cyim_lsp_refs_chars` (i64).
  3. Builds a labels vec via `_cyim_lsp_label_for_ref` (new) —
     `filename:line:col` cstrings (1-indexed for display, last
     path segment of the URI).
  4. Calls `plugin_list_display(s, labels, count, &_cyim_lsp_on_ref_select)`.
  5. On Enter, the on_select callback looks up the (uri, line,
     char) at `idx`, calls `plugin_buf_load_file` (dedups against
     active buflist), materializes content, converts (line, char)
     → byte offset, and `buf_move`s the cursor.
- `n == 0` empty-result case still surfaces a status message
  (`"lsp: no references found"`) instead of an empty popup.

### Added — example helpers (no `[lib]` change)

- `_cyim_lsp_parse_refs(body, blen, uris, lines, chars)` — walks
  the response array using the bundle's `_lsp_diags_find` /
  `_lsp_diag_parse_int` byte-scan helpers (linked into the
  consumer's TU when the bundle is folded in). Returns the count.
- `_cyim_lsp_label_for_ref(uri, line, char)` — formats
  `filename:line:col` (1-indexed display).
- `_cyim_lsp_on_ref_select(s, idx)` — `plugin_list_display`
  callback that loads + jumps to the selected reference.
- Module-level globals `_cyim_lsp_refs_uris`, `_cyim_lsp_refs_lines`,
  `_cyim_lsp_refs_chars` — parallel payload vecs the on_select
  callback indexes by `idx`. Single active picker at a time
  (matches `plugin_list_display`'s single-list constraint); a
  second `:lsp-find-refs` call replaces them cleanly.

### Limitations (still deferred)

- **URL-encoded `file://` URIs** — same as 1.1.0. The dest-path
  is a direct byte-7 slice of the URI; files with spaces /
  non-ASCII in paths won't load. Future percent-decode pass.
- **Reference previews** — labels show `filename:line:col` only;
  no source-line preview. cyim's `plugin_list_display` doesn't
  expose a preview pane (would be cyim 1.6+ work). Could be
  added by appending a preview snippet to each label cstring,
  but truncation rules + line fetch from disk are non-trivial.
- **Cross-window navigation** — selecting a ref switches the
  active buffer's window. cyim-side multi-window navigation
  (e.g. open in split) is a future cyim ABI extension.

### Tests

- `cyrius test` — 174 assertions all PASS (unchanged from 1.0.3 /
  1.1.0; `[lib]` source unchanged across the 1.0–1.2 series).
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 0 warnings.
- `dist/cyim-lsp.cyr` regenerated, 2228 lines (banner-only delta
  vs. 1.1.0).

### Verification path (cyim 1.5.1+ pickup)

When cyim picks up this version via `[deps.cyim-lsp].tag = "1.2.0"`
and copies the updated reference glue, opening a `.cyr` file with
`cyrius-lsp` on PATH:

- `gr` over a symbol → `:lsp-find-refs` quickfix picker pops up
  at the bottom of the screen. j/k navigates, Enter jumps to the
  selected reference, Esc/q dismisses.
- `gd` (cross-file goto-def) continues to work as in 1.1.0 — the
  picker is a separate code path.
- `:lsp-restart` / `:lsp-status` continue to work unchanged.

## [1.1.0] — 2026-05-07

**Reference consumer-side glue activates cyim 1.4.2 ABIs.**

The cyim-lsp `[lib]` bundle source is **unchanged at 1.1.0** —
no protocol code, parser, or state-management updates. The
distfile is byte-different (regenerated banner says `Version: 1.1.0`)
but functionally identical to 1.0.3.

What changed: `docs/examples/cyim_glue.cyr` (the reference
consumer-side glue) now consumes cyim 1.4.2's two new ABI
surfaces — `plugin_register_normal_prefix_key` (gd / gr keymap
dispatch) and `plugin_buf_load_file` (cross-file goto-def). The
1.1.0 minor bump signals "consumers copying this glue get
gd/gr/cross-file activations against cyim 1.4.2+; consumers
copying cyim-lsp 1.0.x glue do not."

Minimum cyim version for the 1.1.0 reference glue: **cyim 1.4.2**.

### Changed — `docs/examples/cyim_glue.cyr`

- `_cyim_lsp_gd(s)` and `_cyim_lsp_gr(s)` — were ACT_NONE stubs
  at 1.0.x. Now delegate to `_cyim_lsp_ex_goto_def` and
  `_cyim_lsp_ex_find_refs` respectively, then return ACT_NONE
  (the prefix-dispatch pipeline expects an action_id; cursor
  jumps and status-bar updates happen as side effects of the
  delegate calls).
- `_cyim_lsp_ex_goto_def(s)` — the cross-file branch was
  `editor_set_status(s, "lsp: definition in another file
  (cross-file jump deferred)"); return 0;`. Now strips
  `file://` prefix from the destination URI, calls
  `plugin_buf_load_file(s, dest_path)`, materializes the
  loaded buffer's content via `_cyim_lsp_buf_to_flat`, converts
  `(line, character)` to a byte offset via
  `lsp_pos_lc_to_offset`, and `buf_move`s the new buffer's
  cursor. Same-file branch unchanged.
- `cyim_lsp_init()` — registers `(KEY_G, 'd', _cyim_lsp_gd)`
  and `(KEY_G, 'r', _cyim_lsp_gr)` via cyim 1.4.2's
  `plugin_register_normal_prefix_key`. cyim's built-in `gg`
  (`ACT_MOVE_FILE_START`) wins on conflict per ADR 0003 §3, so
  no collision risk.

### Limitations (deferred)

- **URL-encoded paths in `file://` URIs** (e.g. `file:///foo%20bar`)
  are not percent-decoded — the dest-path is a direct slice of
  the URI starting at byte 7. Files with spaces / non-ASCII in
  paths won't load correctly. Deferred to a future patch when
  the corner case surfaces.
- **`:lsp-find-refs` quickfix list** still surfaces only a
  count in the status bar. The popup-overlay ABI
  (`plugin_list_display`) lands in cyim 1.5.0; cyim-lsp 1.1.x
  or 1.2.0 will activate the quickfix UI.

### Added — none in `[lib]`

The bundle source is unchanged. `cyrius distlib` regenerated
the banner-versioned distfile (2228 lines, identical content
modulo the 4-line banner header).

### Tests

- `cyrius test` — 174 assertions all PASS (unchanged from 1.0.3 —
  the [lib] code didn't move).
- `cyrius fuzz` — 1 PASS.
- `cyrius lint` — 0 warnings.

### Verification path (cyim 1.4.3+)

When cyim 1.4.3 picks up this version via
`[deps.cyim-lsp].tag = "1.1.0"`, copies the updated reference
glue into `src/plugins/lsp_glue.cyr`, and the user opens a `.cyr`
file with cyrius-lsp on PATH:

- `gd` over a symbol jumps to its definition (same-file: cursor
  moves; cross-file: file loads + cursor jumps).
- `gr` shows reference count in status segment (quickfix list
  awaits cyim 1.5.0).
- `:lsp-goto-def` / `:lsp-find-refs` continue to work as in
  1.0.x — the prefix-keys are an additional surface, not a
  replacement.

## [1.0.3] — 2026-05-07

**Subprocess env passthrough — fixes broken `lsp_client_start_default()`.**

v1.0.0–v1.0.2 spawned cyrius-lsp with an empty environment
(`var envp[1]; store64(&envp, 0)`). The intent was a defensive
"don't leak env" posture; the cost was that `/usr/bin/env cyrius-lsp`
— the PATH-lookup invocation `lsp_client_start_default()` uses —
couldn't resolve cyrius-lsp because the child had no `PATH`. The
default start path silently failed in any real consumer environment.

Surfaced by [cyim's first end-to-end smoke harness](https://github.com/MacCracken/cyim/blob/main/tests/smcyr/lsp_fold.smcyr)
(part of cyim 1.4.1 — runs under `cyrius smoke`); existing tcyr
coverage missed this because `tests/subprocess.tcyr` mocks with
`/bin/cat` (absolute path, no PATH lookup).

### Fixed

- `_lsp_proc_exec(cmd, arg1, arg2)` in `src/subprocess.cyr` now
  populates `envp` from `/proc/self/environ` before calling
  `sys_execve`. The child inherits cyim's full environment —
  `PATH`, `HOME`, XDG, etc. `/usr/bin/env cyrius-lsp` now
  resolves correctly.
- New helper `_lsp_proc_envp_from_self()` — reads
  `/proc/self/environ` (64 KB cap), counts NUL-separated
  entries, allocates an `(nentries + 1) * 8` byte envp array
  with pointers into the buffer + NULL terminator.
- Fallback path: if `/proc/self/environ` read fails or alloc
  returns 0, falls back to empty envp (preserves the old behaviour
  for absolute-path commands like the `tests/subprocess.tcyr`
  `/bin/cat` mock).

### Security framing (corrects v1.0.0 audit)

[`docs/audit/2026-05-06-audit.md` § 5 "No command injection"](docs/audit/2026-05-06-audit.md)
classified empty-envp as "refused by design." That framing
conflated argv hygiene (the actual command-injection defense —
`sys_execve` with explicit argv, never `sys_system`) with envp
scope. envp scope provides no command-injection protection;
argv hygiene does, and v1.0.0+ already enforces it.

Per cyim ADR 0001's trust model (single-user, not a privilege
boundary), env passthrough is appropriate. v1.0.3's audit
amendment notes this. Argv hygiene unchanged: `lsp_proc_spawn`
still calls `sys_execve` with explicit argv `[cmd, arg1?, arg2?, NULL]`
built from trusted-config strings; no shell metachar interpretation.

### Tests

- `cyrius test` — 7 suites, **174 assertions PASS** (unchanged
  from v1.0.2; the change is environment-side, behaviour-neutral
  for the existing test set which uses absolute-path mocks).
- `cyrius fuzz` — 1 PASS · `cyrius lint` — 0 warnings.
- `dist/cyim-lsp.cyr` regenerated, 2228 lines (was 2163 at
  v1.0.2; +65 for `_lsp_proc_envp_from_self` + comment).

### Verified externally

- cyim 1.4.1's `tests/smcyr/lsp_fold.smcyr` exercises
  `lsp_client_start_default()` end-to-end against a real
  cyrius-lsp; passes after the env fix, failed before.

## [1.0.2] — 2026-05-07

**Bundle shape correction. Fixes the v1.0.0 misship where
`cyim_lsp_init()` and the six hook callbacks were listed as
frozen `[lib]` exports despite referencing consumer-side cyim
symbols that don't resolve in any compilation unit not built
atop cyim.**

The v1.0.0 freeze was never validated against its declared
consumer (cyim 1.4.0). The first attempt to fold cyim-lsp into
cyim's TU failed — three of seven `[lib]` modules
(`plugin_init.cyr`, `lsp_documents.cyr`, `lsp_position.cyr`)
contained unresolved cyim-side references (`editor_*`, `buf_get`,
`buf_len`, `plugin_register_*`, `DIAG_*`, `ACT_NONE`,
`diag_new`). cyim-lsp's own tests papered over this with stubs;
cyim's narrow tests can't.

v1.0.2 makes the bundle **genuinely self-contained** — every
symbol resolves against the bundle + cyrius stdlib, with zero
references to consumer-side editor symbols. Verified via grep
against the regenerated distfile.

### Removed (moved to consumer-side reference glue)

- `src/plugin_init.cyr` deleted from `[lib].modules` and from
  the source tree. The 11 functions it contained
  (`cyim_lsp_init`, `_cyim_lsp_post_save/post_change/status_segment/
  diagnostic_provider/gd/gr`, four `_cyim_lsp_ex_*`) live in
  `docs/examples/cyim_glue.cyr` as reference glue for
  consumers to copy into their own tree.
- `lsp_doc_did_change(s)`, `lsp_doc_did_save(s, path)`,
  `lsp_nav_goto_def(s)`, `lsp_nav_find_refs(s)`, and
  `_lsp_nav_request(s, ...)` removed from `lsp_documents.cyr`.
  These touched cyim's `editor_*` ABI and could never have
  resolved in a self-contained bundle. Replaced by pure-protocol
  senders (see Added below); the editor-orchestrating versions
  live in `docs/examples/cyim_glue.cyr`.

### Changed (renamed — underscore-prefix dropped on cross-module helpers)

- `_lsp_pos_offset_to_lc(b, off, line_out, char_out)` →
  `lsp_pos_offset_to_lc(content, content_len, off, line_out, char_out)`.
  Takes flat content pointer + length; consumer materializes
  buffer first.
- `_lsp_pos_lc_to_offset(b, line, character)` →
  `lsp_pos_lc_to_offset(content, content_len, line, character)`.
  Same parameterization.
- `_lsp_pos_extract_uri/_first_line/_first_character` →
  `lsp_pos_extract_uri/_first_line/_first_character` (rename only;
  body bytescan was already pure).
- `_lsp_path_to_uri(path)` → `lsp_path_to_uri(path)`.
- `_lsp_path_is_cyr(path)` → `lsp_path_is_cyr(path)`.
- `_lsp_buf_to_json_string(b)` → `lsp_content_to_json_string(content, content_len)`.
- `_lsp_doc_lazy_start()` → `lsp_doc_lazy_start()`.

### Added

- `lsp_doc_send_did_open(entry, content, content_len)` —
  pure-protocol didOpen sender. Bumps version + marks entry
  opened on success.
- `lsp_doc_send_did_change(entry, content, content_len)` —
  pure-protocol didChange sender. Falls through to
  `lsp_doc_send_did_open` if the entry hasn't been opened yet.
- `lsp_doc_send_did_save(uri)` — pure-protocol didSave sender.
- `lsp_nav_request_sync(uri, line, character, method, body_len_out)`
  — pure-protocol synchronous request sender. Caller passes
  pre-extracted position; consumer glue handles the cyim-side
  cursor → position conversion via `lsp_pos_offset_to_lc`.
- `lsp_streq(a, b)` — pure cstring equality (used by consumer
  glue for same-file URI comparison).
- `docs/examples/cyim_glue.cyr` — reference consumer-side glue
  for cyim. Demonstrates buffer materialization, hook
  registration, response handling.
- `docs/examples/README.md` — explains the consumer-side
  fold-in pattern and why glue is consumer-side, not bundled.

### Manifest

- `cyrius.cyml [lib].modules` now lists 7 modules (was 8 at
  v1.0.1): jsonrpc, subprocess, lsp_diags, lsp_client,
  lsp_state, lsp_position, lsp_documents.
- Inline comment updated to reflect the self-contained bundle
  invariant and pointer to `docs/examples/cyim_glue.cyr`.

### Documentation

- [`docs/adr/0001-api-freeze.md`](docs/adr/0001-api-freeze.md) —
  v1.0.2 amendment section explaining what was wrong with v1.0.0,
  what changed, and why this is a 1.0.2 (not 2.0.0). Includes
  process consequence: future API freezes must include a fold-in
  dry-run against a real consumer, not just internal tests.
- `CLAUDE.md` — Plugin shape diagram corrected (7 real modules,
  not the original 4-module placeholder); inlined volatile state
  removed (cyim 1.3.6, "6 hook types") and replaced with pointer
  to `state.md`.
- `docs/development/state.md` — full refresh: line counts, real
  module list, consumer status (cyim 1.4.0 fold-in unblocked),
  test counts.

### Tests

- `tests/lsp_position.tcyr` — stubs for `buf_get`/`buf_len`/
  `editor_*` removed; positions tested against flat byte arrays
  directly. 38 assertions PASS (unchanged from v1.0.1).
- `tests/lsp_documents.tcyr` — stubs removed; new coverage for
  `lsp_content_to_json_string`, `_lsp_nav_build_params`,
  `lsp_streq`. 48 assertions PASS (was 39 at v1.0.1).
- `cyrius test` — 7 suites, **174 assertions all PASS** (was
  171 at v1.0.1).
- `cyrius fuzz` — 1 PASS · `cyrius lint` — 0 warnings across
  all 9 src files.

### Verified

- `dist/cyim-lsp.cyr` (regenerated, 2163 lines) contains zero
  references to consumer-side cyim symbols. Verified by grep
  against the patterns `editor_*`, `buf_get`, `buf_len`,
  `plugin_register_*`, `\bDIAG_`, `\bACT_NONE\b`, `diag_new`.

## [1.0.1] — 2026-05-06

Audit-finding repairs from the v1.0.0 pre-freeze security pass
([`docs/audit/2026-05-06-audit.md`](docs/audit/2026-05-06-audit.md)).
All three findings are LOW / defense-in-depth — not exploitable
under the v1.0.0 consumer set, but contract-tightening landings
worth shipping promptly so any future consumer can rely on the
parser invariants.

### Security

- **F-1 — Content-Length integer overflow.** `jsonrpc_parse_frame`
  in `src/jsonrpc.cyr` now caps the parsed Content-Length at
  16 MB (matching `_lsp_recv_frame`'s buffer cap) and returns
  `-1` (malformed) if a server's header digits would push the
  accumulator past the cap. Closes the contract gap where a
  malicious server could send
  `Content-Length: 99999999999999999999\r\n\r\n…` and overflow
  `n` to a negative value.
- **F-2 — Diagnostic integer overflow.** `_lsp_diag_parse_int`
  in `src/lsp_diags.cyr` caps line / severity values at 100M
  (LSP coords are non-negative; 100M dwarfs any real file).
  Loop stops at the cap so further digits don't wrap `n`
  negative.
- **F-3 — String parser second-pass bound.** Mirror first
  pass's `if (rp >= blen) { return 0; }` guard at the top of
  `_lsp_diag_parse_string`'s second loop. Defense-in-depth:
  with stable input bytes the second pass walks the same
  validated path as the first, but the bound is now explicit
  — protects against any future buf mutation between passes.

### Tests

- `tests/jsonrpc.tcyr` 21 → 24 assertions (+3 for F-1: oversized
  Content-Length → -1, at-16-MB-cap incomplete, one-over-cap
  → -1).
- `tests/lsp_diags.tcyr` 43 → 47 assertions (+4 for F-2: 20-digit
  line value capped at 100M+1, severity unchanged, entry / tuple
  shape preserved).
- F-3 has no behavioural test — it's a structural defense
  exercising the existing 47 string-parser tests as the
  regression net. All pass.
- `cyrius test` 7 suites, **171 assertions all PASS** (was 164).
- `cyrius fuzz` 1 PASS · `cyrius lint` 0 warnings.

### Changed

- VERSION 1.0.0 → 1.0.1.
- `dist/cyim-lsp.cyr` regenerated from the patched sources.

## [1.0.0] — 2026-05-06

**Public API freeze.** cyim-lsp 1.0.0 freezes the public surface
per [ADR 0001](docs/adr/0001-api-freeze.md). cyim 1.4.0 picks up
this version's frozen contract; backwards-incompatible changes
wait for cyim-lsp 2.x.

The v0.x sequence took us from `cyrius init` scaffold (v0.1.0)
through end-to-end LSP behaviour:

- v0.2.0 — JSON-RPC framing (M1)
- v0.3.0 — subprocess lifecycle, initialize handshake (M2)
- v0.4.0 — document sync, didOpen / didChange / didSave (M3)
- v0.5.0 — diagnostic counts via status_segment (M4)
- v0.5.1 — inline diag highlighting via diagnostic_provider (M5)
- v1.0.0 — **navigation (M6) + closeout (M7) + freeze**

This entry consolidates v0.6.0 (navigation), v0.7.0 (closeout
verification), and the v1.0.0 freeze itself. All three were cut
in the same session; folding them into one release entry keeps
the ledger honest about what actually shipped to consumers.

### Frozen surface

ADR 0001 enumerates the v1.0.0 surface — entry point, hook
callbacks, ex-commands, struct layouts, severity values. Stable
across cyim-lsp 1.x. Additions allowed; breaking changes need
2.x.

### Added

- **`docs/adr/0001-api-freeze.md`** (310 lines) — formalises
  the public surface: every public function with signature,
  every struct layout, every ex-command name. Compatibility
  envelope (stable across 1.x; additions allowed; breaking
  changes need 2.x). Three alternatives considered + rejected
  (defer freeze, partial subset, no freeze).
- **`src/lsp_position.cyr`** (160 lines) — buffer position
  helpers + Location parser. `_lsp_pos_offset_to_lc` /
  `_lc_to_offset` round-trip cyim's byte offsets ↔ LSP's
  line+character. `_lsp_pos_extract_uri` /
  `_extract_first_line` / `_extract_first_character` bytescan
  the response body for the first Location's URI + range.start
  fields. Supports Location and Location[] response shapes
  (peeks first array element).
- **Synchronous request/response helper** (`_lsp_request_sync`
  in `src/lsp_client.cyr`). Sends a JSON-RPC request, polls
  the drain loop until a response with the matching id arrives
  or `max_iters` polling cycles elapse. Notifications
  (publishDiagnostics) keep flowing through
  `lsp_diags_handle_frame` during the wait.
- **Navigation handlers** (`lsp_nav_goto_def`,
  `lsp_nav_find_refs` in `src/lsp_documents.cyr`):
  - `goto_def` sends `textDocument/definition`, parses the
    Location response, jumps cursor for same-file results,
    prints status for cross-file results (cross-file jump
    deferred — needs cyim's `buf_load_file`-from-plugin-
    context ABI).
  - `find_refs` sends `textDocument/references`, counts
    results via bytescan, prints "lsp: N references" in
    status. Quickfix list integration deferred — needs cyim's
    list-display ABI.
- **Real `:lsp-restart` and `:lsp-status`** in
  `src/plugin_init.cyr` (v0.1.0 stubs replaced).
  `:lsp-restart` cleanly shuts down + respawns the server;
  `:lsp-status` prints `lsp: cyrius-lsp pid=N` or
  `lsp: (not attached)`.
- **New ex-commands**: `:lsp-goto-def`, `:lsp-find-refs`. Both
  registered in `cyim_lsp_init` alongside `:lsp-restart` /
  `:lsp-status`.
- **`tests/lsp_position.tcyr`** (140 lines, 38 assertions
  across 10 groups) — offset↔lc round-trip across multi-line
  buffers, lc-to-offset clamping, Location extract from single
  + array response shapes + null result.
- **First-party scaffold conformance.** cyim-lsp now matches
  cyim's full project shape: `CONTRIBUTING.md`, `SECURITY.md`,
  `CODE_OF_CONDUCT.md` at root; `docs/audit/` directory.
  Closes the gap between `cyrius init` scaffold output and the
  first-party documentation standard.
- **Version-anchoring.** `scripts/version-bump.sh` +
  auto-generated `src/version_str.cyr` mirror cyim's pattern.
  The standalone CLI banner reads from a generated var instead
  of a hardcoded literal, so `VERSION` is the single source of
  truth — no drift possible.
- **Security audit.**
  [`docs/audit/2026-05-06-audit.md`](docs/audit/2026-05-06-audit.md)
  — first-pass internal review + 2025-era LSP/JSON-parser CVE
  corpus survey. Result: 0 CRITICAL / 0 HIGH / 0 MEDIUM; 3 LOW
  (all defense-in-depth, all triaged for v1.0.1 — Content-
  Length overflow cap, diag-int overflow cap, second-pass
  string bound).

### Changed

- **`cyrius.cyml [lib].modules`** reorder: `lsp_diags.cyr`
  moved before `lsp_client.cyr` so `_lsp_response_handler` can
  reference `_lsp_diags_find` / `_lsp_diag_parse_int`. Added
  `lsp_position.cyr` between `lsp_state` and `lsp_documents`.
- **`src/main.cyr`** — added `include "src/lsp_diags.cyr"` so
  the standalone build chain matches the new dist concat order.
- VERSION 0.5.1 → 1.0.0. M6 navigation source landed in this
  cut; M7 closeout verification + the v1.0.0 freeze layered
  over it as documentation-only steps.

### Closeout verification (M7)

All checks per the cyim project's closeout convention passed:

1. **Full test + fuzz from clean** (`rm -rf build && cyrius
   deps && cyrius build`): 7 test suites all PASS (164
   assertions), `cyrius fuzz` 1 harness PASS, `cyrius lint` 0
   warnings.
2. **Dead-code audit**: 30 source-side functions DCE-stripped
   from the standalone build — ALL intentional public plugin
   ABI consumed only at fold-in into cyim. The floor below is
   the surface v1.0.0 freezes.
3. **Refactor pass**: nothing warranted consolidation. Eight
   library files (jsonrpc / subprocess / lsp_diags / lsp_client
   / lsp_state / lsp_position / lsp_documents / plugin_init),
   each tight and single-purpose.
4. **Code review** of `0.1.0..HEAD` (~2500 net inserted lines
   across 8 source files): no missed guards, off-by-ones,
   silently-ignored errors. The brace-depth walker bug at
   v0.5.1 was caught + fixed in-cycle.
5. **Cleanup sweep**: no stale comments, no orphaned files,
   no unused includes.
6. **Security re-scan**: no `sys_system` / `popen` / `setuid`
   / `setgid`. The two `exec*` hits are `_lsp_proc_exec` (our
   own subprocess fork+exec helper). All `sys_read` /
   `sys_write` sites in `subprocess.cyr` propagate return
   values to callers (correct pattern, not "unchecked"). The
   full audit at `docs/audit/2026-05-06-audit.md` extends this
   re-scan with the 2025 CVE corpus.
7. **Doc sync**: CHANGELOG / state.md / roadmap.md all current.
8. **Version verify**: VERSION 1.0.0, CHANGELOG header,
   intended git tag `1.0.0` all match.
9. **Full clean build**: passed.

### Dead-code floor (v1.0.0)

The standalone build (`cyrius build src/main.cyr`) DCE-strips
30 functions — all intentional public plugin ABI consumed only
when the distfile gets folded into cyim's compilation unit:

**Framing (`jsonrpc.cyr`)**: `_jr_append`, `_jr_itoa`,
`_jr_frame`, `jsonrpc_next_id`,
`jsonrpc_build_notification`, `jsonrpc_build_request`,
`jsonrpc_parse_frame`.

**Subprocess (`subprocess.cyr`)**: `_lsp_proc_exec`,
`lsp_proc_spawn`, `lsp_proc_send`, `lsp_proc_recv`,
`lsp_proc_close`, `lsp_proc_kill`, `lsp_proc_set_nonblock`,
`lsp_proc_recv_nb`.

**Diagnostics (`lsp_diags.cyr`)**: `lsp_diags_count`,
`lsp_diag_tuple_line`, `lsp_diag_tuple_severity`,
`lsp_diag_tuple_msg`, `lsp_diags_entry_count`,
`lsp_diags_entry_tuple`, `_lsp_diags_itoa_into`,
`_lsp_diags_emit_cat`, `lsp_diags_format_status`.

**Client (`lsp_client.cyr`)**: `lsp_client_proc`,
`_lsp_recv_frame`, `_lsp_send_all`, `_lsp_initialize`,
`_lsp_drain_frames`, `_lsp_request_sync`.

Future minors may add to this list (additions allowed);
breaking changes wait for v2.0.

### cyim 1.4.0 pickup

The cyim-side change is a 3-line cut:

```toml
# cyim/cyrius.cyml
[plugins.cyim-lsp]
git    = "https://github.com/MacCracken/cyim-lsp.git"
tag    = "1.0.0"
modules = ["dist/cyim-lsp.cyr"]
```

```cyrius
# cyim/src/main.cyr
include "lib/cyim-lsp.cyr"            # added
...
fn main() {
    alloc_init();
    args_init();
    plugin_init();
    trailing_ws_init();
    cyim_lsp_init();                  # added
    ...
}
```

Plus VERSION 1.3.7 → 1.4.0, CHANGELOG, state, roadmap.

### Out-of-scope at v1.0.0 (deferred to cyim-lsp 1.x)

- Cross-file definition jumps (needs cyim's
  `buf_load_file`-from-plugin ABI)
- `gd` / `gr` keymaps (needs cyim's plugin-prefix-keymap ABI)
- Reference quickfix list (needs cyim's list-display ABI)
- `\uXXXX` UTF-8 decoding in diag messages (`?` placeholder
  today)
- Multi-server orchestration (one cyrius-lsp per cyim process)
- Capability negotiation beyond the initialize handshake
  (server caps captured but not used to gate features)

All listed in ADR 0001's "Subject to expansion" envelope —
1.x patches add them without breaking the freeze.

### Tests

- `cyrius test` 7 suites, **164 assertions all PASS**:
  cyim-lsp.tcyr 2, jsonrpc.tcyr 21, subprocess.tcyr 15,
  lsp_documents.tcyr 39, lsp_diags.tcyr 43,
  lsp_position.tcyr 38 (new this cut), src/test.cyr 6.
- `cyrius fuzz` 1 PASS · `cyrius lint` 0 warnings.

### Binary / dist

- `dist/cyim-lsp.cyr` 2045 → 2547 lines (+502). Position
  helpers + sync request/response + navigation handlers + real
  restart/status/goto/refs ex-commands account for the delta.
  v0.7.0 closeout + v1.0.0 freeze + v1.0.0 conformance work
  are documentation-only and don't change the distfile.

## [0.5.1] — 2026-05-06

M5 — inline diag highlighting. v0.5.0's no-op
`_cyim_lsp_diagnostic_provider` is now a real consumer of
publishDiagnostics: extracts per-diag tuples
`{line, severity, message}` from the LSP body and pushes them
into cyim's render-side out_vec via cyim ADR 0004's
`diag_new()`. cyim's render layer paints them as inline
markers / gutter glyphs.

This completes the publishDiagnostics-to-render round-trip
that started at v0.5.0:

```
server: publishDiagnostics
  → _lsp_drain_frames                       (v0.5.0)
  → lsp_diags_handle_frame                  (v0.5.0: counts)
  → _lsp_diags_walk_array                   (v0.5.1: tuples)
  → entry +40 vec<{line, severity, message}>
  → _cyim_lsp_diagnostic_provider           (v0.5.1: pushes)
  → cyim's diag_new + out_vec               (cyim ADR 0004)
  → render-side inline paint
```

cyim 1.4.x picks up v0.5.1 for the second cyim-lsp pickup
(after the v0.5.0 status_segment cut shipped at cyim 1.4.0).

### Added

- **Brace-depth + string-aware array walker**
  (`_lsp_diags_walk_array` in `src/lsp_diags.cyr`). Iterates
  the `"diagnostics":[...]` array, calling
  `_lsp_diags_extract_one(body, blen, obj_start, obj_end, entry)`
  for each top-level diag object. Tracks JSON-string state so
  embedded `{` / `}` characters in messages don't fool the
  splitter; tracks escape state so `\"` doesn't end a string
  prematurely.
- **Per-diag extractor** (`_lsp_diags_extract_one`). Within a
  diag object's byte range, locates `"start":{` then `"line":N`
  for the line number (LSP 0-indexed → cyim 1-indexed via +1),
  `"severity":N` for severity (1-4), and `"message":"..."` for
  the human-readable message.
- **JSON string parser** (`_lsp_diag_parse_string`) — two-pass
  decoder that handles the standard escapes `\\ \" \/ \b \f
  \n \r \t` and emits `?` placeholders for `\uXXXX` (full
  UTF-8 escape decoding deferred to v0.5.x; modern LSP servers
  rarely emit `\u` for the BMP characters that fit in cyim's
  display).
- **Per-diag tuple storage** on lsp_diags entry +40
  (`vec<tuple_ptr>` of 24 B `{line, severity, msg_ptr}`
  records). Replaced atomically on each publishDiagnostics
  per LSP §3.7.4.
- **Public ABI** in `src/lsp_diags.cyr`:
  `lsp_diags_entry_count(entry)`, `lsp_diags_entry_tuple(entry, idx)`,
  `lsp_diag_tuple_line/severity/msg(t)`. Frozen for v0.5.x.
- **`tests/lsp_diags.tcyr`** extended: 5 new groups (15 new
  assertions; 43 total, was 28). Coverage: tuple extraction
  with nested ranges, JSON escape decoding in messages,
  brace-in-string corner case, empty array, replace
  semantics for tuple list.

### Changed

- **`src/plugin_init.cyr:_cyim_lsp_diagnostic_provider`** —
  was no-op; now walks the active buffer's URI's tuple list
  and pushes each diag into out_vec via `diag_new(line,
  cyim_severity, msg)`. LSP severity (1=error..4=hint)
  translated to cyim's `DIAG_*` constants (cyim ADR 0004:
  3=error..0=hint — higher is more severe in cyim's
  convention).
- `_lsp_diags_reset` clears entry +40 alongside the four
  severity counts (each publishDiagnostics replaces both).

### Tests

- `cyrius test` — 6 suites: cyim-lsp.tcyr 2, jsonrpc.tcyr 21,
  subprocess.tcyr 15, lsp_documents.tcyr 39, **lsp_diags.tcyr
  43** (+15 from v0.5.0's 28), src/test.cyr 5. Total 125
  assertions, all PASS.
- `cyrius fuzz` 1 PASS · `cyrius lint` 0 warnings.

### Notes

- **JSON parser refactor still deferred.** v0.5.1's bytescan +
  string-aware walker is robust enough for cyrius-lsp's actual
  output. If a future server emits non-canonical formatting
  (whitespace inside `"diagnostics":` array, etc.) refactor to
  json stdlib's `json_parse`. v0.5.1 doesn't preempt it.
- **`\u` escape rendering**. LSP messages with `\u00XX` codes
  render as `?` in v0.5.1. cyrius-lsp doesn't emit these for
  ASCII-range characters (which is everything cyim displays
  cleanly), so this is a real-world non-issue. Full
  UTF-8-aware `\u` decode lands when a server actually emits
  one.
- **Drain placement unchanged.** Still in
  `_cyim_lsp_status_segment` (one read sweep per render
  frame). Could move to `diagnostic_provider` in v0.5.x to
  remove the one-frame lag between publishDiagnostics arriving
  and inline paint refreshing; cost is reading earlier in the
  frame which may delay first paint. Current placement is fine
  for v0.5.1.
- **dist/cyim-lsp.cyr** grew 1737 → 2045 lines (+308). The
  walker, string parser, tuple storage, and the wired
  diagnostic_provider account for the delta.

## [0.5.0] — 2026-05-06

M4 — diagnostics. **cyim 1.4.0 pickup target.** First version
where cyim-lsp delivers user-visible value: open a `.cyr` file
in cyim, edit it with a syntax error, and the status line shows
"E:N W:M I:K H:L" reflecting cyrius-lsp's `publishDiagnostics`.

The diag-count rendering is delivered via the `status_segment`
hook (cyim ADR 0004 surface). Inline per-line highlighting via
the `diagnostic_provider` hook lands at v0.5.1 — needs per-line
extraction from the publishDiagnostics body, which is structurally
larger than v0.5.0's count-only bytescan.

### Added

- **`src/lsp_diags.cyr`** (220 lines) — per-URI diagnostic state.
  - `lsp_diags_handle_frame(body, body_len)` — recognises
    `textDocument/publishDiagnostics` notifications, extracts
    URI, counts severities by bytescan (`"severity":1` etc.).
    Replaces prior state for the same URI per LSP §3.7.4.
  - `lsp_diags_lookup(uri)` / `lsp_diags_count(entry, severity)`
    — O(N) URI lookup; severity counts read from a 48 B
    per-URI entry.
  - `lsp_diags_format_status(entry, out_buf, cap)` — renders
    "E:N W:M I:K H:L" omitting zero categories. Returns 0
    bytes when all four are zero (status line stays clean).
  - Bytescan helpers (`_lsp_diags_find`,
    `_lsp_diags_count_pattern`, `_lsp_diags_extract_uri`) —
    no json stdlib dependency for the hot path; LSP message
    structure is well-defined enough that bytescan is fast +
    correct against cyrius-lsp output.
- **`lsp_proc_set_nonblock(proc)`** in `src/subprocess.cyr` —
  fcntl-based `O_NONBLOCK` set on the read fd. Called at end of
  `_lsp_initialize` so subsequent reads can return without
  blocking.
- **`lsp_proc_recv_nb(proc, buf, max)`** in `src/subprocess.cyr` —
  non-blocking recv variant. Returns -2 on EAGAIN (no data
  ready), 0 on EOF, > 0 bytes read.
- **`_lsp_drain_frames(handler_fp)`** in `src/lsp_client.cyr` —
  reads bytes non-blocking, accumulates into a 16 KB scratch
  buffer, parses every complete LSP frame, dispatches each to
  `handler_fp(body_ptr, body_len)`. Stops when EAGAIN. Handles
  multi-frame batches in one call (server may send didOpen
  response + publishDiagnostics back-to-back).
- **`tests/lsp_diags.tcyr`** (180 lines, 28 assertions across
  11 groups). Coverage: bytescan severity counts (3-of-4 cases,
  empty buffer), URI extract success + failure, frame dispatch
  for publishDiagnostics + ignore for other methods, state
  REPLACES on subsequent publishDiagnostics for same URI,
  multi-URI independence, status_segment formatting (3 single-
  category cases + zero-count case + full E+W+I+H case).

### Changed

- **`src/lsp_client.cyr:_lsp_initialize`** — calls
  `lsp_proc_set_nonblock(_lsp_proc)` at the end so subsequent
  drain calls don't block. Handshake itself stays blocking
  (we need the response).
- **`src/plugin_init.cyr:_cyim_lsp_status_segment`** — was a
  no-op stub; now drains pending frames, looks up the active
  buffer's URI in lsp_diags' map, formats counts via
  `lsp_diags_format_status`. Returns the rendered cstring or
  0 (omit segment).
- **`cyrius.cyml [lib].modules`** order extended:
  `... lsp_state.cyr → lsp_documents.cyr → lsp_diags.cyr →
  plugin_init.cyr`. lsp_diags references lsp_client's frame
  drain helper but not the document-sync side (those touch
  cyim's plugin ABI), so it slots between lsp_documents and
  plugin_init.

### Tests

- `cyrius test` — 6 suites (was 5): cyim-lsp.tcyr 2,
  jsonrpc.tcyr 21, subprocess.tcyr 15, lsp_documents.tcyr 39,
  **lsp_diags.tcyr 28** (new), src/test.cyr 5. Total 110
  assertions, all PASS.
- `cyrius fuzz` 1 harness PASS.
- `cyrius lint` 0 warnings.

### Notes

- **Inline diag highlighting deferred to v0.5.1.** v0.5.0's
  `_cyim_lsp_diagnostic_provider` callback stays no-op; only
  status_segment shows diag info. Rendering per-line markers
  needs per-diag extraction (line / message / severity) from
  the publishDiagnostics body, which the v0.5.0 bytescan only
  counts.
- **Drain happens at status_segment time.** v0.5.0 drains in
  `_cyim_lsp_status_segment` since that's the one hook that's
  reliably called every render frame. v0.5.1 will move this
  to `diagnostic_provider` (which fires earlier in the same
  frame) once that hook does real work.
- **Bytescan is fragile against whitespace variations and
  string escapes within URIs.** cyrius-lsp's actual output
  uses the canonical message shape, so this works in practice.
  If a future server formats publishDiagnostics differently,
  refactor to use json stdlib's `json_parse` for the message
  body.
- **Frame buffer 16 KB.** Larger publishDiagnostics (huge
  files with many errors) may exceed this; v0.5.x can grow
  if real-world output bites.
- **dist/cyim-lsp.cyr** grew 1278 → 1737 lines (+459).

### cyim 1.4.0 readiness

cyim 1.4.0 picks up cyim-lsp v0.5.0 with these surface
guarantees:

1. `cyim_lsp_init()` registers six callbacks on cyim's plugin
   ABI (frozen at cyim ADR 0004); five do real work, one
   (diagnostic_provider) is no-op until v0.5.1.
2. Opening / editing / saving a `.cyr` file in cyim auto-spawns
   cyrius-lsp (via `/usr/bin/env cyrius-lsp` PATH lookup),
   sends didOpen + didChange / didSave, and surfaces server-
   pushed diagnostic counts in cyim's status row.
3. Plugin degrades cleanly if cyrius-lsp isn't on PATH —
   lazy-start fails silently and all subsequent hooks no-op.

cyim 1.4.0's pickup is a 2-line cyim-side change:
`[plugins.cyim-lsp]` block in `cyrius.cyml` + `include
"lib/cyim-lsp.cyr"` in `src/main.cyr` + `cyim_lsp_init()` call
in `main()` after `plugin_init()`.

## [0.4.0] — 2026-05-06

M3 — document sync. cyim-lsp now actually does its job: the
plugin hooks registered by `cyim_lsp_init()` route changes /
saves into the right LSP notifications. From the consumer's
perspective (cyim 1.4.0), editing a `.cyr` file in cyim and
saving will reach the cyrius-lsp server as
`textDocument/didOpen` → `textDocument/didChange` →
`textDocument/didSave` — the three notifications cyrius-lsp
needs to send `publishDiagnostics` back.

`post_change_hook` and `post_save_hook` are no-op stubs no
more.

### Added

- **`src/lsp_state.cyr`** (95 lines) — per-buffer document
  state: `{buf_ptr, version, opened, uri}` entries in a vec.
  Public: `lsp_state_init`, `lsp_state_lookup`,
  `lsp_state_create`, `lsp_state_bump_version`,
  `lsp_state_mark_opened`, `lsp_state_is_opened`,
  `lsp_state_version`, `lsp_state_uri`, `lsp_state_buf`,
  `lsp_state_count`. Linear vec scan for lookup (typical use
  is 1-10 buffers; hashmap pays off later).
- **`src/lsp_documents.cyr`** (300 lines) — high-level handlers:
  - `lsp_doc_did_change(s)` — filters non-`.cyr` files,
    lazy-starts cyrius-lsp on first call, sends `didOpen` if
    new buffer or `didChange` with bumped version + full-text
    payload.
  - `lsp_doc_did_save(s, path)` — same filter chain; sends
    `didOpen` if buffer was untouched-then-saved, then
    `didSave`.
  - JSON-string escape (`_lsp_jesc_byte`,
    `_lsp_buf_to_json_string`): the 7 short escapes (`\\`,
    `\"`, `\b`, `\f`, `\n`, `\r`, `\t`) plus `\u00XX` for
    other control bytes.
  - `_lsp_path_to_uri` — `/foo/bar.cyr` → `file:///foo/bar.cyr`.
    Assumes absolute paths (cyim normalises before storing).
  - `_lsp_path_is_cyr` — extension filter.
  - Three message-body builders for didOpen / didChange /
    didSave with hand-rolled JSON envelopes (no json stdlib
    dependency for outgoing messages — same approach as
    jsonrpc.cyr's v0.2.0 envelope).
- **`lsp_client_start_default()`** in `src/lsp_client.cyr` —
  spawns cyrius-lsp via `/usr/bin/env cyrius-lsp` for PATH
  lookup (sys_execve doesn't search PATH itself). lazy-start
  in `_lsp_doc_lazy_start` calls this.
- **`tests/lsp_documents.tcyr`** (130 lines, 39 assertions
  across 10 groups). Coverage: every short escape + `\u`
  escapes + printable passthrough + URI prepend + 7 .cyr
  filter cases + 4 itoa cases + exact-JSON shape verification
  for the three message-body builders + lsp_state vec
  lookup/create/bump-version. Stubs cyim plugin ABI symbols
  (`editor_buf`, `editor_file_path`, `buf_len`, `buf_get`)
  so the standalone build resolves; never invokes the
  handler functions that would call them.

### Changed

- **`cyrius.cyml [lib].modules`** order extended:
  `jsonrpc.cyr → subprocess.cyr → lsp_client.cyr →
  lsp_state.cyr → lsp_documents.cyr → plugin_init.cyr`. The
  two new files come after lsp_client (which they reference
  for `_lsp_send_all`, `lsp_client_running`,
  `lsp_client_start_default`) and before plugin_init (which
  references the doc handlers from `_cyim_lsp_post_save` and
  `_cyim_lsp_post_change`).
- **`src/plugin_init.cyr`** — `_cyim_lsp_post_save` now calls
  `lsp_doc_did_save(s, path)`; `_cyim_lsp_post_change` calls
  `lsp_doc_did_change(s)`. v0.1.0 stubs retired.
- **`src/lsp_client.cyr`** — `lsp_client_start(cmd_path)`
  factored into `_lsp_client_start_with(cmd, arg1, arg2)`;
  `lsp_client_start_default` added as the PATH-lookup entry
  used by lazy-start.

### Tests

- `cyrius test` — 5 suites (was 4): cyim-lsp.tcyr 2,
  jsonrpc.tcyr 21, subprocess.tcyr 15, **lsp_documents.tcyr 39**
  (new), src/test.cyr 3. Total 80 assertions, all PASS.
- `cyrius fuzz` 1 harness PASS unchanged.
- `cyrius lint` 0 warnings.

### Notes

- **Filter is `.cyr`-only.** Other extensions get silently
  skipped — the server never sees a notification for them.
  Multi-language is post-v1.0 per the cyim-lsp roadmap "Out
  of scope".
- **Full-text payload, not incremental.** `didChange` ships
  the entire buffer text on every keystroke that mutates.
  Incremental text-document-sync (`TextDocumentContentChangeEvent`
  with range) is a v0.4.x optimisation when perf surfaces it.
- **Auto-start on first `.cyr` interaction.** cyim doesn't
  need `:lsp-start` — opening a `.cyr` and editing it fires
  the spawn. If `cyrius-lsp` isn't on PATH, the spawn fails
  silently and subsequent hooks no-op (degrades cleanly).
- **Buffer-close detection deferred.** cyim's plugin ABI
  doesn't currently expose a buffer-removal hook, so
  `textDocument/didClose` never fires today. Documents stay
  "opened" from the server's perspective until cyim exits.
  ADR for the buffer-close hook lands in cyim alongside a
  concrete need (probably v1.4.x once cyim-lsp surfaces the
  resource-leak in real use).
- **dist/cyim-lsp.cyr** grew 759 → 1278 lines (+519). The
  two new files account for most of the delta; the
  hand-rolled JSON envelope builders are deliberately verbose
  (no json stdlib dependency for outgoing messages).

## [0.3.0] — 2026-05-06

M2 — subprocess lifecycle. Spawn cyrius-lsp (or any LSP server),
run the `initialize` handshake, send `initialized`, and tear down
cleanly via `shutdown` + `exit`. Verified end-to-end against the
real `cyrius-lsp` binary from the cyrius toolchain.

This is the first cyim-lsp version that actually talks to a
server. v0.2.0 shipped the framing primitives in isolation;
v0.3.0 wires them across the pipe boundary.

### Added

- **`src/subprocess.cyr`** (140 lines) — bidirectional-pipe
  primitives. `lsp_proc_spawn(cmd, arg1, arg2)` sets up two pipe
  pairs, forks, dup2's the child's halves to stdin/stdout, and
  execs. Returns a 32 B heap handle: `{pid, read_fd, write_fd,
  reserved}`. Companion API: `lsp_proc_send`, `lsp_proc_recv`,
  `lsp_proc_close` (idempotent — second close is a no-op),
  `lsp_proc_kill` (SIGTERM for v0.5.0+ `:lsp-restart`).
- **Real `lsp_client_start(cmd_path)` / `lsp_client_stop()`** in
  `src/lsp_client.cyr` (replaces v0.1.0 stubs). Start spawns the
  server, runs `initialize` request → response → `initialized`
  notification. Stop runs `shutdown` request → response → `exit`
  notification → `sys_waitpid`.
- **`_lsp_recv_frame`** (internal) — accumulating frame reader.
  Calls `lsp_proc_recv` in a loop, feeds each batch to
  `jsonrpc_parse_frame`, returns the buffer when a complete frame
  is parsed. 8 KB cap (handles initialize / shutdown responses;
  v0.4.0+ may grow for publishDiagnostics on large files).
- **`_lsp_send_all`** (internal) — handles short writes by
  looping until all bytes sent.
- **`lsp_client_describe()`** now renders `cyrius-lsp pid=<n>` or
  `(not attached)` based on actual state. Inline itoa mirrors
  cyim's trailing_ws status_segment pattern.
- **`tests/subprocess.tcyr`** (90 lines, 15 assertions across 8
  groups). Uses `/bin/cat` as a portable LSP-shaped mock — stdin
  → stdout pass-through. Tests: spawn returns valid handle, pid
  > 0, send/recv round-trip, multi-write multi-read, close reaps
  + marks pid -1, idempotent close, send/recv on closed proc
  returns -1, exec failure on bad cmd produces EOF on recv.

### Changed

- **`cyrius.cyml`** `[lib].modules` order: `jsonrpc.cyr →
  subprocess.cyr → lsp_client.cyr → plugin_init.cyr`. subprocess
  inserted between jsonrpc and lsp_client (lsp_client consumes
  subprocess primitives plus jsonrpc framing helpers).
- **`src/main.cyr`** standalone driver: smoke output now reads
  "cyim-lsp 0.3.0 (subprocess + framing)" and reports the
  current `lsp_client_describe()` output (which is `(not
  attached)` until something starts the client).

### Tests

- `cyrius test` — 4 suites (was 3): `tests/cyim-lsp.tcyr` 2,
  `tests/jsonrpc.tcyr` 21, **`tests/subprocess.tcyr` 15** (new),
  `src/test.cyr` 3. Total 41 assertions, all PASS.
- `cyrius fuzz` — 1 harness (jsonrpc parse_frame) PASS unchanged.
- `cyrius lint` — 0 warnings.
- **Real-server handshake verified locally** (not in CI suite):
  spawned `/home/macro/.cyrius/bin/cyrius-lsp`, completed
  initialize → initialized → shutdown → exit. Server logged
  `[cyrius-lsp] initialized` and `[cyrius-lsp] shutdown`
  cleanly. Not run in CI yet because cyrius-lsp isn't always
  on PATH there; v0.4.0+ adds a CI integration test that
  guards `cyrius-lsp` availability.

### Notes

- **Plugin behaviour is still no-op at v0.3.0.** The hooks
  registered by `cyim_lsp_init()` in `src/plugin_init.cyr` are
  the same v0.1.0 stubs — they don't yet call
  `lsp_client_start`. M3 / v0.4.0 wires the hooks: post_save →
  textDocument/didSave, post_change → textDocument/didChange,
  ex_command `:lsp-restart` → stop+start, etc.
- **Single-server design**. cyim-lsp v0.x supports one LSP
  subprocess per cyim process. Multi-server orchestration is
  post-v1.0 per the roadmap "Out of scope".
- **Frame size cap is 8 KB.** initialize / shutdown responses
  are well under this; publishDiagnostics on large files may
  exceed. Wrap-and-grow lands when the v0.5.0 diagnostic-pump
  surfaces it.
- **dist/cyim-lsp.cyr** grew 372 → 742 lines (v0.2.0 → v0.3.0).
  subprocess.cyr (~140) + lsp_client.cyr extensions (~230) account
  for the delta.

## [0.2.0] — 2026-05-06

M1 — JSON-RPC framing.

Replaces the v0.1.0 stub `jsonrpc.cyr` with a real implementation
of the four functions cyim-lsp needs to talk to a server:

- **`jsonrpc_build_notification(method, params)`** — builds a
  framed `Content-Length: <N>\r\n\r\n{...}` cstring containing
  `{"jsonrpc":"2.0","method":"<method>","params":<params>}`.
  `params` is a pre-serialized JSON value (object, array, or
  null) — keeps the API surface tight.
- **`jsonrpc_build_request(id, method, params)`** — same as
  notification with an `"id":<id>` field for response correlation.
- **`jsonrpc_parse_frame(buf, len, off_out, len_out)`** — strips
  the Content-Length header, returns body offset + length.
  Tri-state return: `1` (valid), `0` (incomplete — caller
  accumulates more bytes), `-1` (malformed — caller drops).
- **`jsonrpc_next_id()`** — auto-incrementing i64 message-id
  allocator. Notifications don't consume an id; only requests do.

The envelope is hand-rolled rather than going through json
stdlib's `json_build` because the JSON-RPC envelope shape is
fixed (3 keys for notification, 4 for request) and embedding
pre-serialized `params` keeps callers in control of the params
shape. v0.3.0 (subprocess + initialize handshake) and beyond
will use json stdlib for the more complex incoming-message
parsing where dynamic key extraction matters.

### Added

- **Real `src/jsonrpc.cyr` implementation** (~200 lines, replaces
  the v0.1.0 stub). Hand-rolled envelope construction; bounded
  buffer alloc with explicit cap calculation; `_jr_append` /
  `_jr_itoa` / `_jr_frame` internal helpers (underscore-prefixed,
  not part of the public ABI).
- **`tests/jsonrpc.tcyr`** (180 lines, 21 assertions across 13
  groups). Coverage: monotonic id allocator, build → parse
  round-trip with body-bytes verification, request id-field
  inclusion, three rejection paths (wrong prefix / non-digit
  length / empty length), incomplete-buffer states (header-only,
  body-truncated, < 16 bytes), zero-length body, notification
  doesn't consume an id.
- **`fuzz/jsonrpc.fcyr`** (random byte feeder). 5000 random
  buffers (length 0–256) through `jsonrpc_parse_frame`; asserts
  return code is one of {1, 0, -1} and that `body_off + body_len
  <= len` on success. Catches OOB reads, integer-overflow on
  adversarial digit runs, and crashes on malformed Content-Length-
  shaped bytes. PASS at v0.2.0.

### Changed

- **`src/jsonrpc.cyr`** — promoted from v0.1.0 stub
  (`jsonrpc_version()` only) to full M1 surface. The placeholder
  comment block in v0.1.0 said "full encoding lands at v0.2.0";
  this is that release.

### Notes

- **Subprocess + protocol handshake (M2 / v0.3.0) is the next
  bite.** v0.2.0 is testable in isolation — round-trip via
  `tests/jsonrpc.tcyr` proves the framing without needing a
  real cyrius-lsp running.
- **No new stdlib deps.** `cyrius.cyml` declared `json` and
  `process` at v0.1.0; v0.2.0's hand-rolled approach uses
  neither yet. They come into play at M2+ (process spawn) and
  M5 (publishDiagnostics parsing).
- **Plugin ABI surface unchanged.** v0.2.0 is internal-only;
  cyim doesn't see a behaviour difference. The plugin-init
  callbacks remain no-op stubs until M3 (didOpen / didChange /
  didSave) wires real protocol behavior.

## [0.1.0] — 2026-05-06

Initial scaffold release. Establishes the plugin's structure +
dist concatenation order so cyim 1.4.0 can land
`[plugins.cyim-lsp]` cleanly. All hook callbacks are no-op stubs
at this version; the real LSP behaviour (subprocess spawn,
JSON-RPC protocol roundtrip, diagnostic collection, definition /
references) lands at v0.2.0+.

Pinned against cyim's plugin ABI as frozen in cyim ADR 0004
(cyim 1.3.6).

### Added

- **`cyrius init cyim-lsp` scaffold.** Standard layout: `src/`,
  `tests/`, `docs/{adr,architecture,development,examples,guides}`,
  `lib/` (vendored stdlib), `build/`. Cyrius pin: 5.9.16.
- **`src/jsonrpc.cyr`** — placeholder for JSON-RPC 2.0 framing
  (Content-Length headers, message build/parse). v0.1.0 ships
  only `jsonrpc_version()` returning `"2.0"`; full encoding
  lands at v0.2.0.
- **`src/lsp_client.cyr`** — placeholder for LSP protocol
  handlers (initialize, didSave, didChange, publishDiagnostics).
  v0.1.0 ships only stubs (`lsp_client_running()`,
  `lsp_client_describe()`).
- **`src/plugin_init.cyr`** — `cyim_lsp_init()` registers no-op
  callbacks for cyim's six plugin hook types (post_save,
  post_change, status_segment, diagnostic_provider, ex_command
  for `:lsp-restart` / `:lsp-status`). normal_key bindings (gd,
  gr) are deferred to v0.2.0 pending cyim's plugin-prefix-keymap
  ABI.
- **`src/main.cyr`** — standalone CLI driver for ad-hoc smoke
  + JSON-RPC framing tests without needing cyim. Not bundled
  into the distfile.
- **`src/test.cyr`** — `cyrius test`-runnable smoke (3 assertions
  across 3 groups); covers `jsonrpc_version`, `lsp_client_running`,
  `lsp_client_describe`.
- **`cyrius.cyml`** with `[lib]` section pointing at the three
  plugin-side modules in dependency order: jsonrpc.cyr →
  lsp_client.cyr → plugin_init.cyr. `cyrius distlib` produces
  `dist/cyim-lsp.cyr` (164 lines) from this list.

### Notes

- **ABI surface targeted**: cyim 1.3.6 / ADR 0004's frozen
  surface. All six hook registration functions, callback
  signatures, and the 24 B diag record layout are stable across
  cyim 1.x.
- **No external repo deps**. The plugin consumes only cyrius
  stdlib (json, process, etc.) and cyim's plugin ABI at
  fold-in time.
- **First plugin in the sandhi pattern.** Follows the same
  shape vyakarana (cyim M2) and niyama (cyim 1.3.0) established;
  becomes the worked example for future cyim plugins.
