# Plugins

A **plugin** adds a module to Mainstage — new methods callable from `.ms` scripts —
without recompiling the interpreter or forking the project. A plugin is just an
executable that speaks a small newline-delimited JSON protocol over stdio, so you can
write one in any language that can read stdin, write stdout, and handle JSON.

The full authoring guide is
[`docs/PLUGINS.md`](https://github.com/colton-mcgraw/mainstage/blob/main/docs/PLUGINS.md);
this page summarizes it.

---

## Quick start

Scaffold a working plugin with `mainstage plugin new` — the skeleton already answers
`describe` and a sample call, and passes validation immediately:

```sh
mainstage plugin new acme/lint            # Python skeleton (default)
mainstage plugin new acme/lint --lang sh  # POSIX-shell skeleton
```

Then lint it against the protocol before publishing:

```sh
mainstage plugin check lint/lint.py
# ok: plugin conforms to the protocol
```

`plugin check` is read-only — it sends `describe` but never `call`, so it never
triggers your plugin's side effects, which makes it safe in CI.

---

## The protocol

The host writes **one request line** and reads **exactly one response line**. The
process is spawned once (when the module loads), kept alive for the whole run, reused
for every call, and told to exit when stdin closes. There are two operations.

**`describe`** — sent once at load time so Mainstage learns the module's name and
method signatures. Those signatures feed semantic analysis, so plugin calls are
validated *before* the pipeline runs, exactly like built-ins.

```json
→ {"op":"describe"}
← {"name":"greet","methods":[
     {"name":"hello","params":[{"name":"name","type":"string","required":true}],"returns":"string"}
   ]}
```

**`call`** — sent for each invocation with already-evaluated arguments. Return
`{"ok": …}` on success or `{"err": "<message>"}` on failure (the message surfaces as
an evaluation error with the call's source span).

```json
→ {"op":"call","method":"hello","args":[{"value":{"type":"string","value":"World"}}]}
← {"ok":{"type":"string","value":"hello, World"}}
```

Every value is an internally-tagged object `{"type": <tag>, "value": <v>}`, where
`type` is `string`, `int`, `bool`, `list`, or `fileset`. **Flush stdout after every
response** — buffered output deadlocks the host. Write diagnostics to **stderr**;
stdout carries only protocol lines.

---

## Naming & namespacing

A module name is the string in `import "<name>" as <alias>;`.

- **Unscoped** names (`greet`) are fine for local, single-project plugins.
- **Namespaced** names — `<owner>/<tool>`, e.g. `acme/lint` — are recommended for
  anything you publish. Each `/`-separated segment must be a valid identifier.

The standard-library names (`env`, `git`, `str`, `path`, `hash`, `fs`, `json`,
`shell`, `http`, `time`) are **reserved** — a plugin can never shadow one; discovery
silently skips a plugin that tries, and `plugin check` warns you first.

---

## Registering & discovery

For a given script, plugins are discovered in this order — **built-ins always win**:

1. **Directory** — executables under `.mainstage/plugins/`. Nested paths form
   namespaced names: `.mainstage/plugins/acme/lint` → module `acme/lint`. On Unix the
   file needs its execute bit (`chmod +x`).
2. **Manifest** — a `plugins.toml` next to the script. Directory entries win on a
   name conflict.

```toml
# plugins.toml
[plugins]
greet = "greet.py"
"acme/lint" = "bin/lint"
```

Because `.mainstage/` is conventionally git-ignored, declare any plugin you want under
version control through `plugins.toml`. Once registered, import it like any other
module:

```mainstage
import "acme/lint" as lint;

let issues = lint.check("src");
```

---

## Versioning & publishing

Treat your method signatures as a public API and follow
[SemVer](https://semver.org): a **minor** adds a method or an optional parameter, a
**major** removes/renames a method or changes a return type. Prefer additive changes.
A good published plugin ships a README documenting each method, the registration
snippet above, a `plugin check` step in CI, a license, and a version tag.

To make a plugin discoverable, add it to the community index — see
[`docs/PLUGIN_INDEX.md`](https://github.com/colton-mcgraw/mainstage/blob/main/docs/PLUGIN_INDEX.md).

---

## Reference examples

Runnable, validated reference plugins live under
[`examples/plugins/`](https://github.com/colton-mcgraw/mainstage/tree/main/examples/plugins):

- **`greet`** — the minimal one-method plugin.
- **`wordcount`** — multiple methods, the `int` return type, file I/O, and structured
  `err` reporting.

See also the **[Modules](Modules)** page for the built-in standard library.
