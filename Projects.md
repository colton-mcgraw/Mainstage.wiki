# Projects

A project is a self-contained codebase, configuration, and assets that implement one feature, service, or product component. Projects live inside a workspace and should be easy to build, test, and run independently.

## Core elements

- `src/` or `lib/`: source code
- `tests/`: unit and integration tests
- `package.json` / `pyproject.toml` / `Cargo.toml`: language-specific metadata
- `README.md`: quick start and developer guidance
- `.env.example` or other config examples

## Metadata and discovery

- Use a consistent `project.yml` or `project.json` at the project root when automation needs to discover project properties (name, entrypoint, ports).

Example `project.yml`:

```yaml
name: project-a
entry: src/main.js
port: 8080
```

## Recommended workflows

- Local dev: document `npm run dev`/`make dev`/`python -m` steps in `README.md`.
- Tests: provide a single `npm test` or `make test` command to run the test suite.
- CI: keep CI config in the repo root and document required secrets/permissions.

## Packaging and distribution

- Describe how to build and package artifacts (container image, ZIP, wheel), and where to publish them.

## See also

- `Workspaces.md`
- `Stages.md`
