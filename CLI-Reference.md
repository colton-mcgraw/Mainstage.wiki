# CLI Reference

The `mainstage` binary runs pipelines, inspects scripts, formats code, scaffolds
plugins, and hosts the language server.

By default, `run`, `watch`, `list`, `clean`, and the bare `mainstage` read `main.ms`
in the current directory. Pass `-f, --file <FILE>` to point at a different script.

---

## Commands

| Command | Description |
| --- | --- |
| `mainstage` | Run the `default pipeline`. Error if none is declared. |
| `mainstage run <name>` | Run a named pipeline. |
| `mainstage watch [name]` | Run the pipeline, then re-run it whenever its inputs change. |
| `mainstage list` | List all pipelines and their stages. |
| `mainstage modules` | List available modules and their method signatures. |
| `mainstage format [FILES...]` | Format scripts to canonical style (`--check` for CI, `--stdout` to preview). |
| `mainstage plugin new <name>` | Scaffold a working stdio plugin skeleton (`--lang python\|shell`). |
| `mainstage plugin check <path>` | Lint a plugin against the protocol before publishing. |
| `mainstage lsp` | Run the language server over stdio (for editor integration). |
| `mainstage parse <file>` | Print the parsed AST (debug tool). |
| `mainstage clean` | Clear the change-detection cache. |

---

## Output control

These global flags work with any command and may appear before or after it:

| Flag | Effect |
| --- | --- |
| `--dry-run` | Print the planned execution order (grouped into concurrency *waves*) and which stages would run or skip — without executing anything. |
| `-v, --verbose` | Print extra detail, including per-stage timings inline. |
| `-q, --quiet` | Suppress progress output; print only errors. |
| `--no-color` | Disable colored output (also honored via the `NO_COLOR` env var). |

Colored output is automatically disabled when stdout is not a terminal. Every run
prints a per-stage timing summary at the end, and errors are shown with a source
snippet and a caret pointing at the offending span.

---

## Capabilities

Side-effecting modules are denied by default and must be granted a capability before
they run (see **[Modules → Permissions](Modules#permissions--capabilities)**):

| Module | Capability | Grant |
| --- | --- | --- |
| `shell` (run external commands) | `run` | `--allow-run` |
| `http` (network requests) | `net` | `--allow-net` |

Grant both with `--allow-all`, or declare them per-project in a `[permissions]` block
of `plugins.toml`.

---

## Parallelism

Independent branches of a pipeline's stage dependency graph run concurrently. A stage
starts as soon as every stage it depends on has completed.

| Flag | Effect |
| --- | --- |
| `-j, --jobs <N>` | Cap how many stages run at once (default: the host core count). |
| `--jobs 1` | Force fully sequential execution with live, unbuffered step output. |

With more than one worker, each stage's terminal output is buffered and flushed as one
atomic block, so concurrent stages never interleave.

### Interruption

Pressing Ctrl-C (or sending `SIGTERM`) requests a graceful stop: the runner stops
launching new stages, lets in-flight stages finish, and writes the change-detection
cache atomically — so an interrupted run never leaves a corrupt `cache.json`. Completed
stages are recorded, so a re-run resumes where it left off.

---

See also: **[Editor Tooling](Editor-Tooling)** for `mainstage format` and `mainstage lsp`
details, and the **[Language Guide](Language-Guide)** for what scripts can express.
