# Velocodex Shell (`veloshell`)

An interactive, Python-like REPL for Velocodex built with the official
`cli` package and cross-platform ANSI output.

## Design

Velocodex is ahead-of-time compiled, so the shell keeps a **session source
file** and recompiles it on each submission:

| Layer | Role |
|---|---|
| `pkg:cli` | option parser (`--plain`, `--no-banner`, `--compiler`, `--session-dir`, `--help`, `--version`) |
| ANSI helpers | banner, colored prompt, colored error/panic output, `:vars` |
| `std:io` | byte-level stdin line reader that also detects EOF |
| compiler CLI | `velocodex mem` compiles to an image, maps it in memory and runs it (no `.exe`) |
| session state | declarations and assignments are persisted as module globals |

### REPL loop

1. Read one line from stdin (`velo> ` prompt).
2. A line ending with `:` starts a block; following lines are collected until
   a blank line (indented function bodies, `if`, `while`, `match`, ...).
3. The input is classified:
   - **declaration / assignment** (`dfn`, `struct`, `enum`, `const`, `import`,
     `pub`, `extern`, `let`, `var`, `x = ...`) is appended to the session and
     compiled + kept when the build succeeds;
   - **expression** (anything else) is wrapped in `println(...)` and compiled
     ephemerally, so it is printed without polluting the session;
   - one-off statements (`println(...)`, `assert(...)`) are compiled but not
     kept, avoiding repeated output on later turns.
4. `:vars` renders the current session source; `:reset` clears it; `:help`
   prints the command panel; `:quit` exits.

### Meta commands

```
:help    :history    :vars    :paste    :clear    :reset    :quit
```

- `:clear` / `:cls` clears the terminal screen (session stays).
- `:reset` clears the screen and the session source/globals.

The same names work without the leading colon for convenience (`help`,
`history`, `vars`, `clear`, `reset`, `quit`, plus `?`).

### History

Submissions are stored in a bounded in-memory list (last 200) and persisted
between runs at `~/.veloshell_history` (`USERPROFILE` on Windows, `HOME` on
Linux). Multiline blocks are stored with `\n` escapes.

- `:history` lists numbered entries
- `!!` reruns the last submission
- `!N` reruns history entry `N` (1-based)

### Multi-line prompt

When an input line ends with `:`, the shell shows a continuation prompt
`... ` and keeps reading lines until a blank line commits the block.

### Paste / one-shot script

`:paste` (or bare `paste`) enters paste mode. Type or paste any multi-line
script and finish with `:end` (or `.`) on its own line. The whole script is
compiled once through the in-memory AOT path on top of the current session and
is not persisted, so its output stays one-shot. A 29-line script runs in about
14 ms end-to-end through the shell.

## Build

```powershell
cd packages/veloshell
..\..\selfhost\velocodex.exe build src\main.velo -o ..\..\build\veloshell.exe
```

Dependency `cli` is resolved via `velo.toml` and pinned in `velo.lock`.

## Run

```powershell
.\build\veloshell.exe --compiler selfhost\velocodex.exe --plain
```

Pass `--compiler <path>` when `velocodex` is not on `PATH`. On Linux use the
`velocodex-linux-*` binary and omit `.exe`.

The session source/executable default to the platform temp directory
(`%LOCALAPPDATA%\Temp` on Windows, `/tmp` on Linux). Override it with
`--session-dir <dir>`.

## Known limits

- **Per-submission compile cost:** every submission recompiles the session.
  This is a deliberate trade-off: Velocodex compiles its whole self-hosted
  compiler (~50k lines) in roughly 700 ms, while a shell session is usually
  only a few dozen lines, so each line compiles in the low-millisecond range.
  Submissions now use the compiler's in-memory AOT loader (`velocodex mem`),
  so no `.exe` is written and no second process is spawned. Measured on the
  dev machine (Windows x64): shell startup `--version` ~6 ms, a
  single-expression session ~7 ms, direct `velocodex mem` one-shot ~7 ms, and
  a 29-line session entered as 16 separate submissions ~92–134 ms (down from
  ~305 ms with file-based build + spawn), while the same 29-line script run
  through `:paste` as one submission takes ~14 ms end-to-end. A single Python
  3.11 run of the same script is ~27 ms, so one-shot paste is faster than
  Python and many separate submissions can remain slower, while multi-second
  programs will pay the compile cost again on every new line that depends on
  them.
- State is the session source: `var` globals persist, but an expression line
  is not stored. Assignments that depend on previous ephemeral effects (for
  example repeated `x = x + 1`) replay from the persisted source.
- Blocks are collected line by line until a blank line; arrow-key cursor
  editing and inline history recall are not implemented (use `:history`,
  `!!`, and `!N`).

## Example session

```text
velo> 1 + 2
3
velo> let x = 10
velo> x * 3
30
velo> dfn sq(n: Int) -> Int:
      return n * n

velo> sq(7)
49
velo> :quit
```
