# Installation

Each release publishes prebuilt `mainstage` and `mainstage-lsp` binaries for Linux,
macOS, and Windows. Pick the channel that fits your platform.

After installing, verify it:

```sh
mainstage --help
```

---

## Install script (Linux / macOS)

Downloads the right binary for your platform and verifies its checksum:

```sh
curl -fsSL https://raw.githubusercontent.com/colton-mcgraw/mainstage/main/install.sh | sh
```

Set `MAINSTAGE_VERSION` to pin a release, or `MAINSTAGE_BIN_DIR` to change the install
location (default `~/.local/bin`).

## Cargo (any platform with Rust)

Requires Rust stable, edition 2024:

```sh
cargo install mainstage
```

## Homebrew (macOS / Linux)

```sh
brew install colton-mcgraw/tap/mainstage
```

## Windows (Scoop or winget)

```sh
scoop install mainstage
winget install colton-mcgraw.Mainstage
```

## Docker

The image's entry point is the CLI; mount your project at `/work`:

```sh
docker run --rm -v "$PWD:/work" ghcr.io/colton-mcgraw/mainstage run release
```

---

## Building from source

Requires Rust stable (edition 2024):

```sh
git clone https://github.com/colton-mcgraw/mainstage.git
cd mainstage
cargo build --release
```

The CLI binary is at `target/release/mainstage`. The workspace has three crates:

| Crate | Description |
| --- | --- |
| `core` | Parser, AST, semantic analysis, and evaluator. |
| `cli` | The `mainstage` CLI binary. |
| `lsp` | The `mainstage-lsp` language server. |

---

## Editor extension

For VS Code, install the **Mainstage** extension from the Marketplace or Open VSX — see
**[Editor Tooling](Editor-Tooling#vs-code)**. It auto-discovers the `mainstage lsp`
server, so no configuration is needed once the CLI is installed.

---

Next: head to **[Getting Started](Getting-Started)** to build your first pipeline.
