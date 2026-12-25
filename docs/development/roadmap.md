# klug — Roadmap

This file lists open work only. Shipped history lives in [`../../CHANGELOG.md`](../../CHANGELOG.md).

## Adopting cmdit (CLI parsing)

Surveyed against cmdit 1.2.6. Its next tag, `1.3.0`, has the same API.
This is demand-gated, not a forced sweep, and the **verdict is no
migration today**. klug's whole CLI is three exact-match bool flags in a
20-line loop (`main` in `src/main.cyr`). cmdit would delete about ten of those
lines. In exchange it would add a dependency, a mandatory `--version`, and
five edge-case behavior changes and a heap. That is a poor trade on a tool whose rule
is "flags are rejected, never ignored".
Revisit if klug grows a value flag (a `--level LEVEL` is a `cmdit_enum`).

Site map:

- The `klug_args_open` + `klug_argc()`/`klug_argv(i)` walk → `cmdit_parse(h)`
  on `cmdit_new("klug")`. klug's own stack reader has to stay underneath: it
  is what works with no `/proc`, no heap and no free fd.
- `-h`/`--help` → cmdit's auto help. On `CMDIT_HELP`, call the existing
  `klug_usage()`. It must stay: it prints to stdout with per-target text and
  exits 1 when it cannot, CI's Smoke steps assert that, and
  `cmdit_help`/`cmdit_help_flags` write fd 2.
- `-w`/`--warn` and `-e`/`--err` → two `cmdit_bool`s.
- Unknown options and any positional currently get `klug_err_line` on fd 2
  and exit 2. Map that to `CMDIT_RESULT_ERR` plus
  `cmdit_require_positionals_max(h, 0)`, printing the same line.
  `CMDIT_EXIT_USAGE` is already 2.
- klug has no `--version`, env fallback, int or str flag, or verb.

What a swap changes (each needs a decision, not a default):

- [ ] ⛔ `cmdit_new` calls `alloc()`, and `alloc_init` exits when it gets no
  memory. klug would then stop before it had read a byte on a box with no heap,
  which is the bug 0.3.2 fixed. cmdit needs caller-supplied storage first.
- [ ] `-e -w` is WARN today because the last flag wins. cmdit records no
  order between two bools, so the caller has to choose a precedence.
- [ ] `--` exits 2 today. cmdit consumes it, so `klug --` would become the
  unfiltered dump.
- [ ] `--err=0` exits 2 today. cmdit ignores a bool's value and would
  apply the lens (cmdit `src/cmdit.cyr:569`). The stdlib parser rejects
  this case (`FLAG_ERR_UNEXPECTED_VALUE`), but cmdit does not. That gap
  should close upstream first.
- [ ] `-h --bogus` prints help and exits 0 today, because `-h` returns
  mid-loop. cmdit scans the whole argv first, so it would exit 2.
- [ ] `--version` exits 2 today. cmdit always registers it; only `-V` can
  be dropped, with `cmdit_version_short(h, 0)`. klug would then need a
  `klug X.Y.Z` literal, and nothing checks that against `VERSION`
  (`release.yml` checks only the tag).

If it happens:

- [ ] `cyrius.cyml`: `"args"` and `"io"` are already in `[deps].stdlib`,
  and there is no `"flags"` entry to drop. Add:

  ```toml
  [deps.cmdit]
  git = "https://github.com/MacCracken/cmdit.git"
  tag = "1.3.0"
  modules = ["dist/cmdit.cyr"]
  ```
- [ ] Tests: none to migrate. `tests/klug.tcyr` and `fuzz/klug.fcyr` include
  only `src/klug.cyr`, so `main` runs in CI's two Smoke steps and nowhere else.
- [ ] Bar: both Smoke steps must stay green: `--help` on stdout with exit 0,
  `--bogus` (alone and as a second flag) with exit 2 and an empty stdout, the
  last flag winning, and the `ulimit -v` rows, which a parser that allocates
  fails. Add the cases above as new rows.

See cmdit's `README.md` (API) and `docs/development/roadmap.md` (v2
backlog). kii (`src/cli.cyr`) and anuenue (`src/main.cyr`) are the worked
migrations.

### Update — cmdit 1.3.1 (2026-10-14)

cmdit 1.3.1 rejects a bool given `=value` with
`CMDIT_ERR_UNEXPECTED_VALUE`, so `klug --err=0` would stay a parse error
under cmdit instead of applying the lens. That removes the `--err=0` item
from the list above, leaving four behavior changes. 1.3.1 also keeps
positionals past the 128th instead of dropping them silently; klug
rejects positionals anyway. The verdict stands: no migration until klug
grows a value flag. If it does, pin `tag = "1.3.1"`.
