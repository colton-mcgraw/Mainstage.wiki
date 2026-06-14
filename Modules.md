# Modules

Modules provide the functions a Mainstage script calls from expressions and
conditions. Bring one into scope with `import`, then call its methods through the
alias. Calls are validated during semantic analysis — an unknown module, unknown
method, wrong argument count, unrecognized keyword, or wrong literal type is reported
*before* anything runs.

```mainstage
import "env" as env;
import "git" as git;

let out     = env.get("OUT_DIR", default: "dist");
let version = git.tag(default: "0.0.0");
let sha     = git.sha(short: true);
```

Arguments may be positional or named (`name: value`); named arguments come after the
positional ones. For the full reference see
[`docs/MODULES.md`](https://github.com/colton-mcgraw/mainstage/blob/main/docs/MODULES.md),
or run `mainstage modules` to list everything available to a script.

### Signature notation

Method signatures are written in call form, e.g. `get(var: string, default?: string) -> string`.
A `?` marks an optional parameter; the type after `->` is the return type.

### Value types

| Type | Description |
| --- | --- |
| `string` | UTF-8 text. |
| `int` | 64-bit signed integer. |
| `bool` | `true` / `false`. |
| `list` | Ordered collection of values. |
| `fileset` | Files with path metadata (produced by `glob`). |
| `any` | Any value type. |

> Integer literals and the `int` type are first-class, but several built-in methods
> that return a count or size (`str.len`, `fs.size`, `time.unix`) return a **string**
> for stable interpolation output.

---

## Standard library

These modules are always registered (a plugin can never shadow one).

### Pure / read-only (no capability required)

| Module | Methods |
| --- | --- |
| **`env`** | `get(var, default?) -> string`, `has(var) -> bool` |
| **`git`** | `sha(short?: bool) -> string`, `tag(default?: string) -> string` |
| **`str`** | `upper`, `lower`, `trim`, `replace(s, from, to)`, `split(s, sep) -> list`, `join(parts, sep)`, `contains`, `starts_with`, `ends_with`, `len` |
| **`path`** | `join(base, child)`, `dir`, `base`, `stem`, `ext`, `with_ext(path, ext)`, `abs` |
| **`hash`** | `sha256(text) -> string`, `sha256_file(path) -> string` |
| **`fs`** | `exists`, `read(path) -> string`, `is_dir`, `is_file`, `size`, `list(path) -> list` (read-only — file *mutation* stays in the step layer) |
| **`json`** | `parse(text)`, `stringify(text)`, `get(text, "a.b.0")` — opaque-string form (values carried as serialized text) |
| **`time`** | `now() -> string` (RFC 3339), `unix() -> string`, `format(fmt) -> string` (ungated, but reads the wall clock — don't feed results into `inputs`/`outputs`) |

```mainstage
import "fs"   as fs;
import "json" as json;

let cfg   = fs.read("config.json");
let name  = json.get(cfg, "project.name");
let first = json.get(cfg, "features.0");   // array indices are path segments
```

### Side-effecting (capability required)

| Module | Methods | Capability |
| --- | --- | --- |
| **`shell`** | `run(command) -> string` (trimmed stdout; tokenized into argv like `$`, no shell) | `run` |
| **`http`** | `get(url) -> string`, `download(url, path) -> string` | `net` |

---

## Permissions & capabilities

Side-effecting modules are gated behind **capabilities**, and the granted set defaults
to **all-denied**. Grant a capability with a flag, a manifest entry, or both (they
combine as a union):

| Capability | Gates | Flag | Manifest |
| --- | --- | --- | --- |
| `run` | `shell` | `--allow-run` | `run = true` |
| `net` | `http` | `--allow-net` | `net = true` |

`--allow-all` grants both. The manifest lives in a `[permissions]` block of a
`plugins.toml` next to the script:

```toml
# plugins.toml
[permissions]
run = true
net = false
```

```sh
mainstage --allow-run run release    # grant `run` for this invocation
```

When a gated method is called without its capability, it fails with a diagnostic that
names both the flag and the manifest key needed to grant it.

---

## Custom modules

Need something the standard library doesn't cover? Write an external **[Plugin](Plugins)** —
an executable that speaks JSON over stdio and adds a module without recompiling
Mainstage. Once discovered, a plugin's methods are validated and called exactly like a
built-in's.

## Listing what's available

```sh
mainstage modules                 # uses main.ms in the current directory
mainstage modules -f script.ms    # point at another script
```

Gated modules (`shell`, `http`) are always listed; capabilities only affect whether a
method may be *called*, not whether it's shown.
