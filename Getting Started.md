
# Getting Started

![Mainstage](https://github.com/ColtMcG1/Mainstage/raw/nightly/media/mainstage_logo_text.svg)

Welcome to Mainstage. This guide helps you set up Mainstage locally, run a quick example, and find common resources.

**Who this is for:** Developers and contributors who want to run or develop Mainstage locally.

**What you'll need:**

- **OS:** Windows, macOS, or Linux (instructions show PowerShell/Windows examples where relevant).
- **Tools:** `git`, a modern Node/Python/Rust runtime if the project uses them (see project docs), and any platform-specific dependencies listed in repo docs.

## Prerequisites

- Install Git: [https://git-scm.com/](https://git-scm.com/)
- Make sure you have the runtime(s) required by Mainstage (check the repository `README.md` for exact versions).
- Optional: An editor such as VS Code.

## Clone the wiki or repository

If you want the full project (not just the wiki), clone the main project repository. Example:

```powershell
git clone https://github.com/ColtMcG1/Mainstage.git
cd Mainstage
```

- For the latest stable release, use the [main branch](https://github.com/ColtMcG1/Mainstage/tree/main) or check out a specific tag.
- For the latest stable development snapshot, use the [development](https://github.com/ColtMcG1/Mainstage/tree/development) branch.
- For the latest development versions, use the [nightly](https://github.com/ColtMcG1/Mainstage/tree/nightly) branch.

To work with the wiki files (this repo), you can clone this wiki repository instead:

```powershell
git clone https://github.com/ColtMcG1/Mainstage.wiki.git
cd Mainstage.wiki
```

## Quick Start — run locally (example)

1. Open the project in your editor (for example, VS Code).
2. Build the projects:

    - Core

    ```powershell
    cd core
    cargo build --release
    cd ..
    ```

    - CLI Tool

    ```powershell
    cd cli
    cargo build --release
    cd ..
    ```

3. Run the CLI tool with an example command:

    ```powershell
    cd cli
    ./target/release/mainstage --help
    cd ..
    ```

## Working with Media and Plugins

- Media assets are stored in the `media/` folder.
- For default plugins, check the `plugins/` folder. For custom plugins, follow the plugin development guide in the [wiki](https://github.com/ColtMcG1/Mainstage.wiki/wiki/Plugin-Development), or check the `docs/plugins.md` file.

## Troubleshooting

- If a dependency fails to install, confirm your runtime versions and re-run the install steps.
- Check the project issues for known problems or open a new issue with logs and system details.

## Contributing

- Found a typo in the wiki? Edit the page and open a PR against `Mainstage.wiki`.
- For code contributions, fork the main repository, create a feature branch, and open a [PR](https://github.com/ColtMcG1/Mainstage/pulls) with a clear description and any tests.

## Where to get help

- Open an [issue](https://github.com/ColtMcG1/Mainstage/issues) in the main repository for bugs or feature requests.
- For documentation issues in the wiki, open an issue in `Mainstage.wiki` or file a PR that fixes the problem.

## Next

[[ Semantics & Concepts -> ]](Semantics.md)

---

Thank you for trying Mainstage!
