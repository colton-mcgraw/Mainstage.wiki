# Language Guide

This page is the conceptual reference for the Mainstage language. For the exhaustive
syntax reference (including the formal EBNF grammar), see
[`docs/GRAMMAR.md`](https://github.com/colton-mcgraw/mainstage/blob/main/docs/GRAMMAR.md)
in the repository.

Mainstage scripts use the `.ms` extension. A script is a sequence of top-level items
in any order, with one rule: an `import` must appear before anything that references
the imported module.

**Contents**

- [Top-level items](#top-level-items)
- [`import`](#import) · [`let`](#let) · [`project`](#project) · [`stage`](#stage) · [`pipeline`](#pipeline)
- [Expressions](#expressions)
- [Conditions](#conditions)
- [Steps](#steps)
- [Failure handling](#failure-handling)
- [Built-in variables](#built-in-variables)

---

## Top-level items

| Item | Purpose |
| --- | --- |
| `import` | Bring a module into scope under an alias. |
| `let` | Declare a named, immutable value. |
| `project` | Project metadata (`name`, `version`, …). |
| `stage` | A unit of work: `inputs`, `outputs`, and `steps`. |
| `pipeline` / `default pipeline` | A named entry point grouping stages. |

Comments are line comments beginning with `//` and running to the end of the line.
There are no block comments. The trailing semicolon is **required** on `import` and
`let`, and optional on the block constructs (`project`, `stage`, `pipeline`).

---

## `import`

Brings a module into scope under an alias. The module name is a **string literal**, so
it isn't bound by identifier rules — that's what lets namespaced plugins use a `/`
(e.g. `"acme/lint"`). The alias is a plain identifier.

```mainstage
import "env" as env;
import "git" as git;
import "acme/lint" as lint;   // an external plugin
```

See the **[Modules](Modules)** page for the built-in modules and **[Plugins](Plugins)**
for adding your own.

---

## `let`

Declares a named value. Values are immutable, evaluated once at load time in
declaration order. Forward references (using a binding declared later) are not allowed.

```mainstage
let version = "1.0.0";
let out     = env.get("OUT_DIR", default: "dist");
let target  = if platform == "windows" {
    "x86_64-pc-windows-msvc"
} else {
    "x86_64-unknown-linux-gnu"
};
```

---

## `project`

Declares project metadata as key-value fields (commas between fields are optional).
Fields are accessible anywhere via `project.<field>`.

```mainstage
project {
    name:        "my-app"
    version:     "1.0.0"
    description: "A cross-platform build example"
    author:      "Colt McGraw"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Project name. |
| `version` | `string` | No | Semantic version string. |
| `description` | `string` | No | Short description. |
| `author` | `string` | No | Author name and optional contact. |

---

## `stage`

A stage defines what files it consumes (`inputs`), what it produces (`outputs`), and
the `steps` to run. It is the fundamental unit of work — **not** a deployment
environment like "staging" or "production".

```mainstage
stage compile {
    inputs:  sources
    outputs: ["target/${target}/release/my-app"]

    steps {
        $ cargo build --release --target ${target}
    }

    on_failure {
        delete "target/"
    }
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `inputs` | `fileset` / `list` | No | Files this stage consumes. Drives change detection. |
| `outputs` | `list` | No | Paths this stage produces. Drives change detection. |
| `allow_failure` | `bool` | No | If `true`, a failure here won't stop the pipeline. |
| `steps` | block | No | Ordered steps to execute. |
| `on_failure` | block | No | Steps to run if this stage fails. |

**Dependency resolution.** If a stage's `inputs` reference another stage's `outputs`
(e.g. `compile.outputs`), the runtime runs that stage first automatically. No explicit
`depends_on` is needed — the dependency graph is built from these references.

**Change detection.** Before running a stage, the runtime hashes all `inputs`. If the
hashes match the previous run *and* every declared `outputs` path still exists, the
stage is **skipped**. A stage with no `inputs`/`outputs` always runs; a stage with no
`steps` is valid and acts as a grouping node in the dependency graph.

---

## `pipeline`

A pipeline is a named entry point that selects which stages participate. The `default`
modifier marks the pipeline that runs when `mainstage` is invoked with no arguments —
at most one `default pipeline` may exist (a second is a parse error).

```mainstage
default pipeline dev {
    input:  glob("src/**")
    stages: [compile]
}

pipeline release {
    input:  glob("src/**")
    stages: [compile, lint, test, package, deploy]

    on_failure {
        $ slack-notify "Release failed at ${failed_stage}"
    }

    on_success {
        $ slack-notify "Released ${project.version}"
    }
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | `fileset` | No | The root file set that triggers the pipeline. |
| `stages` | `list` | Yes | The stage names included in this pipeline. |
| `on_failure` | block | No | Steps to run if any stage fails. |
| `on_success` | block | No | Steps to run after all stages succeed. |

Pipelines are independent entry points — they are not chained. Stage *definitions* are
shared across pipelines, but each pipeline invocation runs its stages independently.

---

## Expressions

Expressions appear on the right of `let` bindings, as field values, and in step
arguments.

| Form | Example |
| --- | --- |
| String literal | `"hello"` |
| String interpolation | `"dist/${project.name}-${project.version}.tar.gz"` |
| Integer literal (`i64`) | `let retries = 3` · `let offset = -5` |
| Boolean literal | `true` · `false` |
| List literal | `["dist/app", "dist/app.sha256"]` |
| Glob → fileset | `glob("src/**/*.rs")` · `glob("a/**", "b/**")` |
| Conditional (`if/else`) | `if platform == "windows" { "..." } else { "..." }` |
| Module call | `env.get("OUT_DIR", default: "dist")` · `git.sha(short: true)` |
| Stage output reference | `compile.outputs` |

A few notes:

- **Interpolation vs. exec.** `${expr}` inside a string is interpolation; a leading
  `$` at the start of a step is the exec operator. They're distinct by position.
- **`glob`** is evaluated at runtime, relative to the script's directory, and returns
  a *fileset* whose items expose `.path`, `.name`, `.stem`, `.ext`, and `.dir`.
- **`if/else` as an expression** requires the `else` branch, and both branches must
  produce the same type. It can appear anywhere a value is expected — including a
  `stages:` list.
- **Module-call arguments** may be positional or named (`name: value`); named ones
  come after positionals. Calls are validated at analysis time.
- **`<stage>.outputs`** has type `list` and creates an implicit dependency on that
  stage.

---

## Conditions

Conditions appear in `if` expressions and `if` steps. They are short-circuit
evaluated; `and` binds more tightly than `or`; use parentheses to group.

| Syntax | Meaning |
| --- | --- |
| `env("VAR")` | True if the environment variable is set. |
| `env("VAR") == "value"` | True if the variable equals the string. |
| `env("VAR") != "value"` | True if it does not equal the string. |
| `platform == "windows"` (or `"linux"`, `"macos"`) | OS test. |
| `platform != "windows"` | Negated OS test. |
| `!<condition>` | Negation. |
| `<condition> and <condition>` | Logical AND. |
| `<condition> or <condition>` | Logical OR. |

```mainstage
if env("CI") and (platform == "linux" or platform == "macos") {
    $ ./scripts/upload.sh
}
```

---

## Steps

Steps appear inside `steps { }`, `on_failure { }`, and `on_success { }`, and run in
declaration order.

### `$` — execute a program

Runs a program **directly, not through a shell**. The line is tokenized into argv
(after interpolation); the first token is the program, resolved on `PATH`. Quote
tokens containing spaces.

```mainstage
$ cargo build --release
$ tar -czf "${outputs[0]}" dist/
```

### File operations

```mainstage
copy assets to "${out}/assets/"          // copy a file/dir/fileset; makes the dest dir
move "target/release/app" to "dist/app"  // move a file or directory
mkdir "${out}/assets/"                    // create the full directory tree
delete "target/"                          // recursive remove; no error if absent
write "${out}/VERSION" content: "${project.version}"   // write a string to a file
```

### `if` / `else` — conditional steps

The `else` branch is optional in step context.

```mainstage
steps {
    if platform == "windows" {
        $ cargo build --release --target x86_64-pc-windows-msvc
    } else {
        $ cargo build --release
    }
}
```

### `for` — iterate a fileset

Runs the body once per file, exposing the file's metadata properties.

```mainstage
steps {
    mkdir "obj/"
    for file in inputs {
        $ gcc -c "${file.path}" -o "obj/${file.stem}.o"
    }
}
```

| Property | Description | Example |
| --- | --- | --- |
| `file.path` | Path relative to the script directory | `"src/main.rs"` |
| `file.name` | Filename with extension | `"main.rs"` |
| `file.stem` | Filename without extension | `"main"` |
| `file.ext` | Extension without the dot | `"rs"` |
| `file.dir` | Parent directory | `"src"` |

---

## Failure handling

### Stage-level `on_failure`

Runs if and only if that stage's steps fail. Used for local cleanup and diagnostics —
it always runs on failure and is never cancelled.

```mainstage
stage test {
    inputs: sources
    steps { $ cargo test }
    on_failure {
        $ cargo test -- --nocapture
    }
}
```

### Pipeline-level `on_failure` / `on_success`

Declared on a `pipeline`. `on_failure` runs once after the failing stage's own
`on_failure` completes; `on_success` runs after every stage succeeds. The variable
`failed_stage` is bound inside `on_failure`.

### `allow_failure`

`allow_failure: true` on a stage treats a failure there as a success: downstream
stages aren't cancelled and the pipeline's `on_failure` isn't triggered. Useful for
non-blocking checks like linting.

### Propagation rules

1. A failed stage cancels every stage that depends (directly or transitively) on its
   outputs. Unrelated stages keep running.
2. `allow_failure: true` stages count as succeeded — their outputs are valid and
   downstream stages proceed.
3. A stage's `on_failure` always runs when that stage fails.
4. The pipeline `on_failure` runs once, after all stage-level `on_failure` blocks.
5. If several stages fail (possible under parallel execution), `failed_stage` is the
   first to fail in declaration order.

---

## Built-in variables

Available throughout a script without import:

| Name | Type | Description |
| --- | --- | --- |
| `platform` | `string` | `"windows"`, `"linux"`, or `"macos"`. |
| `project.name` / `.version` / `.description` / `.author` | `string` | The `project` block fields. |

Inside step blocks, these context variables are also in scope:

| Name | Available in | Description |
| --- | --- | --- |
| `inputs` | stage steps | The resolved fileset for the stage's inputs. |
| `outputs` | stage steps | The declared output paths (indexable, `outputs[0]`). |
| `failed_stage` | pipeline `on_failure` | The name of the stage that failed. |

---

See also: **[Modules](Modules)** · **[Plugins](Plugins)** · **[CLI Reference](CLI-Reference)**.
