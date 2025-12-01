# Semantics & Concepts

## Semantics in Mainstage

### Naming Conventions

- Use clear and descriptive names for workspaces, projects, and stages.
- Follow consistent casing (e.g., `camelCase`, `snake_case`) throughout your configurations. You may choose any convention, but be consistent. You can use alphanumeric characters and underscores. No spaces or special characters are allowed.
- Avoid using reserved keywords or special characters in names. The semantic analyzer will flag these as errors.

Here are some examples of valid and invalid names:

| Name               | Ok? | Reasoning                                                 |
|--------------------|-----|-----------------------------------------------------------|
| workspace_name     | [+] | Descriptive and clear                                     |
| Project1           | [+] | Simple and valid                                          |
| dev-stage          | [-] | Hyphens are not allowed; use underscores instead          |
| production stage   | [-] | Spaces are not allowed; use underscores instead           |
| 123project         | [-] | Cannot start with a number                                |
| import             | [-] | Reserved keyword                                          |

### Objects

The following section below will cover core concepts in greater detail. However, here is a brief overview of key objects and their attributes used in Mainstage:

| Object     | Description                                                |
|------------|------------------------------------------------------------|
| Workspace  | Container for orchestrating related projects and stages    |
| Project    | This object contains the members used to manage a project  |

Objects can have **optional** attributes to customize their behavior. For example, a `workspace` can have an `entrypoint` attribute to specify the default project to run. For more details, refer to the `Workspaces.md` and `Projects.md` files to see how these objects are structured and used, as well as their unique attributes.

```mainstage
[entrypoint]
workspace my_workspace
{
    ...
}
```

### Members

Members are the properties or settings defined within objects to configure their behavior. For example, a `project` object may have members like `name`, `entry`, and `port` to define its characteristics.

Some members are built-in and commonly used across different objects, while others may be specific to certain types of projects or stages. Here are some examples of common members:

| Member     | Description                                                |
|------------|------------------------------------------------------------|
| name       | The name of the project or workspace                       |

You can define custom members inside of an object to store additional metadata or configuration settings as needed. E.g., a `project` object might have a custom member like `repository_url` to store the URL of its source code repository.

```mainstage
project my_project
{
    name = "My Project";
    entry = "src/main.js";
    port = 8080;
    repository_url = "https://github.com/username/my_project";
    path = "./projects/my_project";
}
```

---

## Concept Overview

This section explains the core concepts and terminology used throughout Mainstage. Understanding these semantics will help you effectively use and contribute to the framework.

### Key Concepts

- **Workspace:** A collection of related projects and stages that share configurations and resources. Workspaces help manage complex setups involving multiple interdependent components.

- **Project:** A self-contained codebase with its own configuration, dependencies, and build process. Projects can represent applications, services, libraries, or tools.

- **Stage:** An environment where a project is deployed or run. Stages can represent different deployment targets (development, staging, production) or runtime contexts (local, cloud).


| Concept    | Description                                         | Example                          |
|------------|-----------------------------------------------------|----------------------------------|
| Workspace  | Container for related projects and stages          | `my_product_workspace`          |
| Project    | Self-contained codebase with its own config        | `engine_project`,`frontend_app`               |
| Stage      | Environment for deploying/running a project        | `compilation_stage`, `testing_stage`, `publish_to_remote_stage`      |
| Plugin     | Extension module for language/framework support    | `npm`, `pip`, `cargo`              |

### Language and Framework Support

- Mainstage is designed to be language-agnostic, supporting multiple programming languages and frameworks. Projects can be built using Node.js, Python, Rust, or any other language as long as the necessary build and runtime tools are available.

- Build tools and package managers (e.g., npm, pip, cargo) are used within projects to manage dependencies and automate build processes. To leverage these tools, ensure they are installed and configured correctly in your development environment. Then import the relevant plugin module for your language in the Mainstage script. E.g. `import "npm" as npm;`

### Relationships Between Concepts

- Workspaces contain multiple projects and define the overall structure and configuration for managing them.
- Projects are unique entities within a workspace, each with its own purpose and configuration.
- Stages are reusable code blocks that can be applied to multiple projects within a workspace.
- Plugins extend Mainstage's capabilities by adding support for specific languages, frameworks, or deployment targets.

## Next Steps

With a solid understanding of these core concepts, you can now explore how to set up and manage projects and stages within Mainstage.

[[ <- Getting Started ]](https://github.com/ColtMcG1/Mainstage/wiki/Getting-Started) | [[ Workspaces -> ]](https://github.com/ColtMcG1/Mainstage/wiki/Workspaces)