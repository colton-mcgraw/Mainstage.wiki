# Workspaces

A workspace is a top-level object used to orchestrate multiple projects, stages, and shared resources. Workspaces help teams manage related codebases, configurations, and assets in a unified manner.

## Concepts

- **Workspace:** a container for related projects and stages.
- **Entrypoint:** The first workspace defined in the script is the default entrypoint. The entrypoint can also be explicitly set via object attributes. E.g. `[entrypoint]`
- **Shared resources:** Items that multiple projects or stages can use.

## Typical layout

```mainstage
workspace NAME
{
    // Prefer to have variables defined at the top level for visibility
    variable "REGION" = "us-west-2";

    // Then add code to run at the workspace level
    projects = [
        project_a,
        project_b
    ];

    for project in projects
    {
        processing_stage(project, REGION);
    }
}
```

## Best practices

- Keep workspace-specific secrets out of the repository; provide `.env.example` files instead.
- Document workspace-level commands in a top-level `README.md` or `workspace/README.md`.
- Use consistent naming for projects and stages to make automation simpler.

## Example workflows

- Add a new project: create a directory under `projects/`, add project metadata, and document how to build/run it.
- Share media: put reusable images/audio in `media/` and reference them from projects using relative paths.

## See also

- `Projects.md` — project structure and metadata
- `Stages.md` — stage lifecycle and promotion
