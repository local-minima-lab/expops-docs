# Creating a Project

You can create a new ExpOps project either from scratch or using a template.

## Create from Template

Templates provide a pre-configured project structure with example code:

```bash
expops create my-project --template sklearn-basic
```

You can also create *in the current directory* (project name inferred from the folder name):

```bash
mkdir my-project && cd my-project
expops create --template sklearn-basic
```

Available templates:

- `mounted-basic` for a small streamed input and report
- `sklearn-basic`: Runnable project skeleton with a tiny sklearn model
- `premier-league`: Comprehensive ML project with cluster config and dynamic charts

See the [Templates](../project-templates/available-templates.md) section for more details.

## Create from Scratch

To create a new project without a template:

```bash
expops create my-project
```

This creates a minimal project structure that you can customize.

You can also create *in the current directory* (project name inferred from the folder name):

```bash
mkdir my-project && cd my-project
expops create
```

## Configure and check the project

A template creates the [project layout](../project-structure/overview.md) and both
YAML files. For a blank project, supply your own files using the
[YAML reference](../project-structure/configuration.md). From the project directory run

```bash
expops validate
expops run --local
```

Set shared [storage providers](../advanced/backends.md) in the compute document
if another machine needs to observe runs or fetch reports.
