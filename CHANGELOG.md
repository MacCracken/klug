# Changelog

All notable changes to klug are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-12-24 (P(-1) hardening pass)

A full audit of klug, with its repairs. klug could still lose the log, or the newest part of it, on a box that had one;
a program could hide a kernel error from `klug -e`, or drive the terminal of whoever read the dump. Tests
**351 → 567**, plus a fuzz harness, a benchmark, and the agnos binary itself, which CI now runs. The binaries are
`build/klug` 94,064 → 98,488 B · `build/klug_agnos` 105,984 → 105,768 B. The toolchain is unchanged (cyrius 6.7.24).
The findings, one by one, are in [`docs/audit/2026-12-24-audit.md`](docs/audit/2026-12-24-audit.md).

### Security

- ⛔ **A local user could hide the next kernel error from `klug -e`** (Linux). The kernel cuts a `/dev/kmsg` record at 2,048
  bytes, and its newline can go with the rest: 510 bytes of non-ASCII text and one byte of ASCII after them are enough.
  klug then read the next record as the tail of that one. The drain puts the newline back.
- ⛔ **Control characters in the log reached the terminal** (the `syslog(2)` fallback, and agnos). Any user puts some there
  by crashing under a name of their choice, and on agnos everything a program prints on the console lands in the ring. Four
  bytes, `ESC ] 0 ;`, hide every line after them. They now come out as `\xNN`: on Linux by `/dev/kmsg`'s own rule, on agnos
  for control characters other than newline and tab, U+0080 to U+009F included. Other UTF-8 comes through.
  - ⚠ **So a dump of the agnos ring is no longer a byte-for-byte copy when the ring holds control characters.** Without
    any, it is.

### Fixed

- **`/dev/kmsg` that opens but is not the log.** Containers bind `/dev/null` over it, and klug printed nothing and exited 0.
  A directory there, or a failing first read, was exit 1. All of them now fall back on `syslog(2)`.
- **`klug | less` lost the newest records.** klug wrote while it read, so a pager on its first screen stopped the reading
  too, and the kernel overwrote what klug had not reached. It now reads up to 2 MB ahead. A log whose text is longer than
  that can still lose records behind a pager that waits, and klug says so.
  - ⚠ The price is memory: klug takes up to 2.5 MB where it took 0.5. In a memory cgroup with less than that left the
    kernel kills it. A box that refuses the memory outright still gets a klug that makes do with its 64 KB buffer.
- **A log that grows as fast as klug reads it never ended.** klug's own output fed back into the log is enough. A second
  descriptor marks where the log ended when klug started. klug reads 65,536 records past that, gives the log 8 more
  chances to go quiet, and then stops and says so.
- **A flooded box could get an empty dump, or one without its newest error, exit 0.** `/dev/kmsg` says "end of log" at a
  record that is still being written, with finished ones behind it. With four programs flooding a 128 KB ring, 14 of 60
  dumps were empty; `dmesg` does it too. klug asks again when it has read nothing yet or has not reached the end it
  marked, and ten times more in all, 1 ms apart, when it cannot tell.
  - ⚠ So a dump from `/dev/kmsg` takes about 10 ms longer. Beside a flood it can take a few tenths of a second more,
    because klug no longer stops at the first false end.
- **The note about a GAP came up without one**, when the kernel had overwritten the oldest record between the open and the
  first read. The dump has no hole then, and klug says nothing.
- **A non-blocking stdout cut the dump at 64 KB, exit 1.** node and ssh leave a shared terminal or pipe that way. klug waits
  for room, and so do its notes on stderr, for a second at most. ⚠ This reverses 0.2.0's "`-EAGAIN` is fatal".
- **The `syslog(2)` fallback**
  - lost the whole boot log, in silence, to about a dozen records of 900 newlines. It asks for 36 times the ring now, where
    it asked for twice, and says so when it gets less;
  - gave no log at all under `log_buf_len=1G`, because the length did not fit a C `int`;
  - wrote its notes before the dump, so a stderr whose reader had gone killed klug and an unread one held it, log in hand. The dump goes
    first unless stderr can take the notes at once;
  - did not say that `dmesg --clear` hides older records from it;
  - did not exist on aarch64, where `syslog(2)` has another number.
- **`klug --help` exited 0 when its text could not be written.**
- **The initial stack is read where the compiler parked it** (`_args_sp0`), and no longer by walking up from `rbp`. A loader
  that enters klug with `rbp` set made the walk read another program's argv, or crash. ⚠ This reverses 0.3.3's choice to
  find it without that stdlib-private name: if the name ever changes, klug stops compiling, where the walk went wrong at
  run time.
- **`-w`/`-e` on agnos**
  - took a program's `[E]xit  [W]rite` menu for an error. The tag is the kernel's four bytes, `[E] `, with the space;
  - left out the "no tagged line, so this filter means nothing" note as soon as a program printed `[I] ready`. Once a line
    has shown the kernel's uptime field, only tags behind that field count.
- **Advice that did not work.** `--help` and the README said to type `run /bin/klug > /f.txt` on agnos, which agnsh refuses.
  It is `klug > /f.txt`. They also said a console dump eats the boot log. It puts the log into the log again, which costs
  boot lines only when the escapes above make the copy longer than the ring.

### Added

- `fuzz/klug.fcyr`: 20,000 rounds of hostile logs (67 MB) through the lens, the escapes and the drain, checked byte for
  byte against a model written another way.
- `benches/klug.bcyr`: what a dump of a full 64 KB log costs, per source and filter.
- `tests/agnosrun.cyr`: runs `klug_agnos` on Linux, with the four agnos syscalls it makes answered through `ptrace`.
- `tests/nosyslog.cyr`: runs a program that dies if it calls `syslog(2)`, as a systemd service with a syscall filter does.

### Changed

- One reader for a line's tag (`klug_tag_level`) where there were three, one line loop where the last line had its own copy,
  and one write path for the dump, `--help` and stderr.
- **CI** formats, lints and fuzzes, runs the agnos binary, and its root Smoke step covers the repairs above that a runner
  can show. 0.3.3 fails it.
- `.gitignore` covers `/klug`, which a bare `cyrius build` leaves in the root.
- **The release workflow** can write only from the job that publishes, pins its third-party action to a commit, and
  publishes `SHA256SUMS`. A failed download of the installer now fails its step.

### Performance

A dump of a full 64 KB log into a writer that does nothing (`benches/klug.bcyr`), fastest of 71 runs of each version, taken
in turn on a machine that other work kept busy (load 31 to 38 on 16 CPUs):

| | 0.3.3 | 0.3.4 | |
|---|---:|---:|---|
| agnos ring, whole | 0.4 µs | 312 µs | every byte is now looked at for control characters; it was one `write` |
| agnos ring, `-w` | 103 µs | 129 µs | +25%, the same |
| agnos ring, `-e` | 108 µs | 94 µs | −13% |
| `/dev/kmsg`, `-w` | 124 µs | 89 µs | −28% |
| `/dev/kmsg`, `-e` | 122 µs | 88 µs | −28% |
| `syslog(2)`, `-w` | 120 µs | 120 µs | |

A whole run on Linux takes about 15 ms where it took 3, on a quiet box with a 128 KB ring: the 10 ms above, and the timer's
rounding.

### Verified

- `cyrius test` 567 passed, 0 failed, also with poisoned stack memory and with up to seven descriptors inherited;
  `cyrius fuzz` 20,000 rounds, also with `--poison`; `fmt`, `lint` and `vet` clean; `doc --check` nothing undocumented in
  `src/`; `deps --verify` 27 of 27. `cyrius audit` still exits 1 for its docs stage alone, which counts the test functions.
- Both binaries reproduce byte for byte from a clean copy of the tree.
- **Host**, as root on a real 7.3.9 kernel in a VM: CI's Smoke step passes in two images, one of them Ubuntu 26.04 set up as a
  GitHub runner is, at rings of 256 KB, 1 MB and 2 MB. 0.3.3 fails it. So does each of five bugs planted in what only
  this step can see.
- **What the repairs are for**, on the same kernel: a pager that pauses while 90,000 records come in (all 130,415 dumped);
  floods, klug's own output fed back, sockets of each kind, `syslog(2)` forbidden, `/dev/null` for `/dev/kmsg`.
- **agnos** 1.58.2, booted in QEMU: four dumps of the ring, as many of 0.3.3 beside them, exactly what a model of the escapes
  makes of those; `-w`, `-e`, pipes, `--help` and a bad flag. CI's agnos Smoke step passes too.
- **aarch64** under `qemu-aarch64`: the same bytes as x86_64, whole and filtered, from `/dev/kmsg` in every run and from
  `syslog(2)` in every run where the emulator let the big read through. It refuses about four in ten of those, by a bug of
  its own (see the audit), and klug then dumps the newest 64 KB and says so.
- The repairs were reviewed three times by readers who had not written them, and the last change and these documents once
  more. What they found is in the audit.
- **Not run:** agnos on real hardware, aarch64 hardware, other kernel versions, and the two workflows on GitHub itself.

## [0.3.3] - 2026-12-24 (cyrius 6.7.24)

Toolchain **6.7.18 → 6.7.24** with a vendored-`lib/` re-sync. klug's own code did not change: `src/` differs only in
comments, and both binaries are byte-identical with and without that edit. Its behaviour did not change either. Tests
**347 → 351**. The binaries shrank, `build/klug` 165,896 → 94,064 B · `build/klug_agnos` 182,232 → 105,984 B, and both
reproduce byte-for-byte from a pristine copy of the tree.

### Changed

- **Toolchain `6.7.18` → `6.7.24`**, the pin agnos 1.58.2 is on.
  - **The size.** Zeroed globals left the file at 6.7.20, so klug's 64 KB buffer is `.bss` now and no longer 64 KB of
    zeros on disk. The rest is a better code generator: klug's own fns went from 2,704 to 1,835 instructions on agnos,
    and from 3,264 to 2,239 on Linux.
  - **That makes klug rely on the agnos loader clearing `.bss`.** It does: both loaders in agnos's `kernel/core/elf.cyr`
    zero each page before copying file bytes into it (read at agnos 1.58.2).
  - **`args_init` reads the initial stack on Linux too** (6.7.21), so upstream has closed the `/proc` dependency 0.3.1
    worked around. klug still reads the stack itself first, in place: `args_init` copies argv into a new mapping, which
    a box short of address space can refuse. The comments, the README and `ci.yml` said `args_init` reads `/proc`, and
    now say what it does.
- **Vendored `lib/` re-synced: 25 → 27 files.** All 27 byte-match the 6.7.24 snapshot, and `cyrius deps --locked` and
  `--verify` are clean. 23 changed; `args_agnos` and `fnptr` did not. `alloc_scope.cyr` and `mmap.cyr` are new, pulled in
  by `alloc` and `args`. What klug reaches:
  - `string`: `strlen` and `streq` were rewritten to compare a word at a time, and `println` sends its text and newline in
    one write where it made two. `klug --help` prints the same bytes.
  - `syscalls_*`: no number moved on x86_64 Linux or agnos (agnos gained 112 to 116), and the wrappers klug calls are
    unchanged there.
- **⚠ Moving the pin now takes `cyrius deps`, not `cyrius lib sync`.** `lib sync` and `cyrius update` refuse once the pin
  has moved, because `lib/poison.cyr` is outside the closure they copy, and they change nothing. `cyrius deps`, or any
  `cyrius build`, syncs all 27. `.gitignore`'s note says so.

### Fixed

- **Three test assertions that the new `args_init` broke.** They took away every file descriptor to make `args_init` fail,
  and it no longer needs one. The harness now zeroes `_args_sp0` first, upstream's documented way to drive the `/proc`
  read, so the failure is real again and `/proc` is still an independent check on klug's stack walk. New row: the walk
  lands exactly where the compiler parked the stack.

### Verified

- **`build/klug_agnos` was executed**, on Linux under `ptrace`, with the four agnos syscalls klug uses emulated and every
  caller-saved register trashed after each one. Over 1,143 combinations of log, flags and write
  behaviour (full, 4,080 B short writes with backpressure, failing, stalled, a failed `klug#36`) it matches the 0.3.2
  binary in stdout, stderr, exit code and syscalls, apart from `--help`'s write count. A one-line mutant fails the run.
  - This replaces the instruction-by-instruction comparison of earlier bumps, which the new code generator made useless.
- **On the real kernel**, 7.3.9 in KVM as root: `ci.yml`'s Smoke step passes verbatim, and the 0.3.1 binary fails it.
  Full, `-w` and `-e` match 0.3.2's byte for byte from `/dev/kmsg` (146,817 B) and from `syslog(2)` (145,943 B).
- **Healthy, and with `/proc`, the heap, the file descriptors, or `/dev` and `/proc` together taken away:** 43 runs over a
  fake log match 0.3.2 in stdout, stderr and exit code.
- `cyrius audit`: fmt, lint and tests are clean. It still exits 1 on the docs stage, over the same 71 test fns.
- The 6.7.19–6.7.24 upgrade notes were searched for what klug uses, not read one by one. The runs above are what clear
  the rest.
- **Not run:** `build/klug_agnos` on agnos itself.

## [0.3.2] - 2026-11-01 (klug reads the log with no /dev, no /proc, no heap and no free fd)

klug now goes without a log only when the kernel itself refuses it. Two gaps closed: a box short of memory killed klug
before it read anything, and a missing `/dev/kmsg` was exit 1 with no log. Tests **267 → 347**. The binaries are `build/klug`
165,560 → 165,896 B · `build/klug_agnos` 182,320 → 182,232 B, and both reproduce byte-for-byte from a pristine copy of
the tracked tree. The toolchain is unchanged (cyrius 6.7.18).

### Fixed

- ⛔ **With no heap, klug exited 1 before reading a byte, with no log.** `lib/alloc.cyr`'s `alloc_init` EXITS when its
  first `mmap` fails; it does not return 0. `args_init` allocates, so under `ulimit -v 8000` both `klug -e` and
  `klug --help` printed `alloc_init: mmap failed` and stopped.
  - ⚠ **0.3.1's changelog and README said this case was handled. It was not.** Its `ENOMEM` row tested a value that
    `args_init` does not get to return when the heap cannot start, and no test ran the case.
  - **Fix: on Linux the initial stack now comes FIRST**, not second, so klug has its flags without touching the heap,
    an fd or `/proc`. `lib/args.cyr` is now the fallback, reached only when the stack does not check out. That is the
    order upstream's own proposal uses. A run makes no allocation at all.
  - That step can still exit, but only after the stack failed too, which a compiler layout change would take, and
    `test_init_stack_is_the_kernels` goes red at that pin bump.
  - The frame walk now runs on every launch, so it gained `KLUG_FRAME_SPAN`: a wild `rbp` is not chased.

### Added

- **`syslog(2)`, when `/dev/kmsg` cannot be opened.** Through 0.3.1 that was exit 1 with no log, which a chroot or a
  minimal container with no `/dev` would hit even as root. `syslog(2)` is a syscall, so it needs no `/dev`, no `/proc`
  and no free fd, only the privilege `/dev/kmsg` itself takes. `klug_syslog_dump`:
  - **dumps the whole log.** It sizes a mapping at twice `SYSLOG_ACTION_SIZE_BUFFER`, because the text outgrows the
    ring it came from: every record gains a `<pri>[time] ` prefix. It uses a raw `mmap`, never `alloc`, which would
    hit the same exit as above.
  - **degrades, never stops.** A refused mapping reads into the static 64 KB buffer, and `READ_ALL` keeps the newest,
    so that is what comes out, and stderr says so. A failed size call costs only the mapping.
  - **says what it is.** The output is the kernel's `<pri>[time] msg` text, unreformatted, so stderr names the source.
  - **filters.** A new lens, `KLUG_SRC_SYSLOG`, reads the same priority off the `<pri>` that opens every line.
    `klug_pri_lens` is the slicing `/dev/kmsg` already used.
- **CI smoke rows.** `ulimit -v 8000` with and without root; `/dev` and `/proc` both covered, where the dump must name
  `syslog(2)`, be over 64 KB and filter correctly; and `ulimit -n 3` as root, which reaches `syslog(2)` with `/dev`
  still there.
- **16 tests, 80 assertions:** the lens (priorities, facilities, 13 ways of not being a record, per-source), the dump
  (a log that fits, a log bigger than the buffer, a refused mapping, a failed size call, a refusal, an empty log, a
  failed write) and the real fd-less and stack-first paths. **Mutation-checked**: 45 of 46 mutants redden at least one
  row. The 46th removes `len < 3`, which is equivalent: every short input already returns -1 through the loop.

### Changed

- `klug --help` on Linux gains one line, naming the `syslog(2)` fallback.
- `klug_args_recover` became `klug_args_pick`, which owns all three steps.
- The unavailable message says that both sources failed. It still reads `kernel log unavailable`.

### Verified

- **On the real kernel.** The host's own 7.2.11 kernel booted in KVM from an initramfs, as root, with no sudo on the
  host and nothing reaching its log. `ci.yml`'s Smoke step ran **verbatim** there against a real `/dev/kmsg` and a real
  `syslog(2)`, and passed. The 0.3.1 binary fails the same run, at `alloc_init: mmap failed`.
- **The two sources agree.** On that kernel, with `/dev/kmsg`'s `\xNN` escapes undone and its ` KEY=VAL` lines dropped,
  the `syslog(2)` dump is identical to the `/dev/kmsg` dump, 1,010 messages of 1,010, in order. It opens at the kernel's
  first boot line, and at 137,903 B it is the whole log, not the newest 64 KB.
- **Everything gone at once** (no `/dev`, no `/proc`, no heap, no fd): `klug -e` prints the errors and exits 0.
- **A mapping refused for real** (`ulimit -v 1100`): 65,450 B of the newest log, the note on stderr, exit 0.
- **Refused for real** (uid 1000, `dmesg_restrict=1`): exit 1, nothing on stdout, and the message.
- **A healthy run:** full, `-w`, `-e`, `-e --warn` and `--bogus` are byte-identical to 0.3.1's.
- **agnos:** the ring lens's path is unchanged in behaviour. The compiled code moved where the lens entry points now
  test `src != KLUG_SRC_RING` and where the `/dev/kmsg` tail became `klug_pri_lens`. The new `<pri>` parser is compiled
  there but never reached, and `klug_args_open` is `args_init` there.
- **aarch64** (not shipped) still compiles. `klug_frame` and `klug_sys_syslog` decline there, so it takes the fallbacks.
- `cyrius audit`: fmt and lint are clean, and every undocumented fn is a test fn, so it still exits 1 on the docs stage.
- **Reference coverage** is 23/31 (74%). The three fns new to the unreferenced list are `klug_sys_syslog`, which the VM
  run executes, and `klug_pri_lens` / `klug_record_level`, which the tests reach through the lens.
- **Not run:** `build/klug_agnos` on agnos. It was built, not booted.

## [0.3.1] - 2026-11-01 (cyrius 6.7.18; klug runs with no /proc, and its flags still work)

Toolchain **6.7.9 → 6.7.18** with a vendored-`lib/` re-sync, then a fix for the one real bug the bump turned up. Tests
**212 → 267**. Both shipped binaries changed (`build/klug` 161,328 → 165,560 B · `build/klug_agnos` 177,960 → 182,320
B). The toolchain alone accounts for 161,344 / 178,104 B (the 0.3.0 source rebuilt at 6.7.18), so klug's own change is
+4,216 B on each: `.text` grew 1,464 / 992 B and crossed a page, which moved the data segment 4,096 B. Both binaries
reproduce byte-for-byte from a pristine copy of the tracked tree.

### Fixed

- ⛔ **On Linux with no readable `/proc/self/cmdline`, klug lost its whole command line and said nothing.**
  `lib/args.cyr` reads argv only from there, so with no `/proc` (a chroot, a minimal container), no free fd or no heap,
  `argc()` is 0. `klug -e` then printed the whole 109,222 B log instead of its 37 B of errors, `klug --bogus` dumped it
  instead of exiting 2, and `klug --help` dumped it instead of helping, all with exit 0. That broke `main.cyr`'s rule
  that flags are rejected, never ignored. It was not a 6.7.18 regression (0.3.0 does the same), and agnos was never
  affected, because it reads the initial stack.
  - **Fix: `klug_args_open` always leaves klug running.** A kernel log reader is what you reach for when the box is
    already sick, so klug never refuses to run. It works down three steps:
    1. `lib/args.cyr`: the normal path, and the only one agnos uses.
    2. The initial stack, where the kernel puts argv whether or not `/proc` exists. The flags work exactly as usual,
       so nothing needs saying. `klug_stack_argc` checks the shape first: pointers above `sp`, and the NULL at exactly
       `argv[argc]`.
    3. Neither: the whole log, which holds everything a filter would have shown, and a note on stderr that the flags
       were not applied. The exit code stays the dump's own.
  - `klug_args_lost` also treats a successful read with no arguments as lost, because Linux always gives a program
    `argv[0]`. An empty `/proc/self/cmdline` printed the whole log too.
  - Step 2 runs only after step 1 failed, so a healthy run never walks the stack.
  - Linux gets no entry park from the compiler (agnos and macOS do), so `klug_init_sp` finds the stack by climbing the
    frame chain: top-level code never moves `rsp`, and the kernel starts a process with `rbp` = 0. That leans on the
    compiler's layout, so `test_init_stack_is_the_kernels` pins it against this process's real argv and goes red at any
    pin bump that changes it. At runtime a changed layout lands on step 3.
  - **One case still exits 1: `/dev/kmsg` itself cannot be opened**, as in a chroot with no `/dev`. The flags and
    `--help` work there, but klug has no log to read, and says so.
  - ⚠ **Correction, made at 0.3.2:** "no heap" above is wrong. `alloc_init` exits on a failed `mmap`, so in that case
    0.3.1 exits 1 with no log. See 0.3.2 for the fix.

### Changed

- **Toolchain `6.7.9` → `6.7.18`.**
  - **Vendored `lib/` re-synced.** `cyrius lib sync` copied **24/24** declared-closure files, and `cyrius update` found
    nothing further. All 25 tracked files, `poison.cyr` included, byte-match the 6.7.18 snapshot, and
    `cyrius deps --locked` and `--verify` are clean. klug has no `[deps.*]` entries, so the stdlib is its only
    dependency. 19 files changed:
    - `args`: `args_init` reads to EOF instead of doing one 2 MiB read, and returns the bytes read or a negative errno
      (it returned 0 on failure). `klug_args_open` is built on that result. See *Fixed*.
    - `syscalls_x86_64_agnos`: the `SYS_*` table only gained numbers (109, 110, 111). None moved, and `SYS_KLUG` is
      still 36. The socket-fd check was rewritten, which klug does not reach: it writes through
      `syscall(SYS_WRITE, ..)`.
    - `syscalls_linux_common`, `syscalls_x86_64_linux`: `SYS_POLL` named, `epoll_event_*` accessors added.
    - `io`, `vec`, `result`: 307 / 25 / 4 changed code lines. klug reaches none of them; `println`, `strlen` and
      `streq` live in `string`, which did not change.
    - `alloc`, `args_agnos`, `fmt`, `fnptr`, `syscalls`: comments only.
    - `alloc_cx`, `alloc_windows`, `args_macos`, `args_win`, `syscalls_aarch64_linux`, `syscalls_macos`,
      `syscalls_windows`: targets klug does not ship.
  - **The 6.7.10–6.7.18 upgrade notes.** These run to 1,582 entries in `ecosystem-migration.md`. They were triaged
    against klug's language surface (plain `var` / `fn` / `while` / `if`, `load8`, `syscall`, `fncall2` / `fncall3`, one
    enum, one global array), not read one by one, and the machine-code comparison under *Verified* is what clears the
    rest. Checked by name:
    - 6.7.12, `args_init`'s new return: see *Fixed*.
    - 6.7.12, `cyrius tests` removed: CI does not run it.
    - 6.7.14, read and write loops that treat 0 as done: Windows only.
    - 6.7.14, a global whose initializer folds to a constant no longer re-runs at startup: see *Verified*.
    - 6.7.15, raw syscall numbers warn: klug spells them `SYS_*`, and the build is warning-free.
    - 6.7.17, a statement that is only a value builtin is refused: the build is clean.
  - **`cyrius audit` still exits 1**, on the docs stage. Every undocumented fn is a test fn (55, up from 44 with the new
    tests); `src/` has none. fmt, lint and tests are clean, with no new lint warnings.
- **CI smoke: klug must run with no `/proc`.** CI covers `/proc` in a private mount namespace and asserts that `-w`,
  `-e`, `--help` and `--bogus` behave exactly as they do with it, against the real `/dev/kmsg`. `ulimit -n 3` checks the
  same failure with no root.

### Added

- **13 tests, 55 assertions** for the command line:
  - fake initial stacks: the kernel's shape, and everything that is not one (wrong argc, a pointer at or below `sp`, no
    stack, past the bound);
  - fake frame chains: the outermost frame, chains that loop or run down the stack, past the bound;
  - `klug_args_lost`'s table: ENOENT, EACCES, EMFILE, ENOMEM, an empty command line, and the two healthy shapes;
  - step 2 reads the flags, and step 3 returns without trusting a bad stack;
  - **this process's own stack**: the frame walk lands on the kernel's argc, and every argv matches `/proc`'s;
  - **`args_init` really failing**: `RLIMIT_NOFILE` drops to 0 in-process, `args_init` returns -EMFILE, and the command
    line comes off the stack;
  - a healthy run stays on `lib/args.cyr`.

  **Mutation-checked**: 21 of 22 mutants redden at least one row. The 22nd turns `up <= f` into `up < f`, which is
  equivalent: a frame that saved itself stops at the hop bound with the same answer. The first pass left three real
  gaps, each closed with a row of its own: a fallback that never fires, a chain running down the stack to a clean end,
  and `klug_frame` returning a frame that is already gone.

### Verified

- **Tests:** 267 passed. **Coverage:** 19/24 (66% → 79%). The five unreferenced fns are the same I/O shell as 0.2.1's.
- **The fix, in real binaries with `/proc` covered** (private namespace, fake `/dev/kmsg`):
  - `-e` 37 B, `-w` 94 B, `--help` 535 B and `--bogus` exit 2, all as with `/proc`;
  - step 3, with the stack reader forced to fail: the whole log intact, the note on stderr, exit 0;
  - an empty `cmdline`: `-e` 37 B and `--help` 535 B, where 6.7.9 printed the whole log;
  - 5,000 flags, past `KLUG_ARGV_MAX`: step 3, exit 0.
- **The CI row itself:** run verbatim from `ci.yml` under a `sudo` shim, it passes on this build and fails on the 6.7.9
  build, in both its `ulimit` and its namespace half.
- **A healthy run:** full, `-w`, `-e`, `-e --warn`, `--help` and `--bogus` are byte-identical to the 6.7.9 build's.
- **The fix on agnos:** the normalised comparison below, against the 0.3.0 source at 6.7.18. All but two of its 2,887
  instructions match; those two are `jmp` distances over the new fns. `main`'s three calls now go through
  `klug_args_open` / `klug_argc` / `klug_argv`, which on agnos do what `args_init` / `argc` / `argv` did.
- **The toolchain step alone: klug's machine code, 6.7.9 against 6.7.18, both from the 0.3.0 source.** Normalised
  disassembly of klug's own fns, aligned instruction by instruction, every difference accounted for. As a control, one
  changed constant came out as exactly one changed instruction.
  - agnos: all 2,325 instructions of klug's own code are identical.
  - Linux: one real change. `O_RDONLY | O_NONBLOCK` now folds to `0x800` at compile time, which shortens `klug_dump` by
    7 B and so shortens two tail-call `jmp`s by the same 7 B.
  - Both: the rest is startup stores. New enum values went in, and 28 / 29 `= 0` stores went out. Those stores pointed
    into the file-backed part of the data segment, so nothing now depends on the agnos loader clearing `.bss`.
  - This does not cover stdlib code, which is what the `lib/` review above is for.
- **The real read path:** the namespace runs above use a fake `/dev/kmsg`, where a 109,222 B log comes out whole. This
  has the limit 0.3.0 described.
- **Reproducibility:** a build from the tracked files alone matches on both sha256s and adds only the gitignored
  `cyrius.lock`.
- **CI's unprivileged smoke contract:** `--help`, `--bogus` and the refused-open case match the 6.7.9 build exactly.
- **0.3.0's open item is closed:** CI and Release passed on `07fcb0e`, so the root smoke row has run against a real
  `/dev/kmsg` at 6.7.9.
- **Not run:** CI's root smoke rows at 6.7.18, including the new one, against a real `/dev/kmsg`. They run when this is
  pushed. `build/klug_agnos` was built, not booted.

### Upstream (cyrius) — found during the bump, not klug's to fix

- `cyrius lib sync --dry-run` prints file names at this pin, which clears 0.3.0's entry.
- `cyrius lib sync` (24 files) and the build's dependency resolver (25: + `poison.cyr`) still disagree at 6.7.18.
- The `/proc` dependency under *Fixed* is open upstream as
  `docs/development/issues/2026-10-31-cyrius-linux-argv-needs-proc.md`, with no release placed. Its proposed fix is to
  park `rsp` at entry on Linux, as agnos and macOS do. `klug_init_sp` can go when that lands.

## [0.3.0] - 2026-11-01 (cyrius 6.7.9)

Toolchain **6.6.20 → 6.7.9** with a vendored-`lib/` re-sync. klug's own source did not change, and neither did its
behaviour: tests stay at **212**, and the dump's output is byte-identical to the 6.6.20 build's (see *Verified*). Both
shipped binaries are new, but neither file size moved (`build/klug` 161,328 B · `build/klug_agnos` 177,960 B): `.text`
grew 224 / 320 B into the page-alignment gap before the data segment, so an unchanged size here says nothing about
whether a binary was rebuilt. Both binaries reproduce byte-for-byte from a pristine copy of the tracked tree.

### Changed

- **Toolchain `6.6.20` → `6.7.9`.**
  - **Vendored `lib/` re-synced.** `cyrius lib sync` copied **24/24** declared-closure files. All 25 tracked files,
    `poison.cyr` included, byte-match the 6.7.9 snapshot. 14 changed:
    - `alloc`, `alloc_agnos`, `atomic`, `fmt`, `io`, `syscalls` and `vec`: comments only.
    - `fnptr`: `fncall8`'s x86_64 stack order (6.7.6) and new `CYRIUS_TARGET_CX` arms. klug calls only `fncall2` /
      `fncall3`, whose Linux and agnos arms did not change.
    - `syscalls_x86_64_agnos`: no `SYS_*` number moved, and `SYS_KLUG` is still 36. New `sys_ppoll` / `sys_ioctl` /
      `sys_fstatat` peers that decline with -38, `SPAWN_ENV_MAX`, and `SPAWN_ARGV_MAX` split into a sizing const and a
      read-only var. klug calls none of them.
    - `syscalls_linux_common`, `syscalls_x86_64_linux`, `syscalls_aarch64_linux`, `syscalls_macos`, `syscalls_windows`:
      new `sys_ppoll` plus comments; on Windows `sys_brk` now declines with -38. klug calls none of them.
  - **No API klug calls moved.** `klug` is now ahead of agnos's own 6.6.20 pin, which is harmless: the syscall number
    it reads through did not move.
  - **The 6.7.0–6.7.9 upgrade notes checked** (`ecosystem-migration.md`). The silent ones first, since a build cannot
    catch them:
    - 6.7.3, a lone `!` is a real operator (the lexer used to DROP it): klug has none, only `!=`.
    - 6.7.9, unary `-` / `~` on a constant binds tighter than a literal operator after it: klug has no such expression,
      and spells negatives `0 - N`.
    - 6.7.8, `*p` through a narrow `*T` reads the element: klug declares no narrow typed pointers.
    - 6.7.6, `fncall8`'s argument order: see above.
    - 6.7.0 / 6.7.3 / 6.7.5, the `impl`, `bool` and struct `OP=` rules: klug has no impls, bools or structs.
    - 6.7.9, a `for` step must assign a declared variable, and a stray `}` is an error: klug has no `for`, and the build
      is warning-free.
    - 6.7.2–6.7.8, reserved `const`, `true`, `false`, `do`, `dyn`: klug names nothing with them.
    - 6.7.9, a bare `cyrius bench` / `fuzz` / `smoke` with nothing to run exits 1: CI runs none of them, and
      `cyrius audit` only prints a `skip:` line for bench.
  - **`cyrius audit` still exits 1, as it did at 6.6.20.** fmt, lint and tests are clean. The exit comes from the docs
    stage: any undocumented public fn sets it, and klug has 44 (same count at both pins). CI does not run `audit`.
- **CI test-step comment.** It said `cyrius tests` would also work. That verb is deprecated at this pin and removed at
  6.7.12; the comment now names `cyrius test tests`. The gate itself is unchanged.

### Verified

- **Tests:** 212 passed. **Coverage:** 10/15 (66%), unchanged. **Lock:** `cyrius deps --locked` is clean.
- **Reproducibility:** a build from the tracked files alone, with no `cyrius.lock` or `build/`, matches on both sha256s
  and adds only the gitignored `cyrius.lock`.
- **The real read path, not just the in-process reader:** `/dev/kmsg` was bind-mounted over with a fake log inside a
  private `unshare -Urm` namespace, then the 6.6.20 and 6.7.9 host binaries were run over it. Full, `-w` and `-e` are
  byte-identical across the two, and a 109,222 B log comes out whole. A regular file is not the real device (one read
  returns many records), so this does not replace CI's root smoke row.
- **CI's unprivileged smoke contract:** `--help`, `--bogus` and the refused-open case match the 6.6.20 build exactly.
- **Not run:** CI's root smoke row against the real `/dev/kmsg`, and `build/klug_agnos` on agnos. It was built, not
  booted.

### Upstream (cyrius) — found during the bump, not klug's to fix

- `cyrius lib sync --dry-run` still prints raw pointers at 6.7.9. Fixed upstream at 6.7.12 (TL-14), so it clears at a
  later pin.
- `cyrius lib sync` (24 files) and the build's dependency resolver (25: + `poison.cyr`) still disagree on the closure of
  `alloc.cyr`'s `#ifdef CYRIUS_POISON` include at 6.7.9. No upstream issue was found for it.

## [0.2.1] - 2026-10-13 (cyrius 6.6.20; the Linux dump is the whole log, not its oldest 64 KB)

Toolchain **6.6.6 → 6.6.20** with a vendored-`lib/` re-sync, then an audit pass. The audit found one real bug in
klug's own code, on the dev-host path, and fixed it. Tests **155 → 212**. Both shipped binaries changed
(`build/klug` 139,400 → 161,328 B · `build/klug_agnos` 143,280 → 177,960 B). The toolchain alone accounts for
161,096 / 177,744 B (the 0.2.0 source rebuilt at 6.6.20), so klug's own change is +232 / +216 B. Both binaries
reproduce byte-for-byte from a pristine copy of the tracked tree.

### Fixed

- ⛔ **On Linux, klug dumped only the OLDEST 64 KB of the kernel log and silently dropped the newest records, exit 0.**
  The `/dev/kmsg` arm read records into the 64 KB buffer until it was full, then stopped. A fresh `/dev/kmsg` open
  starts at the oldest record, so on any host whose log is over 64 KB the dump ended before the present. That covers
  the x86 default 128 KB ring (`CONFIG_LOG_BUF_SHIFT=17`), and any box that has been up a while keeps it full: the dev
  host measured here has logged 2.5 MB of kernel text this boot. `klug -e` therefore missed every error after the
  cut, which is exactly the error an operator is looking for. Two more silent truncations sat in the same loop: a
  mid-read `-EPIPE` (the kernel overwrote records before klug reached them) and a mid-read `-EINTR` both ended the
  dump as if the log were over. The AGNOS path was never affected (the ring is exactly 64 KB, and one klug#36 read
  drains it).
  - **Fix: `klug_kmsg_drain(reader, fd, buf, cap, min_level, writer, mode)` streams the log.** It emits a batch
    whenever the buffer cannot take another worst-case record, then reuses the buffer, so the dump is the whole log
    at any size.
  - Every read is offered at least `KLUG_KMSG_REC_MAX` = 8192 B (the kernel's `CONSOLE_EXT_LOG_MAX`). This is not
    an optimisation: `devkmsg_read` advances past a record before its size check, so a read too small for the next
    record LOSES it with `-EINVAL`. One read is one record with its continuation lines, so batches end on record
    boundaries and the `-e` continuation state never crosses one.
  - Read returns now have defined meanings:
    - `-EAGAIN` (or 0) ends the log.
    - `-EPIPE` is a gap: klug carries on from the oldest surviving record, as dmesg does, and says on stderr that
      the dump has a gap.
    - `-EINTR` retries.
    - Both retry kinds are bounded by `KLUG_STALL_MAX` consecutive non-records.
    - Any other errno is a real failure: what was read is still emitted, and klug says the dump is INCOMPLETE and
      exits 1.
  - A write failure at a batch flush stops the drain at once. klug never reads on and writes a later batch past a
    hole.
  - The reader is a function pointer (`klug_fd_read` in production), like the 0.2.0 writer, so all of this runs
    under the harness.
- **13 column-limit lint warnings in `tests/klug.tcyr`, shipped in 0.2.0.** That release said "`cyrius audit` is
  clean on fmt and lint", which was true for `src/` only. The long lines are wrapped now:
  - `_kline` / `_rline` helpers (like `_klevel`).
  - Multi-line asserts.
  - A `_cat` helper for the three long fixture logs. Cyrius has no adjacent-literal concatenation; see *Upstream*.

  `cyrius audit` now reports lint clean across `src/` and `tests/`.
- **Stale agnos citations.**
  - klug cited the three `klug_info` / `klug_warn` / `klug_err` call sites at `kernel/core/main.cyr:2737-2739`.
    They are at 3072-3074 as of agnos 1.57.12 (guard 2924-3370). They are still inside `#ifdef EXEC_SELFTEST`, so
    the "no tagged lines in production" claim still holds. They are now also cited by fn (`exec_disk_selftest`).
  - klug cited the `run /bin/klug > /f.txt` note at `core/syscall.cyr:442-444`. It now lives in
    `fault_kill_current`.
  - The help comment said the console re-append was tracked "OPEN" in agnos `state.md` and `roadmap.md`. agnos
    records it as unfixed *by decision* (1.56.48), and the roadmap row is gone. Updated in `src/klug.cyr` and the
    README.

  Re-verified unchanged against agnos 1.57.12: the 64 KB ring, `PIPE_RING = 4080`, and `klog_build_prefix`.
- `sys_open("/dev/kmsg", 2048, 0)` → `O_RDONLY | O_NONBLOCK` (same value). This clears the lint note about raw
  literal open flags. The call is Linux-only, inside `#ifndef CYRIUS_TARGET_AGNOS`.

### Changed

- **Toolchain `6.6.6` → `6.6.20`.**
  - **Vendored `lib/` re-synced.** `cyrius lib sync` copied **24/24** declared-closure files, and all of them
    byte-match the 6.6.20 snapshot.
  - ⚠ **`lib/poison.cyr` is new and now tracked (25 files).** `lib/alloc.cyr` includes it only under
    `#ifdef CYRIUS_POISON`, so it is never compiled into klug. But the dependency resolver that every `cyrius build`
    runs follows that include and vendors and locks it, while `lib sync`'s closure does not. Left untracked, every
    fresh-clone build would dirty the tree. See *Upstream*.
  - **No API klug calls moved.**
  - **The 6.6.7–6.6.20 upgrade notes checked.**
    - 6.6.20, a redefined fn binds to its LAST definition: klug defines no fn twice, and the build is warning-free.
    - 6.6.20, `fncallN` / `sizeof` / `mulh64` reserved as definition names: klug only calls `fncall2` / `fncall3`.
    - 6.6.17: `lib sync` before `deps`, and `[build] test` for bare `cyrius test`. CI runs neither `lib sync` nor a
      tracked lock (`cyrius.lock` is gitignored).
    - 6.6.10: `cyrius test` now grades the LAST `N passed, M failed` line, which klug's suite prints.
    - 6.6.16: struct-copy semantics. klug has no structs.
    - 6.6.13: f64 builtins. klug has no `math.cyr`.
  - **Coverage now reads lower** (`cyrius coverage`: the 0.2.0 source at 6.6.20 reads 63%, not 75%) because 6.6.8
    stopped counting mentions inside comments. At 0.2.1 it reads 10/15 (66%). The five unreferenced fns are the I/O
    shell (`klug_dump`, `klug_usage`, `klug_err_line`, `klug_stdout_write`, `klug_fd_read`), which CI's smoke step
    executes.
  - **Most of the size growth is unreachable stdlib code**: host +18 KB, agnos +32 KB. DCE (`[build] dce = true`,
    6.6.17) was not adopted in this patch; that is a separate decision.
- `klug_emit` is now `klug_emit_lines` (filter and write; returns the tagged-line count or −1) followed by
  `klug_emit_done` (the stderr verdict and the exit code). The drain sums tags across batches and judges once. The
  existing `klug_emit` contract and its tests are unchanged.
- **CI smoke: a log bigger than 64 KB must come out whole.** As root, CI now writes ~110 KB of user.info filler to
  `/dev/kmsg`, one open per line so the per-open devkmsg ratelimit never bites, then an info, a warning and an err
  marker LAST. It then asserts:
  - the full dump is over 64 KB and carries all three markers;
  - `-w` carries the warning and the err but not the info;
  - `-e` carries the err but not the warning.

  Dry-run against a fake `/dev/kmsg`: passes on correct output, and fails both on the 0.2.0 oldest-64-KB cut and on
  a leaked marker. The `-e may be EMPTY` caveat is gone, because the err marker guarantees a non-empty `-e`.

### Added

- **11 tests, 57 assertions**: 10 drain tests, plus one for the `klug_emit_lines` / `klug_emit_done` split. The fake reader refuses a
  record that does not fit, exactly as `devkmsg_read` does. Covered:
  - a log bigger than the buffer arrives whole, in order (3 batches → 3 writes);
  - no read is offered less than a worst-case record, and one of exactly that size lands at the tightest offer;
  - `-e` / `-w` across batches keep an err's continuation line and coalesce within a batch;
  - `-EAGAIN` and 0 end the log, and an empty log writes nothing;
  - `-EPIPE` is a gap, not the end;
  - `-EINTR` retries at the same offset;
  - `-EIO` emits what was read and exits 1;
  - `-EPIPE` / `-EINTR` forever stop at exactly `KLUG_STALL_MAX + 1` reads, and a record resets the count;
  - a write failure stops the drain with no further reads;
  - the production constants.

  **Mutation-checked**: nine mutants each redden 1–15 rows. They are: fill the buffer to the brim, stop when it is
  full (the 0.2.0 bug), `-EPIPE` ends the log, `-EINTR` ends the log, no stall reset, keep reading after a write
  failure, `-EIO` treated as end of log, no final flush, and no buffer reset.

### Upstream (cyrius) — found during the bump, not klug's to fix

- 6.6.20 `cyrius lib sync --dry-run` prints raw pointers (`would sync: 139831986457200`) instead of file names. This
  is already filed upstream, as item 5 of `docs/development/issues/2026-10-08-cli-path-and-reporting-leftovers.md`.
- `cyrius lib sync` (24 files) and the build's dependency resolver (25: + `poison.cyr`) disagree on the closure of a
  conditional include (`alloc.cyr`'s `#ifdef CYRIUS_POISON`). This is not yet filed.
- Proposal filed: `docs/development/proposals/2026-10-13-adjacent-string-literal-concatenation.md`, making
  `"abc" "def"` lex as one literal. It would retire `_cat` above, the 536 `#skip-lint` code lines across the
  ecosystem that hold a literal, and the long-literal column warnings.

## [0.2.0] - 2026-09-21 (the lens works on the dev host; the write loop is tested, not trusted)

The first minor since 0.1.0. No toolchain move (still 6.6.6); every change is klug's own. Tests
**37 → 155**, reference coverage **50% → 75%**, and CI now executes the binary. Both shipped
binaries changed (`build/klug` 139,104 → 139,400 B · `build/klug_agnos` 139,104 → 143,280 B).

### Added

- ⭐ **The severity lens works on Linux.** `-w`/`-e` on the dev host used to print nothing —
  every `/dev/kmsg` record scored level 0 because none starts with `[W]`, and the README said as
  much ("the lens is an AGNOS feature"). Now each record's `PRI` field is read: `PRI & 7` is the
  syslog level, `-e` keeps ≤ 3 (emerg/alert/crit/err) and `-w` keeps ≤ 4 (+ warning) — the slice
  `dmesg --level` makes. Facility bits are ignored (a userspace writer's `12,` is user.warning,
  still a warning). A ` KEY=VALUE` continuation line — the dictionary the kernel appends to
  dev_printk records — carries no priority and **inherits its record's**, so `klug -e` keeps an
  error's `SUBSYSTEM=`/`DEVICE=` context with it rather than dropping it as level-0 noise.
  Output is still the raw wire record; klug does not reformat.
  ⛔ **The two lenses never mix.** The lens is TOLD which log it is reading (`KLUG_SRC_RING` /
  `KLUG_SRC_KMSG`, picked once at build time in `klug_dump`) rather than sniffing the bytes —
  sniffing would make a ring-3 program's `3,foo` CSV line on agnos an alert under `-e`, and a
  `[E]` inside a `/dev/kmsg` message a tag. Pinned both ways in `tests/klug.tcyr`
  (`test_lens_is_per_source_not_per_byte`): the same bytes score ERR on one source and ALL on
  the other, and a leading space is a continuation on `/dev/kmsg` only. `--help` on the Linux
  build says how the lens reads `/dev/kmsg`; the README's "the host build exists to exercise the
  dump path, not the lens" paragraph is gone.
- **CI executes the host binary** (`Smoke` step in `ci.yml`, so the release gate inherits it).
  `cyrius test` had always been the whole gate, and it never ran `build/klug` — the binary was
  built and shipped untouched. Now: `--help` exits 0 with usage on stdout; an unknown option
  exits 2 with prose on stderr and **nothing on stdout** (fd 1 carries the dump); unprivileged,
  either the dump or the "kernel log unavailable" note with an empty stdout, whichever the
  runner's `dmesg_restrict` gives; and as root — the only place the `/dev/kmsg` read path runs
  at all — a non-empty dump, every `-w` record at syslog level ≤ 4, every `-e` record ≤ 3,
  and `-e ⊆ -w ⊆ full` by line count. `-e` may be empty on a clean boot, so the assertion is on
  what is emitted, never on how much. The awk gates were checked to reject a leaked info record
  under `-w` and a leaked warning under `-e` before they were trusted to pass.

### Changed

- ⛔ **`klug_write_all` — the 0.1.5 short-write fix, the reason `klug | grep panic` delivers
  the panic line — had never been unit-tested.** It hard-coded `write(1, …)`, so the only thing
  that had ever executed its agnos arm was iron. It is now `klug_write_loop(writer, mode, p, len)`:
  the writer is a function pointer (`lib/fnptr.cyr`, already in the include graph via `alloc`,
  now declared explicitly in `main.cyr`) and the zero-return policy is a VALUE — `KLUG_WR_LINUX`
  (0 is pathological, −EINTR retries, any other errno is fatal) or `KLUG_WR_AGNOS` (0 is pipe
  backpressure: yield and retry, bounded by `KLUG_STALL_MAX`; any negative is fatal) — so both
  arms compile and run on the host. `klug_dump` picks the policy for its target and hands
  `klug_stdout_write` (fd 1, one raw write) to the loop. The tests drive it with a scripted fake
  writer whose sink records every accepted byte, so each case states the exact bytes that reached
  the fd and the exact number of write calls, and a strict mode asserts every call offered
  precisely `(p + sent, len − sent)` — the arithmetic that, if wrong, ships a dump with a hole in
  it and exit 0. Cases: short writes loop (both policies, including the 4080-of-4096 pipe-cap
  shape); a full write is one call; `len == 0` never calls `write`; Linux retries −EINTR at the
  same offset, fails on 0, fails on −EAGAIN/−EPIPE; agnos retries 0 at the same offset, fails on
  −1 and even on −4; the stall bound trips at exactly `KLUG_STALL_MAX + 1` calls (run at a small
  bound for precision AND once at the shipped 100,000, so the constant is proven finite rather
  than declared); and the bound is on CONSECUTIVE stalls — a slow consumer that drains a byte
  now and then never trips it, with a control that trips on the fourth stall of a burst.
  **Mutation-checked**: no stall reset, re-offer from the buffer start, offer the whole `len`
  every time, Linux 0 retried, every errno retried, agnos negative retried — each reddens
  (4–7 rows); the unbounded-stall mutant does not fail, it HANGS, which is the failure the bound
  exists to prevent, and the harness timeout is what reports it. One mutant survives and is
  equivalent: `if (r == 0) return 1` on the Linux arm is documentation, because the
  `r != −EINTR` line after it already refuses 0.
- ⭐ **`klug_dump` is split: the read half keeps its name, everything after the read is
  `klug_emit(min_level, buf, n, src, writer, mode)`** — pure over its arguments, so the filter
  over a WHOLE log runs under the harness against a synthetic buffer and the fake writer, and
  each test states the exact stdout bytes a flag must produce. This is what pins the parts the
  per-line tests could not reach: the continuation state threaded through the loop (an error
  record's dictionary lines survive `-e`; an info record's go with it), adjacent passing lines
  coalescing into ONE write with an info record splitting runs into two, the trailing partial
  line (a ring cut mid-line, or a record without its terminator) going through the same lens
  and run, "nothing selected" still exiting 0 with nothing written, and a write failure in the
  middle stopping the emit at once with exit 1 rather than continuing past a hole. Six mutants
  (no continuation state, keep writing after a failure, drop the partial line, flush per line,
  `>` for `>=` at both filter sites) each redden 1–15 rows. The bare-dump fast path is an
  optimisation, not observable behaviour: disabling it produces identical stdout and the same
  single write, so its mutant survives by construction.
- **The lens API takes a source.** `klug_level_of(p, len, src)`, `klug_has_level_tag(p, len,
  src)`, plus `klug_kmsg_pri_level(p, len)` (the `/dev/kmsg` primitive: level or −1 for
  not-a-record — no leading decimal run, no comma after it, or an 11th digit) and
  `klug_line_level(p, len, src, prev)` (the continuation-aware level the dump filters on). The
  37 pre-existing ring assertions pass unchanged with `KLUG_SRC_RING` spelled out; on the
  `/dev/kmsg` source a record header IS the tag, so an info record counts as tagged exactly as
  `[I]` does and the 0.1.6 "matched nothing because nothing is tagged" note still means what it
  says on both sources (its text now names both tag forms).
- **Every public fn in `src/` is documented** (`cyrius doc --check`: 11/11 in `klug.cyr`, was
  5/7; `main.cyr` 1/1): `klug_level_of`, `klug_usage` and `main` gained the comment they lacked,
  and each new fn came with one. `cyrius audit` is clean on fmt and lint; its docs count is now
  entirely `tests/klug.tcyr`, whose `test_*` fns carry their rationale inside the body, as the
  pre-existing ones always did.

### Fixed

- **The `/dev/kmsg` priority parser's digit cap fired on the 11th BYTE, not the 11th digit**, so a
  10-digit priority followed by its comma was refused as not-a-record. Caught by the suite on its
  first run (`10 digits is still parsed (cap is 10)`) and fixed before it shipped — recorded
  because it is the first bug the new tests found, and it was in the new code.

## [0.1.11] - 2026-09-21

### Changed

- **Toolchain `6.6.4` → `6.6.6`** (through 6.6.5), ahead of agnos this time (agnos is still on 1.57.4 /
  6.6.4). Vendored `lib/` re-synced from the pin (`cyrius lib sync`, **24/24** byte-match against the
  6.6.6 snapshot, nothing stale). The `[deps].stdlib` closure grew **23 → 24** files with no manifest
  change: 6.6.6's `lib/alloc.cyr` now includes `lib/alloc_cx.cyr` (the cx bytecode target's allocator
  peer), and `lib/string.cyr` includes `lib/alloc.cyr` itself so `strdup`/`strndup` no longer trap when
  it is included alone. No source change; nothing klug calls moved — `println`/`streq`/`strlen`,
  `args_init`/`argc`/`argv`, `sys_open`, `sys_klug` and the agnos `sys_sched_yield` are all unchanged
  (Linux gained its own `sys_sched_yield` in 6.6.5, which klug's `#ifndef` arm never reaches). The two
  upstream upgrade notes do not apply here: the 6.6.5 aarch64 `SYS_UNLINKAT` 35 → 263 move (klug has no
  aarch64 target and never unlinks) and the 6.6.6 Windows `O_APPEND`/`O_TRUNC` fix (no PE target).
  **Both shipped binaries changed** with the stdlib (`build/klug` 134,864 → 139,104 B · `build/klug_agnos`
  139,056 → 139,104 B); the 6.6.4 build was first re-verified byte-reproducible from the pristine tree
  so the delta is the toolchain's alone. Tests **37/37** at the new pin; `cyrius vet` / `lint
  --strict-deferrals` / `fmt --check` all clean.
- **CI: `actions/checkout` `v4` → `v7`, `softprops/action-gh-release` `v2` → `v3`.** Both majors are
  runtime moves (Node 20 → Node 24; checkout v7 also refuses fork checkouts under `pull_request_target`
  / `workflow_run`, neither of which klug uses) with no input changes — `generate_release_notes` and
  `files: build/*` are untouched. GitHub-hosted `ubuntu-latest` already meets checkout's runner floor
  (v2.327.1). The toolchain install step is unchanged: the upstream installer, driven by the manifest
  pin, per the 6.5.24+ `versions/<pin>/lib` layout requirement.

## [0.1.10] - 2026-09-14

### Changed

- **Toolchain `6.6.3` → `6.6.4`**, moving with agnos 1.57.4. Vendored `lib/` re-synced from the pin
  (23/23 byte-match). No source change; both shipped binaries **changed** this time because the
  stdlib did: 6.6.4's `lib/io.cyr` maps `O_DIRECTORY`/`O_NOFOLLOW`/`O_EXCL` to the agnos `AO_*` bits and
  routes `flock` through `SYS_FLOCK`, and `lib/syscalls_x86_64_agnos.cyr` gained `AO_NOFOLLOW`/`AO_EXCL`
  (`build/klug` 134,816 → 134,864 B · `build/klug_agnos` 134,928 → 139,056 B). Tests pass at the new pin.

## [0.1.9] - 2026-09-13

### Changed

- **Toolchain `6.6.2` → `6.6.3`**, moving with agnos 1.57.2 (the 1.56.60 / 1.57.0 / 1.57.1 precedent).
  Vendored `lib/` re-synced from the pin (`cyrius lib sync`, all 23 files byte-match the 6.6.3
  snapshot). No source change; **both shipped binaries are byte-identical** to the 0.1.8 build
  (`build/klug` 134,816 B · `build/klug_agnos` 134,928 B) — 6.6.3's codegen fixes (nested
  `continue` binding, DCE data vaddr) touch nothing klug compiles. Tests pass at the new pin.

## [0.1.8] - 2026-09-11

### Changed

- **Toolchain `6.6.1` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.


## [0.1.7] — 2026-09-07 (cyrius 6.6.0; the vendored stdlib stops rotting)

Toolchain pin **6.5.41 → 6.6.0** and a full re-vendor of `lib/`. No `src/` changes: every line of
klug's own code is untouched, and the entire diff is the manifest plus the vendored stdlib snapshot.
Tests **37/37**. Host and `--agnos` targets build clean.

### Fixed

- ⛔ **`[deps].stdlib` was UNDER-DECLARED, which silently froze part of the vendored stdlib.**
  It named **8** modules — `string`, `fmt`, `vec`, `alloc`, `io`, `syscalls`, `args`, `assert` — but
  `lib/io.cyr` includes `lib/result.cyr`, and `result`, `atomic` and `fnptr` were never declared. So
  `cyrius lib sync` skipped all three: they sat in `lib/` **vendored by accident**, with nothing
  keeping them current across toolchain moves. Now declared, so the sync copies **23** files instead
  of 20 and is reproducible from the manifest rather than from whatever happened to be on disk.
- ⭐ **`result.cyr` had genuinely diverged, and it was the one that mattered.** v6.6.0 makes `Result`
  a **value type** — `enum Result<T, E>: stack`, so `Ok(v)` / `Err(e)` return a value rather than an
  allocation. klug carried the **v5.8.28** heap form, i.e. a stale `Result` sitting underneath a
  6.6.0 `io.cyr` that includes it. (`: stack` shipped in v6.5.55; v6.5.67 made it safe by refusing
  lossy binds.) `atomic.cyr` and `fnptr.cyr` happened to still match, which is exactly why an
  accident-vendored file is dangerous: it reads as fine until one of them moves.

### Removed

- ⛔ **`build/klug` and `build/klug_agnos` are no longer tracked**, and this repo now has a
  `.gitignore` (it had none). agnos removed the same shape at 1.56.44 after `tests/gpu/build/edgeasm`
  — committed, green, exiting 95 with "B4 PASS" — sat beside an `edgeasm.cyr` that **could not
  compile at all**. A committed build artifact is not evidence about the source beside it; it is
  evidence about whatever source existed when someone last ran a compiler, and a stale oracle does
  not fail, it **agrees**. This release contained a live instance of that risk: `lib/result.cyr` was
  the v5.8.28 heap-form `Result` under a 6.6.0 `io.cyr`, with a tracked, green binary beside it.
- ⚠ **Consequence, stated rather than discovered later**: agnos `scripts/burn/stage-tools.sh:129`
  stages this repo as a **sibling** row, and sibling rows do **not** auto-build (only in-tree
  `agnos/*` rows do). On a fresh clone with no `build/`, stage-tools now fails with
  `ERROR: …/build/klug_agnos not present — run with --build`. That is the intended trade: an
  actionable error beats a fossil that stages silently and reaches iron.
- ⚠ **`lib/` stays tracked deliberately** — it is the vendored stdlib snapshot (source, not output),
  pinned by `[deps].stdlib` and refreshed with `cyrius lib sync`.

### Changed

- **Toolchain pin 6.5.41 → 6.6.0.**
 0.1.6 shipped 6.5.41; an intermediate raise to 6.5.45 (alongside
  agnos 1.56.60) never got a klug release, so this entry covers both hops.
- **`lib/` re-vendored with `cyrius lib sync`, from the PIN.** ⚠ Deliberately not as a side effect of
  a build: a build rewrites `lib/` to whatever toolchain is **active**, which is how a sibling ends up
  vendoring a snapshot its own manifest never declared. All **23** `lib/*.cyr` now byte-match
  `~/.cyrius/versions/6.6.0/lib`.
- **The vendored agnos syscall wrapper caught up to the agnos 1.56.59/60 surface** — `SYS_MOUNTLIST`
  (**104**, 80-byte records) with `sys_mountlist`; the four `net_config` counter accessors
  `sys_net_tx_packets` / `sys_net_rx_packets` / `sys_net_tx_bytes` / `sys_net_rx_bytes` (fields
  **8–11**); and a tombstone comment where `SYS_BLKSTATS = 105` used to sit — that number was minted,
  shipped as a peer, then **withdrawn** in v6.5.45 once an extend-vs-mint audit found the counters
  belonged in `sysinfo`#35's tail. ⛔ Do not re-add 105: the agnos kernel has no `num == 105` arm, and
  a wrapper with no kernel arm does not error — the caller gets the dispatch fall-through and may
  render it as a statistic.
- **macOS/aarch64 wrappers gained the threading surface** — `sys_bsdthread_register` / `_create` /
  `_terminate` and `sys_ulock_wait` / `sys_ulock_wake`. Not reachable from klug; carried in because
  the snapshot is vendored whole per declared module.
- **Both binaries shrank on identical source**: `build/klug` **134,832 → 134,816** and
  `build/klug_agnos` **139,008 → 134,928** (−4,080 B), the compiler emitting less for the same input.


## [0.1.6] — 2026-09-02 (cyrius 6.5.41; the severity lens stops lying)

Toolchain pin **6.5.35 → 6.5.41**, two behavioural fixes, and lockstep support for the agnos
1.56.58 kernel-log timestamp. Tests **12 → 37**.

### Fixed

- **`klug -w` / `klug -e` reported "no warnings" on a kernel that has no severity lens at all.**
  The agnos kernel's `klug_info`/`klug_warn`/`klug_err` have exactly **three** call sites and all
  three sit inside `#ifdef EXEC_SELFTEST` (`kernel/core/main.cyr:2737-2739`, guarded `2589-3038`),
  which is off in every production build. So a real boot log carries **zero** tagged lines, every
  line scores level 0, and both filters printed nothing and exited 0 — indistinguishable from a box
  that genuinely logged no warnings. A tool that cannot tell those two apart is worse than one
  without the flag.
- New `klug_has_level_tag(p, len)` answers a question `klug_level_of` **structurally cannot**: that
  function returns `KLUG_LVL_ALL` (0) for a real `[I] ` *and* for an untagged boot line, because
  both must appear in a bare dump. `klug_dump` now counts tagged lines and, when a filter ran
  against zero of them, says so on **stderr**.
- ⚠ **stdout stays byte-exact and the exit code stays 0.** The message is a statement about the
  corpus, not a failed dump — so `klug -w | grep …` and every scripted caller are unaffected. The
  0.1.5 differential-fuzz property (byte-for-byte identical stdout) still holds.

### Changed

- **cyrius toolchain pin 6.5.35 → 6.5.41**, in lockstep with agnos 1.56.58. The vendored `lib/`
  snapshot resyncs with it (`syscalls_x86_64_agnos.cyr` gains `SYS_PROCLIST`#99 and
  `SYS_READDIR_AT`#101, plus the 6.5.37 AGNOS peers).
- ⛔ **On a dev box this resync happens whether you ask for it or not.** Measured 2026-09-02:
  `cyrius build --no-deps` in this repo rewrote all five vendored `lib/*.cyr` files to the
  **active** toolchain's stdlib, ignoring both `--no-deps` and the manifest pin — so a sibling repo
  cannot be built at its own pin without `cyriusly use <pin>` first. Related and separately
  confirmed: the versioned wrapper does not pin `cycc` either (cyrius
  `issues/2026-08-22-versioned-wrapper-does-not-pin-cycc.md`, unlanded). Before this bump, that
  combination left this repo one build away from a 6.5.41 stdlib under a 6.5.35 manifest.

### Added — the agnos 1.56.58 uptime prefix, seen through rather than tripped over

- agnos 1.56.58 prefixes every KERNEL-ORIGIN log line with a fixed-width 15-byte uptime field,
  Linux printk shape: `[    4.123456] ` (`kernel/core/kprint.cyr`, `klog_build_prefix`).
- ⛔ **That would have disarmed the severity lens silently.** `klug_level_of` tests byte 0 for `[`
  and byte 2 for `]`. Under a prefix byte 0 is still `[`, so the first guard passes — but byte 2 is a
  space, so EVERY line scored level 0 and `klug -w` printed nothing and exited 0. Same silent
  false-negative as the untagged-corpus bug above, from the opposite direction.
- New `klug_time_prefix_len` steps over the field. It requires **four** anchors — `[` at 0, `.` at 6,
  `]` at 13, space at 14 — because byte 0 alone false-positives on a real `[E] disk error` line
  (whose byte 6 is `s`, which is what declines it).
- ⚠ **The prefix is OPTIONAL and the unprefixed path is unchanged.** Lines emitted before the kernel
  timebase calibrates, all ring-3 output (agnos deliberately leaves userland bytes undecorated), and
  every log captured before 1.56.58 carry no prefix; `test_unprefixed_lines_still_work` pins that.

### Added — tests 12 → 37

- `klug_has_level_tag` coverage: tag-presence is asserted to be **distinct from level**
  (`[I] ` scores 0 but IS tagged; `ext2: mounted` scores 0 and is NOT), all three levels, and the
  malformed cases.
- `test_lens_sees_through_the_uptime_prefix` is the acceptance record for the agnos-side change;
  `test_time_prefix_needs_all_four_anchors` breaks each anchor in turn, so a future "simplification"
  down to a single `[` test reddens rather than silently mis-classifying real `[E]` lines.


## [0.1.5] — 2026-08-25 (P-1 hardening sweep)

A priority-1 audit/refactor/hardening/optimization/security sweep. No new features. Every behavioural
change below was checked against 0.1.4 with a 2000-case differential fuzz (random prefixes, adversarial
lengths, unterminated tails, newline-free buffers, every valid flag): **byte-for-byte identical output
and exit codes in every case that was already correct.**

### Fixed

- **`write(2)`'s return value was discarded at all three write sites, so a dump could be silently
  truncated while klug reported success.** This is the release. A single `write(1, buf, 65536)` is not
  a promise of 65536 bytes, and on the primary target it is very far from one: agnos `pipe_write`
  (`kernel/core/vfs.cyr`) refuses past `PIPE_RING = 4080` and returns a **short count on purpose** —
  its own comment reads *"a short return is the contract — the caller sees fewer bytes accepted than
  offered and can act on it. Silence cannot be acted on."* klug never looped, so
  `run /bin/klug | grep panic` — the invocation klug's own `--help` and README advertise as the safe
  one — delivered at most **4080 bytes of a 20–64 KB log** and exited 0. Since `klug`#36 returns the
  ring oldest→newest, a panic line is necessarily among the newest, so it was exactly the thing
  guaranteed to be dropped. Measured on a booted AGNOS kernel in QEMU with the shipped 0.1.4 binary.
  The same hole hit `run /bin/klug > /f.txt` on a full disk (`ext2_write_at` returns a partial count
  on ENOSPC) and, on Linux, any non-blocking stdout — reproduced there at **4095 of 52500 bytes,
  exit 0, empty stderr**.
  All writes now go through `klug_write_all()`, which loops to completion and reports failure.
  A zero return means different things on the two targets and is handled separately: on agnos it is
  backpressure from a pipe ring whose consumer has not been scheduled yet, so klug yields
  (`sys_sched_yield`) and retries under a bounded stall counter — an unbounded retry would trade
  truncation for a hang, because agnos gives the writer no reader-gone signal; on Linux it is
  pathological and fails. A short/failed dump now exits 1 with
  `klug: stdout write failed — the dump is INCOMPLETE` on **stderr**.
  ⚠ The agnos *console* arm was never affected: `serial_dev_write` chunks internally and returns the
  full count — it was rewritten precisely because of this bug. The kernel worked around klug on that
  one arm; the pipe and ext2 arms were left, and klug never grew the loop.
- **`--help` told operators to redirect onto `/klug.txt`, which is the kernel's reserved crash-spill
  file.** agnos `kernel/core/klug.cyr:172` hardcodes `/klug.txt` in `klug_spill_prepare()`, called at
  boot from `main.cyr:875`, which pre-allocates all 16 blocks at mount time so a post-mortem spill is
  a pure overwrite-in-place and never has to run the allocator with the console dead. Redirecting a
  short dump over it truncates the file and frees that preallocation. Worse on a latch-blocked
  recovery boot: `klug_spill_prepare()` deliberately targets `/klug-2.txt` there and never re-prepares
  `/klug.txt`, so the damage is not repaired by the next boot. klug was the **only** thing in the
  ecosystem naming that file — the agnos kernel, its docs and its CHANGELOG all say `/f.txt`, and
  klug's own README already cited `/f.txt` two lines away from printing `/klug.txt`. Now `/f.txt`
  everywhere.
- **Diagnostics were printed to stdout**, so they landed inside `klug > f.txt` and were piped into
  `klug | grep` — on a tool whose entire idiom is `klug | grep`. `println` (`lib/string.cyr`) writes
  to fd 1. All error prose now goes to fd 2 via `klug_err_line()`; `--help` stays on stdout, being
  output rather than an error.
- **An unknown flag was silently ignored and fell through to the unfiltered dump.** `klug --nonsence`
  was not a typo that got caught, it was the full console dump — which on agnos is the one that eats
  the ring. Unknown options now write to stderr and exit **2** (distinct from the exit 1 that means a
  read or write failed).
- **The docs claimed unprefixed lines "always show"; `-w`/`-e` drop them** — on agnos too, not just on
  the dev host. The gate is `level >= min_level` and unprefixed is level 0, so a raw `kprintln` panic
  banner is invisible under `klug -e`. `klug_level_of`'s contract is unchanged (it is coherent, and
  changing it would break `-e` = "only errors"); the comment, the README and the test name now
  describe what it actually does, and point at `klug | grep -i panic` for unprefixed banners. The
  README also now says that every `/dev/kmsg` record is unprefixed wire format (`PRI,SEQ,TS,FLAG;msg`),
  so `-w`/`-e` print nothing on the Linux host — the lens is an AGNOS feature.
- **`cyrius build --aarch64` failed outright**: `undefined variable 'SYS_OPEN'`. aarch64 Linux has no
  bare `open(2)`, so its syscall peer defines only `SYS_OPENAT` plus a portable `sys_open` wrapper.
  klug reached around the stdlib's arch selector with a raw `syscall(SYS_OPEN, …)`; it now calls
  `sys_open`, which is byte-identical on x86_64 (the x86_64 wrapper is literally that call). All four
  targets — host, `--agnos`, `--aarch64`, `--win` — now build, and the aarch64 binary was verified
  running correctly under `qemu-aarch64`. ⚠ The call is portable only where it sits: the *agnos* peer
  defines an unrelated three-argument `sys_open(name, namelen, flags)`, so this must stay inside its
  `#ifndef CYRIUS_TARGET_AGNOS` block, where it would otherwise compile silently and wrongly.

### Changed

- **The filtered path (`-w`/`-e`) coalesces adjacent passing lines into one write.** It previously
  issued one `write(2)` per emitted line. Adjacent passing lines are contiguous in the buffer, so a run
  is now held open and flushed when a dropped line or the end breaks it. Measured on a full ring of
  passing lines: **1500 writes → 1**. On agnos each of those writes took `fs_spin_lock` and drove a
  full `ext2_get_inode` → read-modify-write → `ext2_put_inode` round trip to the device, so the
  documented `klug -w > /f.txt` was thousands of block-device operations instead of a handful. Output
  is byte-for-byte unchanged (2000-case fuzz, plus explicit adjacent-run and unterminated-tail cases).
- **`klug_buf`'s size and `KLUG_RING_BYTES` can no longer drift apart.** The two were independent
  literals in different files, and the "ring-size contract" test pinned only one of them — shrinking
  the buffer 8× still passed 11/11, because `cyrius test` never compiles `src/main.cyr` and the harness
  cannot see `klug_buf` at all. A shared `enum KlugRing { KLUG_RING_WORDS = 8192; }` in `src/klug.cyr`
  now *is* the buffer's extent (`var klug_buf[KLUG_RING_WORDS]`), and a 12th assertion cross-checks
  `KLUG_RING_WORDS * 8 == KLUG_RING_BYTES`. The same sabotage now fails the suite. `KLUG_RING_BYTES`
  stays an independent literal on purpose — the check only has teeth while the two are stated
  separately. (`sizeof` cannot express this: cyrius's `sizeof` takes a type, not a variable.)

### Deliberately not done

Each of these was investigated, reproduced, and rejected with a reason — recorded so they are not
re-proposed:

- **Parsing the `/dev/kmsg` PRI field** to make `-w`/`-e` work on the Linux host. Implemented and
  measured: it *kills the agnos lens*, because `'['` (91) > `'9'` (57), so every prefixed line falls to
  level 0 and both `-w` and `-e` emit nothing on the target klug exists for. It also splits kmsg
  continuation lines from their parent record. That is feature work for a path the source itself calls
  dogfooding, not P-1 hardening.
- **Retaining the newest 64 KB on the host path** instead of the oldest. Implemented against a FUSE
  emulator of real `devkmsg_read` semantics: a **verified no-op**. Once the contiguous remainder is
  shorter than the next record, `read()` returns `-EINVAL` having *already consumed* it, so any scheme
  handing `read()` a shrinking count silently eats a record per buffer boundary. The premise was also
  wrong — agnos returns the whole ring (klug passes the full ring size, so `klug`#36's newest-N branch
  is dead code from this call site), so host and target do not in fact disagree.
- **Retrying the `/dev/kmsg` drain on `-EPIPE`.** The trigger needs >2000 printk records inside a ~1–3 ms
  drain window; and the proposed exit-code change regressed every ordinary large-log dump to exit 1.
- **Heap-allocating `klug_buf`** to halve the binary. It works (−65536 bytes) but replaces an infallible
  static buffer with a fallible 2 MB agnos mmap and adds a `sys_mmap` runtime dependency to a binary
  deliberately staged onto *older* kernels. Trading an infallible read path for a new OOM failure mode
  in the tool you reach for when the machine is sick is backwards. The underlying 64 KB of file-backed
  `.bss` is a cyrius ELF-writer artifact (`.rodata` is placed above `.bss` in the same RW `PT_LOAD`, so
  `p_filesz` spans the NOBITS window) affecting every cyrius binary, not a klug defect — and it costs
  ~320 bytes in the packed git object, not 64 KB.
- **Dropping `"assert"` from `[deps].stdlib`.** Saves 4224 bytes on agnos, but ~4096 of that is a
  one-time page-alignment artifact that the next KB of code takes back, and it drops `lib/assert.cyr`
  out of the `cyrius lib sync` closure so it silently freezes at the current pin — the exact stale-`lib/`
  failure mode 0.1.4 existed to fix.

### Added

- **`klug --help` now warns, on AGNOS builds only, that dumping the log to the console consumes
  the log — redirect instead (`run /bin/klug > /f.txt`).** fd 1 is a `VFS_DEVICE`, so klug's own
  `write(1, …)` takes `vfs_write`'s device arm → `dev_write` → `serial_dev_write` (agnos
  `core/devs.cyr`) → `kprint` → `klug_append`: every console-bound ring-3 byte is appended to the
  very ring `klug`#36 just read. The dump is up to `KLUG_RING_BYTES` and the kernel ring is exactly
  `KLUG_RING_BYTES`, so a console dump re-appends the whole log to itself — and while the ring is
  still short of full (a ~20 KB iron boot log) that *doubles* it, so the second dump wraps and takes
  the boot head with it. That is the one thing you were reading the log to find. A pipe is safe for
  the same reason the redirect is: a pipe fd takes `vfs_write`'s `VFS_PIPE` arm and never reaches
  `kprint`, so only grep's matched lines are console-bound — `klug | grep <pattern>`, which the help
  text has always recommended, was never the hazard; the bare dump is. Documented in `README.md`
  under a new "On AGNOS: redirect, don't dump" section.

  ⚠ The note itself is gated `#ifdef CYRIUS_TARGET_AGNOS` — the hazard is a property of the agnos
  console path and has no meaning against `/dev/kmsg`, so this entry alone changes only
  `build/klug_agnos`. (When it landed it left the host build byte-identical to 0.1.4's; the rest of
  0.1.5 changes both binaries, so that no longer holds for the release as a whole.)

  ⛔ This is a *warning*, not a fix, and it is deliberately not a substitute for one. The kernel
  could suppress the tap while `klug`#36's own output is being written; that is tracked agnos-side
  (`docs/development/state.md` OPEN, `roadmap.md`, and the `run /bin/klug > /f.txt` note already
  standing at `kernel/core/syscall.cyr:442-444`). Such a fix would settle *this tool*, not the
  property — any large console dump still ages the ring — and klug ships as a committed binary that
  `agnos/scripts/burn/stage-tools.sh` stages onto whatever kernel is on the box, including older
  ones. The comment above the block in `src/klug.cyr` says so, so the note is not dropped on the
  assumption that the kernel fix covers it.

## [0.1.4] — 2026-08-25 (cyrius 6.5.35, lib resync, CI unbreak)

### Fixed

- **CI and Release would have hard-failed the moment the pin moved — the bump and its fix ship
  together.** Both workflows hand-rolled the toolchain install, flattening the release tarball into
  `$HOME/.cyrius/{bin,lib}` with no `versions/` directory. Since cyrius **6.5.24** every verb resolves
  the `cyrius.cyml` pin against `$CYRIUS_HOME/versions/<pin>/lib` and hard-errors when that path is
  absent — `error: cyrius.cyml pins version 6.5.35 but it is not installed at …/versions/6.5.35/lib`,
  raised *before* anything compiles, so `build`, `build --agnos`, `test` and `lib sync` all die.
  Reproduced against the flat layout at the new pin; bisected as fine at 6.5.23, fatal from 6.5.24 on.
  It stayed green only because the old pin (6.2.24) predates the check. Both workflows now use the
  upstream `scripts/install.sh`, which lays out `versions/<ver>/{bin,lib}` + `current` and verifies the
  release SHA-256 — the recipe patra and abaco already use.
- **`warning: undefined function 'vec_get'` on every build**, host and agnos. `lib/fmt.cyr`'s variadic
  path (`fmt_printf`/`fmt_sprintf`/`fmt_float`) has called `vec_get` since before the old pin, but its
  header declares only `string.cyr` and `[deps].stdlib` never named `vec`. Harmless in practice — all
  three callers are dead code in klug — but a release that prints "undefined function" is a trap for
  whoever next touches `fmt`. `vec` is now declared; the warning is gone.
- **Nomenclature: the syscall is `klug`, not `klog`.** The kernel defines `klug_info`/`klug_warn`/
  `klug_err` (agnos `core/klug.cyr:60-62`) and the syscall table spells #36 `klug`; `klog_*` appears
  nowhere in the agnos kernel. Corrected across `src/klug.cyr`, `src/main.cyr`, `tests/klug.tcyr`,
  `README.md` and `release.yml`, including the user-visible error string.
- **The prose still said "16 KB" in five places** — 0.1.3 moved the value to 65536 but left the
  narration behind, which is the exact confusion 0.1.3 existed to end. Fixed in `src/klug.cyr` (module
  header + the `KLUG_RING_BYTES` comment three lines above `= 65536`), `src/main.cyr:12` (which
  contradicted its own next line), and `README.md` (×2). The dated 0.1.0–0.1.3 entries below are
  history and are left alone.
- `README.md` pointed at `agnos/scripts/stage-tools.sh`; the script is at
  `agnos/scripts/burn/stage-tools.sh`.
- `src/main.cyr`'s bare-call rationale cited a cyrius bug as live. 6.1.32 moved the agnos init-rsp
  capture to an entry-landing r15 park that precedes all gvar-init code, so the 0.1.1 workaround has
  been unnecessary since before the *old* pin. The code is unchanged — it is still correct and it is
  what the agnos exec path expects — but the comment no longer claims a fix that already landed.
- The CI test-step comment was stale in all three of its claims: bare `cyrius test` works, `cyrius
  tests` exists (and walks `tests/` recursively since 6.4.72), and neither is 6.0.x-gated.
- `src/klug.cyr` called `/dev/kmsg` "world-readable on modern Linux". The node is mode 0644, but
  `kernel.dmesg_restrict=1` — the systemd-distro default — makes `open()` return EPERM for non-root
  regardless. The comment now says so and the failure message names the two ways out (root, or
  `dmesg_restrict=0`) instead of implying the host is broken.

### Changed

- **cyrius toolchain pin 6.2.24 → 6.5.35.**
- **Vendored `lib/` resynced and re-shaped: a stale 97-file mirror → the 23-file `[deps].stdlib`
  closure**, produced by `cyrius lib sync` rather than by hand. The removed 74 files were never
  reachable from `src/` or `tests/`. Ten of them were stale by construction: `json`/`toml`/`cyml`/
  `csv`/`base64`/`bigint`/`u128` were carved into `lib/bayan.cyr` at cyrius **6.1.25** and
  `matrix`/`linalg` into `lib/ganita.cyr` at **6.1.26**, so klug was vendoring modules the toolchain
  had not shipped for four minor versions. The eleventh, `agnosys.cyr`, was a `cyrius distlib` bundle
  of agnosys **1.2.6** — never stdlib, never included, 330 KB of fossil.
- `[deps].stdlib` gains `vec` (see above). It is a pre-existing gap, not a 6.5.35 requirement.
- **The agnos read is now `sys_klug(buf, len)` instead of a raw `syscall(36, …)`.** cyrius 6.3.14 added
  `SYS_KLUG = 36` and the `sys_klug` wrapper to the agnos syscall peer expressly to retire raw numeric
  syscalls and the mis-dispatch class they invite; the constant is a literal alias for 36, so this is a
  rename, not a behaviour change (same binary size, and the wrapper is absent from the Linux peer,
  which keeps the `#ifdef CYRIUS_TARGET_AGNOS` guard honest).
- **CI now builds the `--agnos` target too.** For an agnos-first tool, gating only the host build meant
  an `--agnos` break could not surface until tag time, inside Release.

### Added

- `LICENSE` — GPL-3.0-only. The license was asserted in both `README.md` and `cyrius.cyml` but no
  license file was ever committed.

### Note for the agnos side

`build/klug_agnos` is regenerated and committed with this release, and that matters:
`agnos/scripts/burn/stage-tools.sh` auto-builds only its own in-tree rows, and deliberately **not**
sibling repos (each sibling pins its own cyrius). Without `--build` it stages whatever binary is
committed here — so the pin bump and lib resync only reach the agnos rootfs because the artifact was
rebuilt. For the same reason `build/` stays tracked; a `.gitignore` over it would silently break
staging.

## [0.1.3] — 2026-07-12 (64 KB ring)

### Changed

- **Ring read buffer 16 KB → 64 KB**, in lockstep with the agnos kernel ring (`core/klug.cyr`):
  `KLUG_RING_BYTES` 16384 → 65536 and `main.cyr` `klug_buf[2048]` → `[8192]`. The tool's buffer and the
  kernel ring MUST match — `klog#36` returns at most the tool's requested size, so a buffer smaller than
  the ring pulls only the tail.

### Fixed

- **The tool could only return the last 16 KB of the kernel log, losing the earliest boot lines.** The
  iron boot log outgrew 16 KB (the agnos GPU arc + full device enumeration + SMP push a clean boot to
  ~16–20 KB), so the kernel ring wrapped dmesg-style and the reader faithfully returned the wrapped
  tail — which read as "the log starts partway through / stops at the kybernet handoff." 64 KB holds the
  whole boot log ~3× over. The `tests/klug.tcyr` ring-size contract now pins 64 KB (it caught the
  kernel/tool mismatch, as designed). Requires the paired agnos kernel change (klug ring → 64 KB).

## [0.1.2] — 2026-06-19 (cyrius toolchain bump)

### Changed

- cyrius toolchain pin 6.1.14 → 6.2.24.

## [0.1.1] — 2026-06-08 (agnos argv fix)

### Changed

- cyrius toolchain pin 6.0.56 → 6.1.14.

### Fixed

- **agnos: command-line args (e.g. severity-lens flags) weren't seen.** Call `main` from a bare top-level statement (`_agnos_entry();`) instead of `var r = main();`. The latter runs `main` as a module-global initializer, *before* cyrius's init-stack capture, so `argc()`/`argv()` read 0/null. cyrius issue: agnos argv init-rsp capture.

## [0.1.0] — 2026-06-06 (the userland half of klug — a sovereign dmesg)

### Added

- **klug** — the userland reader for the AGNOS kernel log, completing the *Kernel Logs Unified Grep* subsystem: the kernel half (agnos `core/klug.cyr`, shipped 1.42.11–12) unifies all kernel output into one 16 KB ring buffer; this binary dumps that ring to stdout. Filtering past the severity lens stays the shell's job (`klug | grep panic`) — the kernel UNIFIES, GREP stays userland.
- **AGNOS-native** via the `klog`#36 read syscall (`cyrius build --agnos`): one read drains the full 16 KB ring (oldest→newest), written straight to stdout.
- **Dev-host dogfooding** on Linux: reads `/dev/kmsg` (O_RDONLY|O_NONBLOCK) so the tool runs + is testable off-target.
- **Severity lens**: `-w`/`--warn` (warnings + errors) and `-e`/`--err` (errors only), keyed off the kernel's `[I]`/`[W]`/`[E]` line prefixes (`klog_info`/`warn`/`err`). Unprefixed lines (boot output, raw `kprintln`) always show. `-h`/`--help` for usage.
- Built `--agnos` as a static ELF64 and **banked onto the agnos-fs `/bin`** via `agnos/scripts/stage-tools.sh`, runnable through the in-kernel recovery shell's `run /bin/klug` exec-from-disk path (validated on iron as item H5).
- Test harness (`tests/klug.tcyr`) pins the `klug_level_of` lens against the kernel's prefix contract + the 16 KB ring-size invariant; the I/O dump path is integration-tested via the agnos exec path.
