# Project environments

Declare named software environments at the top of `project_config.yaml`.

```yaml
environment:
  model:
    venv: code/requirements.txt
  reporting:
    venv: code/requirements-charts.txt
```

Use one dependency document per environment. A single-item list remains readable.
For pip includes, use `-r` or `-c` inside the requirements document. A Conda
declaration uses `conda: code/environment.yaml`. To run in a prepared interpreter
use `environment: {system: {}}`.

The first environment is the primary worker interpreter. Ordinary functions
share it. A chart process may set `environment: reporting` to run in the
reporting environment. Declare all packages needed by each interpreter.

Managed Slurm bootstrap supports named venvs and checks compatibility before
installation. Use preinstalled mode for system or Conda environments. The
[platform bootstrap guide](https://github.com/local-minima-lab/expops-platform/blob/staging/docs/vfs.md#worker-local-environment-bootstrap-on-slurm)
covers prerequisites and the optional mounted wheel inputs.

The deployment's `expops.env` supplies environment variables. Python dependency
documents and deployment variables have separate roles. See the
[YAML reference](../project-structure/configuration.md#compute-fields).
