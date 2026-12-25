# klug

**klug** — the userland reader for the AGNOS kernel log. A sovereign `dmesg`.

klug is the *Kernel Logs Unified Grep* subsystem. The **kernel half** (the agnos
kernel's `core/klug.cyr`) unifies every line of kernel output — boot messages,
driver logs, leveled `klug_info`/`warn`/`err` — into one 64 KB ring buffer. This
**userland half** is the binary that dumps that ring to stdout.

The "grep" in the name is deliberate: klug *unifies and dumps*; filtering stays
the shell's job.

```sh
klug                  # dump the whole kernel log
klug -w               # only warnings and errors
klug -e               # only errors
klug | grep panic     # filter — grep is /bin/grep (kriya) on AGNOS
sudo klug -e          # Linux dev host: err-and-worse records from /dev/kmsg
```

## How it works

- **AGNOS** (native): the `klug`#36 syscall copies the kernel's klug ring into a
  64 KB buffer (oldest→newest; a smaller buffer would get the newest-N tail), and
  klug writes it to stdout. The syscall only ever copies the log ring, never other
  kernel memory. Everything a program prints on the console is in that ring too, so
  control bytes (all but newline and tab) are written as `\xNN`: see below.
- **Linux** (dev-host dogfooding): reads `/dev/kmsg` so the tool runs and is
  testable off-target. Records are dumped as the raw wire format the kernel
  hands out (`PRI,SEQ,TS,FLAG;msg`, plus ` KEY=VALUE` continuation lines on
  device records) — klug does not reformat. The whole log is dumped, however
  big. klug reads up to 2 MB ahead of what it writes, so a pager that sits on the first
  screen costs nothing while the log is no longer than that. A longer one streams (a
  1 MB ring's can be, if much of its text is not plain ASCII: each such byte takes four
  characters). When the box will not give klug 2 MB, it takes what it is given, down to
  its own 64 KB buffer. If the kernel overwrites records in the middle of the dump
  before klug reads them, klug carries on and says on stderr that the dump has a gap.
  If the log grows as fast as klug reads it, klug stops once it is 65,536 records past
  where the log ended when it started and the log has not gone quiet in 8 more looks,
  and says that. On a busy box
  `/dev/kmsg` can say "end of log" at a record that is still being written, with others
  behind it, so klug takes about 10 ms to make sure before it believes one. Since 0.2.0
  the severity lens works here too, off each record's syslog priority (below).

klug always runs. A kernel log reader is what you reach for when the box is already
sick, so it depends on as little of the box as it can:

- **Its flags** come off the initial stack, where the kernel put them, so they need no
  `/proc`, no free file descriptor and no heap. If that ever fails klug falls back on the
  standard library's own reader, and if that fails too it dumps the whole log, which holds
  everything a filter would have shown, and says on stderr that the flags were not applied.
- **The log** comes from `/dev/kmsg`. If that gives none — it cannot be opened (no `/dev`, as
  in a chroot, or no free file descriptor), or it is not the log (containers bind `/dev/null`
  over it) — klug reads it through `syslog(2)`, which needs none of that, nor `/proc`, only the
  privilege `/dev/kmsg` itself takes. The dump is then the kernel's `<pri>[time] msg` text
  instead of its records, stderr says so, and `-w`/`-e` read the same priority. It leaves out
  what a `dmesg --clear` hid, which `/dev/kmsg` does not. If klug cannot get the memory to be
  sure of all of it, you get the newest part, and stderr says that too.
- **Its output** can be a pipe or a terminal that another program made non-blocking. klug waits
  for room there, as it would on any other. When stderr is such an output, klug's notes wait a
  second at most.
- **Its memory** is 2.5 MB at most while it reads `/dev/kmsg`, and on a box that refuses it that much
  klug gets by on less, down to its 64 KB buffer. `syslog(2)` hands the log over in one piece, so
  there it is the size of the log. ⚠ A memory cgroup does not refuse, it kills: with less than that
  left in one, klug can end with nothing written.

klug fails for want of a log only when the kernel refuses both: usually an unprivileged run
under `kernel.dmesg_restrict=1`, or a container with no `/dev/kmsg` whose syscall filter blocks
`syslog(2)`. It says so and exits 1. (A filter that kills whoever calls `syslog(2)` kills klug there.
With a `/dev/kmsg` to read, klug never calls it.) With no `/dev/kmsg`, right after a `dmesg --clear`,
`syslog(2)`'s view is empty: klug then writes nothing, exits 0, and stderr says why. The exit code
stays honest about the dump, too: a read or a write that fails partway is also exit 1.

### The log cannot drive your terminal

Bytes in the kernel log are not all the kernel's. Any user puts some there by crashing under a
process name of their choice, and on AGNOS everything a program prints on the console lands there.
Sent to a terminal raw, four of them (`ESC ] 0 ;`) hide every line that follows. So klug passes no
control character on: `/dev/kmsg` escapes them as `\xNN` itself, klug does the same to `syslog(2)`'s
text, by the same rule (backslashes and non-ASCII included, so the two sources agree), and to the
AGNOS ring. There only control characters are touched, UTF-8's own (U+0080 to U+009F) among them, so
other UTF-8 comes through. A log without any is dumped byte for byte. This is for a terminal that
reads UTF-8. One set to an 8-bit character set can take half of a character for a control byte.

## The severity lens

On AGNOS `-w`/`-e` key off the `[I]`/`[W]`/`[E]` prefixes the kernel emits. Unprefixed
lines — boot output and raw `kprintln`, which is most of an AGNOS boot log — are level 0,
the same as `[I]`: they appear in the default dump, but `-w`/`-e` drop them. A panic banner emitted by raw `kprintln` carries no prefix, so
hunt one with `klug | grep -i panic`, not `klug -e`.

⚠ **On a production AGNOS kernel there are currently NO tagged lines at all.** The kernel's
`klug_info`/`klug_warn`/`klug_err` have three call sites and all three sit inside
`#ifdef EXEC_SELFTEST`, which is off in every shipping build — so `-w`/`-e` legitimately match
nothing. Since 0.1.6 klug says so on stderr rather than printing nothing and exiting 0, because
"no warnings" and "no lens" are otherwise the same output.

Since AGNOS 1.56.58 a line the kernel prints also starts with a Linux-style uptime field,
`[    4.123456] `, ahead of any severity tag. klug steps over it, so `-w`/`-e` work on prefixed
and unprefixed logs alike. Two limits to know:

- klug reads the **start** of a line. A kernel line that lands behind unfinished output, such as
  an idle shell's prompt, has no uptime field, and `-w`/`-e` do not see its tag. Lines the kernel
  puts straight into the ring, such as a program's fault report, have neither.
- The kernel does not decorate what a program prints, but a program can print the same bytes. The
  lens reads the log. It does not prove who wrote a line.

On the Linux dev-host path the lens reads each `/dev/kmsg` record's `PRI` field
instead: `PRI & 7` is the syslog level (0 emerg … 3 err, 4 warning, 5 notice, 6
info, 7 debug), so `-e` keeps level ≤ 3 and `-w` keeps level ≤ 4 — the same slice
`dmesg --level=emerg,alert,crit,err[,warn]` makes. Facility bits are ignored (a
userspace writer's `12,` is user.warning, still a warning). A ` KEY=VALUE`
continuation line has no priority of its own and inherits its record's, so
`klug -e` keeps an error's `SUBSYSTEM=`/`DEVICE=` context with the error. The
lenses never mix: klug knows which log it opened and never guesses from the bytes, so a
ring-3 program's `3,foo` on AGNOS is just a line, and a `[E]` inside a `/dev/kmsg`
message is just text. Reading `/dev/kmsg` needs root or `kernel.dmesg_restrict=0`;
without it klug says so on stderr and exits 1.

## Build

```sh
cyrius build src/main.cyr build/klug          # host (Linux, /dev/kmsg)
cyrius build --agnos src/main.cyr build/klug_agnos   # AGNOS (klug#36)
cyrius test tests/klug.tcyr                    # tests
cyrius fuzz fuzz                               # hostile logs against a model, byte for byte
cyrius bench benches/klug.bcyr                 # what a dump costs
```

The suite runs in-process on the host, through scripted readers, writers and a scripted
`syslog(2)`: the three lenses, the write loop under both targets' policies, the escapes, the
filter over a whole log, the `/dev/kmsg` drain, and what klug says on stderr. CI also runs both
binaries: the host one as root against the runner's real kernel log, once with `syslog(2)` forbidden
(`tests/nosyslog.cyr`), and the AGNOS one under `tests/agnosrun.cyr`, which answers its syscalls the
way AGNOS does.

On AGNOS, klug is staged onto the agnos-fs `/bin` via `agnos/scripts/burn/stage-tools.sh`
and run through the shell's exec-from-disk path.

## On AGNOS: redirect, don't dump

**Reading the log on the console writes it into the log again.** Redirect it:

```sh
klug > /f.txt                 # do this
klug                          # this puts the log into the log again
```

Every console-bound ring-3 byte is fed back into the klug ring: fd 1 is a
`VFS_DEVICE`, so a `write(1, …)` takes `vfs_write`'s device arm → `dev_write` →
`serial_dev_write` (`core/devs.cyr`) → `kprint_user` → `klug_append` — the very ring
`klug`#36 just read. So a console dump appends the log to itself, and later reads show
lines twice. It can cost boot lines, too: each control byte comes out as four characters,
so the copy of a log that holds many is longer than the 64 KB ring, and the oldest lines
are pushed out for good. The copy of a plain log is no longer than the log, and loses none.

A pipe is safe for the same reason the redirect is — a pipe fd takes `vfs_write`'s
`VFS_PIPE` arm and never reaches the console's, so only grep's matched lines are
console-bound:

```sh
klug | grep panic             # fine — only the matches hit the console
```

This is a kernel-side property, not a klug bug. agnos records it as unfixed by
decision (`docs/development/state.md`, since 1.56.48). Its fault path advises
`run /bin/klug > /f.txt` (`kernel/core/syscall.cyr`, `fault_kill_current`), which agnsh
refuses: its `run` takes no redirect. Type `klug > /f.txt`. `klug --help` repeats the
advice on AGNOS builds.

## License

GPL-3.0-only.
