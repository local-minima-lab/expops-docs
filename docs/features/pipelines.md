# DAG Pipeline Execution

ExpOps uses NetworkX to represent and execute ML pipelines as directed acyclic graphs (DAGs) at the process level.

## Pipeline Definition

Pipelines are defined in `configs/project_config.yaml` under `experiment.pipeline` using two main components:

### 1. Process Adjacency List (`process_adjlist`)

Defines the DAG structure as a multi-line string (NetworkX adjacency list format):

```yaml
scripts:
  main: code/src/model.py
  reporting: code/src/plot_metrics.py
experiment:
  pipeline:
    process_adjlist: |
      feature_engineering preprocess
      preprocess train_model
      train_model evaluate_model
      evaluate_model plot_metrics
    processes:
      - {name: feature_engineering}
      - {name: preprocess}
      - {name: train_model}
      - {name: evaluate_model}
      - {name: plot_metrics, type: chart, code: reporting.plot_metrics}
```

Each line defines edges: the first token is the source process, each subsequent token is a direct consumer. The runner also accepts `depends_on: [upstream]` on a process. It merges these edges, rejects cycles and reports unknown dependencies. Use one adjacency list when editing the graph in the webapp.

**Example**: The above creates a DAG where:

- `feature_engineering` runs first
- `preprocess` depends on `feature_engineering`
- `train_model` depends on `preprocess`
- `evaluate_model` depends on `train_model`
- `plot_metrics` depends on `evaluate_model`

**Parallel execution**: Processes with no dependencies on each other run in parallel:
```yaml
process_adjlist: |
  feature_engineering preprocess_a
  feature_engineering preprocess_b 
```

### 2. Process Definitions (`processes`)

Each process must be explicitly defined with its configuration:

```yaml
processes:
  - name: "feature_engineering"
    description: "Load and prepare data"
    code: "define_feature_engineering_process"
    environment: "my-project-env"
  
  - name: "train_model"
    description: "Train the model"
    code: "define_training_process"
    environment: "my-project-env"
    parameters:
      learning_rate: 0.001
      epochs: 50
  
  - name: "plot_metrics"
    type: chart
    description: "Generate visualization"
    environment: "my-project-env-reporting"
```

**Process attributes**:

- `name`: Unique process identifier (must match names in `process_adjlist`)
- `description`: Human-readable description
- `code` (optional): Unified code reference for the process:
  - `code: "script_key.function_name"` uses the script registered under `script_key` in the top-level `scripts` map and calls `function_name`.
  - `code: "function_name"` uses the first script key in `scripts` and calls `function_name`.
  - If omitted, ordinary processes default to a function with the same name as the process on the default script, while built-in split nodes can omit `code` entirely.
- `environment`: Named [project environment](environments.md)
- `parameters`: Optional parameters injected by name into the process function
- `type`: Optional type (e.g., `"chart"` for chart generation processes)
- `data_parallelism`: Optional split configuration (see [data-parallelism](../features/data-parallelism.md))
- `data_aggregation`: Optional flag to merge the latest data-parallel layer (see [data-parallelism](../features/data-parallelism.md))

## Process Functions

Processes are implemented in Python using the `@process()` decorator. The function name referenced in `code` (or the process name when `code` is omitted) must match the registered process:

```python
import pandas as pd
from expops.core import process, step

@process()
def define_feature_engineering_process(context=None):
    with context.inputs["training"].open("rb") as stream:
        raw = pd.read_csv(stream).to_dict(orient="list")

    @step()
    def clean_data(raw):
        frame = pd.DataFrame(raw).dropna()
        return {"cleaned_df": frame.to_dict(orient="list")}

    return clean_data(raw=raw)
```

**Key points**:

- Process functions declare explicit parameters for upstream output keys and process parameter keys
- Steps are defined inside the process function using `@step()` decorator
- Steps execute sequentially within a process
- Process returns a dictionary that becomes available to downstream processes

## Data Flow Between Processes

Processes access data from upstream processes via matching parameter names:

```python
@process()
def define_training_process(cleaned_df):
    df = pd.DataFrame(cleaned_df)
    model = train_model(df)
    return {'model': model}
```

Inputs are injected by name. If multiple upstream processes return the same key (or a key collides with a parameter), the runtime raises an error.

For `data_aggregation` processes, duplicate upstream keys are provided as a dictionary keyed by partition (`data1`, `data2`, ...).

## Execution Order

ExpOps automatically determines execution order based on:

- **DAG structure**: Defined by `process_adjlist`
- **Process dependencies**: Combined from the adjacency list and explicit dependencies
- **Available resources**: Distributed across workers when using cluster execution

Processes execute in topological order (respecting dependencies), and independent processes run in parallel.