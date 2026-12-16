# Quick start

From the current `expops-platform` checkout, activate a Python virtual environment
and install the working tree. An older published release may lack these commands.

```bash
python -m pip install -e .
expops create demo --template mounted-basic
cd demo
expops validate
expops run --local
expops run --local
```

The first run trains, evaluates and publishes a report. The second can reuse
all three processes. Open `configs/project_config.yaml` to see the graph and
`configs/compute_config.yaml` to locate the cache, metadata and report. On
Windows, set `MLOPS_WORKSPACE_BASE_DIR` to a writable folder if needed.

Read the [YAML reference](../project-structure/configuration.md) for a complete
configuration pair or [choose another template](../project-templates/available-templates.md).
