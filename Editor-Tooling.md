# Editor Tooling

Mainstage ships two developer-experience tools that share the language core, so editor
behavior never diverges from the command line:

- a **Language Server** (`mainstage lsp`) for diagnostics, completion, hover,
  signature help, navigation, and formatting in any LSP-capable editor; and
- a **formatter** (`mainstage format`) for canonical, comment-preserving style.

The full reference is
[`docs/TOOLING.md`](https://github.com/colton-mcgraw/mainstage/blob/main/docs/TOOLING.md).

---

## Language server

The server is a thin shell over the language core — it runs the same `parse` →
`analyze` pipeline and the same module registry the CLI builds, so completion, hover,
diagnostics, and validation match `mainstage` exactly. It speaks LSP over stdio.

### Features

| Capability | What it does |
| --- | --- |
| **Diagnostics** | Parse and semantic errors as you type, debounced; stale squiggles clear when the document becomes valid. |
| **Completion** | Module names inside `import "…"`; methods after `alias.` (as call snippets); `let` bindings, stage names, and `project.<field>` in expression positions. |
| **Hover** | Signature and return type for a method; the resolved form of an alias, `let` binding, stage, or `project.<field>`. |
| **Signature help** | The active parameter while typing inside a module call's `(…)`. |
| **Go-to-definition** | Jump to a `let`, an import alias, or a `<stage>.outputs` reference. |
| **Find references / highlight** | All uses of a stage or `let` binding. |
| **Document symbols** | An outline of pipelines, stages, and top-level `let` bindings. |
| **Formatting** | Whole-document formatting via the shared formatter. |

Document sync is full-document in V1; incremental sync and range formatting are not
yet implemented.

### Launching the server

```sh
mainstage lsp
```

The standalone `mainstage-lsp` binary is equivalent.

---

## Editor setup

### VS Code

Install the **Mainstage** extension from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=colton-mcgraw.mainstage)
or [Open VSX](https://open-vsx.org/extension/colton-mcgraw/mainstage) (or run
`code --install-extension colton-mcgraw.mainstage`). It needs no configuration once a
`mainstage` or `mainstage-lsp` binary is installed — it auto-discovers the server on
your `PATH` and in common install locations. Override discovery with the
`mainstage.server.path` setting.

### Neovim (built-in LSP)

```lua
vim.filetype.add({ extension = { ms = "mainstage" } })

vim.api.nvim_create_autocmd("FileType", {
  pattern = "mainstage",
  callback = function(args)
    vim.lsp.start({
      name = "mainstage",
      cmd = { "mainstage", "lsp" },
      root_dir = vim.fs.dirname(vim.fs.find({ "main.ms", ".git" }, { upward = true })[1]),
    })
  end,
})
```

### Helix

Add to `~/.config/helix/languages.toml`:

```toml
[[language]]
name = "mainstage"
scope = "source.mainstage"
file-types = ["ms"]
comment-token = "//"
language-servers = ["mainstage"]

[language-server.mainstage]
command = "mainstage"
args = ["lsp"]
```

### Any LSP client

Configure the command `mainstage lsp` (stdio — no port), language id `mainstage`, and
file match `*.ms`.

---

## Formatter

`mainstage format` rewrites a script to a single canonical style. It is built on a
trivia-preserving syntax layer, so **comments are never dropped**.

```sh
mainstage format [FILES...] [--check] [--stdout]
```

| Invocation | Behavior |
| --- | --- |
| `mainstage format` | Format `main.ms` in place. |
| `mainstage format a.ms b.ms` | Format each listed file in place. |
| `mainstage format --check a.ms` | Write nothing; exit non-zero if any file isn't formatted (prints which). |
| `mainstage format --stdout a.ms` | Print the formatted result without writing. |

The canonical style: four-space indentation, a single space around `=` and after `:`,
one field/step per line, blank lines between top-level items preserved (collapsed to
one), and conditions parenthesized only where precedence requires. The style is a fixed
point — `format(format(x)) == format(x)`.

### In CI

Run `--check` alongside your tests so unformatted code fails the build, the same way
`cargo fmt --check` does for Rust:

```yaml
- name: Check formatting
  run: mainstage format --check **/*.ms
```

### In the editor

The language server exposes the same engine through `textDocument/formatting`, so
"Format Document" produces output identical to `mainstage format`.
