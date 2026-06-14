![Mainstage](https://github.com/colton-mcgraw/mainstage/raw/main/media/mainstage_logo_text.svg)

***

# Welcome to the Mainstage Wiki

**Mainstage** is a declarative build and automation language. Scripts describe
*what* to build and *how* stages relate to each other — the runtime determines the
execution order and skips stages whose inputs haven't changed.

Scripts use the `.ms` extension. A project declares **stages** (each with `inputs`,
`outputs`, and `steps`) and **pipelines** that group those stages into named entry
points. Inter-stage dependencies are resolved automatically from `<stage>.outputs`
references — no explicit `depends_on` needed.

```mainstage
import "git" as git;

project {
    name:    "my-app"
    version: git.tag()
}

let sources = glob("src/**/*.rs");

default pipeline dev {
    stages: [compile]
}

stage compile {
    inputs:  sources
    outputs: ["dist/my-app"]

    steps {
        $ cargo build --release
        copy "target/release/my-app" to "dist/my-app"
    }
}
```

```sh
mainstage               # run the default pipeline
mainstage run release   # run a named pipeline
mainstage list          # list pipelines and their stages
```

## Where to go next

- **[Getting Started](Getting-Started)** — install Mainstage and build your first pipeline.
- **[Language Guide](Language-Guide)** — the full model: `import` / `let` / `project` / `stage` / `pipeline`, expressions, steps, and failure handling.
- **[Modules](Modules)** — the standard-library modules, the capability model, and how to call them.
- **[Plugins](Plugins)** — extend Mainstage with external stdio plugins, no recompile required.
- **[CLI Reference](CLI-Reference)** — every command and flag.
- **[Editor Tooling](Editor-Tooling)** — diagnostics, completion, and formatting via the language server.
- **[Installation](Installation)** — every install channel for every platform.

## Status

Mainstage is in **Beta** — the language, runtime, editor tooling, and cross-platform
distribution are all in place. The authoritative references live in the main
repository under [`docs/`](https://github.com/colton-mcgraw/mainstage/tree/main/docs);
this wiki is a navigable companion to them.

If you see anything missing or incorrect, please
[open an issue](https://github.com/colton-mcgraw/mainstage/issues).

Thank you for trying Mainstage!
