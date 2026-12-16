# ExpOps YAML reference

Use this guide with the current platform checkout. Older releases may have a different
parser. A project describes the experiment. A compute document selects a deployment
and connects logical file addresses to physical storage.

## Start with a working pair

Run these commands in a workspace with the checkout installed.

```bash
expops create demo --template mounted-basic
cd demo
expops validate
expops run --local
```

The following pair works with the generated `src/main.py`, `requirements.txt` and
`data/samples.csv`. Both files belong in `demo/configs/`. The example keeps
persistent storage in a sibling directory.

### project_config.yaml

```yaml
metadata:
  name: demo
scripts:
  main: code/src/main.py
environment:
  demo:
    venv: code/requirements.txt
reproducibility:
  random_seed: 42
data:
  inputs:
    samples:
      path: input/samples.csv
      mode: stream
experiment:
  pipeline:
    process_adjlist: |
      train evaluate
      evaluate report
    processes:
      - name: train
        code: main.train
      - name: evaluate
        code: main.evaluate
      - name: report
        type: chart
        code: main.report
        probe_paths:
          evaluation: "//process[@name='evaluate']"
```

### compute_config.yaml

```yaml
provider: local
num_workers: 2
options:
  startup_timeout_sec: 90
  local_cluster_kwargs: {memory_limit: 0}
deployment:
  variables:
    OMP_NUM_THREADS: "1"
storage:
  metadata:
    type: sql
    dialect: sqlite
    connection: {database: ../.demo-vfs/storage/metadata.db}
  mounts:
    code: {type: local, source: .., read_only: true}
    input: {type: local, source: ../data, read_only: true}
    cache:
      type: local
      source: ../../.demo-vfs/storage/cache
      policy: {ttl_hours: 24}
    artefact: {type: local, source: ../../.demo-vfs/storage/artefact}
```

The SQLite database and the file mounts above end up under the same
`.demo-vfs/storage` directory. The paths start at different locations, as explained
in [Path resolution](#path-resolution).

## Project fields

| Field | Meaning |
| --- | --- |
| `metadata` | Project name, optional description and version. Source retrieval requires a name starting with a letter or digit, followed by letters, digits, dots, hyphens or underscores (ASCII). The CLI also uses the selected project directory to identify a project. |
| `scripts` | Map script aliases to Python or reporting files. The first alias is the default. Component-only projects can use an empty map. |
| `environment` | Map names to dependency declarations. Use one scalar `venv` or `conda` file per named environment, or `system: {}` for an already prepared interpreter. See [Environments](../features/environments.md). |
| `reproducibility.random_seed` | Integer experiment seed. Individual seed branches override it. |
| `data.inputs.<role>` | Declare `path` and optional `mode`. Choose `stream` for sequential access or `materialize` (default) for a local copy. |
| `experiment.parameters` | Shared experiment parameters. Place process-specific parameters on the process. |
| `experiment.pipeline` | The process graph. Declare a nonempty `processes` list and use `process_adjlist` for edges. |

### Process fields

Each item in `experiment.pipeline.processes` describes one process.

| Field | Meaning |
| --- | --- |
| `name` | Unique, nonempty string. Use names without whitespace or `#` in adjacency lists. |
| `code` | `script_alias.function` or a function on the default script. Ordinary processes default to their own name. Built-in split nodes can omit the function. |
| `component` | Installed component runner, e.g. `sklearn.LogisticRegression.fit_predict`. Mutually exclusive with `code` and chart type. |
| `depends_on` | List of upstream process names. The runner combines these edges with the adjacency list and removes duplicates. Prefer the adjacency list for web editor interoperability. |
| `parameters` | Named values passed to the process. Legacy `hyperparameters` are also read. |
| `environment` | Named project environment. Ordinary functions run in the primary worker interpreter. A chart can select another interpreter. |
| `inputs`, `outputs` | Input and output aliases for custom functions. Components use `input_transform` and `output_mapping`. |
| `metrics` | List of metric declarations with `name` and optionally `from_result` or `fn` and `inputs`. |
| `type`, `chart_type`, `probe_paths` | For a report use `type: chart`, `static` (default) or `dynamic`, and named XPath metric selectors. See [Reporting](../features/reporting.md). |
| `seed_parallelism`, `seed_aggregation` | Fan out over `seeds` and join branches. See [Seed parallelism](../features/seed-parallelism.md). |
| `data_parallelism`, `data_aggregation` | Split an upstream output by `size` and `data_name` and join partitions. See [Data parallelism](../features/data-parallelism.md). |
| `cache_scope` | `process` by default. Choose `pipeline` when the function depends on other processes' configuration. |

Each adjacency line has one source followed by its immediate consumers.
`prepare train evaluate` creates two edges from `prepare`. A chain requires two
lines, as in the example. A list of lines also works. Declare every named node.
See [DAG execution](../features/pipelines.md) for examples.

## Compute fields

| Field | Meaning |
| --- | --- |
| `provider` | Defaults to `local`. `slurm` submits worker jobs. `ansible` connects to an existing Dask scheduler. |
| `num_workers` | Positive integer, default 2. Counts workers. |
| `options` | Provider-specific settings plus runtime options. `cleanup` accepts `always` (default), `on_success` or `never` for owned temporary copies. |
| `deployment.env_file` | Select one local dotenv file. Keep credentials outside the repository. |
| `deployment.variables` | String values, including quoted numbers. Explicit values override shell values, which override dotenv defaults. Effective declared values are forwarded to workers. |
| `storage.metadata` | One metadata provider for run status, metrics, cache indices and file references. |
| `storage.mounts` | Map aliases to file providers. Use `code` for project source, `cache` for cached results and `artefact` for published outputs. Other aliases such as `input` are user-defined. |

Use `options.local_cluster_kwargs.memory_limit` for local worker memory. Slurm
accepts `options.worker_memory`, `worker_cores`, `worker_processes`, `queue`,
`walltime` and `job_extra`. For an existing scheduler use
`options.scheduler_address`. See [Distributed computing](../features/distributed.md).

The runner discovers `configs/compute_config.yaml` in a project. You can select
another deployment with `expops run configs/compute.local.yaml` or `--compute`.
A positional compute document with a `code` mount retrieves the project from
that mount. `--local` changes the compute provider and preserves storage.
A project without a compute file uses local defaults and native project paths.

### Storage bindings

Choose `type: local` with `source`, `type: git` with `url`, or `type: s3` or
`type: gcs` with `bucket` and optional `prefix`. A Git mount is read-only.
Set `read_only: true` on input mounts to prevent writes through VFS. The
`cache` and `artefact` mounts must be writable. If omitted they default to
project-local managed storage. Only `cache` supports `policy.ttl_hours`, a
positive integer with a default of 24. See [Storage providers](../advanced/backends.md)
for SQL, Firestore, Redis and cloud file examples.

## Path resolution

Use the VFS namespace in mounted project file fields and through the file APIs.
`input/samples.csv`, `/input/samples.csv` and `vfs://input/samples.csv` identify
the same file. The first component selects the mount. With the sample configuration,
`input/samples.csv` reads `demo/data/samples.csv`.

| Location | How the platform interprets the value |
| --- | --- |
| Mounted project `scripts.*`, `environment.*.venv`, `environment.*.conda`, `data.inputs.*.path` | VFS address starting with a mount alias. |
| `context.fs.open(...)` or `context.fs.path(...)` | VFS address using the active filesystem session. |
| `context.inputs["samples"]` | Declared input role. The runtime resolves its project path and tracks input content. |
| Python `open()` or `pathlib.Path` on an ordinary string | Native worker path. Relative names can resolve inside a temporary process workspace. |
| Compute `storage.mounts.*.source` for local mounts | Native absolute path or relative to the compute YAML directory. Remote HTTPS compute documents require absolute local roots. |
| SQLite `connection.database` or `sqlite.path` | Native path relative to the project root for an in-place run. When the CLI retrieves a temporary project from a mount, it resolves relative database paths from the invocation directory so records survive cleanup. |
| `deployment.env_file` | Native path relative to the compute YAML directory, or the invocation directory for an HTTPS compute document. |
| CLI `--env-file` | Native path relative to the invocation directory. Overrides file discovery. `--no-env-file` disables dotenv loading. |
| Worker interpreter and scratch settings | Native paths on the worker. |

Two additional interfaces explicitly accept virtual addresses. With a mounted
deployment, `expops run --project code/subdir --compute compute.yaml` selects
a project root. This leaves the mount aliases unchanged. Optional Slurm
`options.worker_bootstrap.platform_wheel` and `options.worker_bootstrap.wheelhouse`
also select VFS resources. The bootstrap cache directory is native.

```python
from expops.core import process

@process()
def count_rows(context=None):
    with context.inputs["samples"].open(encoding="utf-8") as stream:
        return {"row_count": sum(1 for _ in stream) - 1}
```

Use `context.inputs["samples"].materialize()` when a library needs a native
filename. An arbitrary read such as `context.fs.open("input/samples.csv")`
does not by itself add a cache dependency. Declare result-affecting files in
`data.inputs`. Strings in ordinary function parameters have no automatic VFS lookup.

## Validation and migration

Run `expops validate` from a project or pass an explicit pair from any directory.

```bash
expops validate demo/configs/project_config.yaml --compute demo/configs/compute_config.yaml
```

The checker reads local YAML, checks named environment declarations, resolves
provider specifications and mounted references, and expands the graph. It skips environment installation, project
imports, file availability checks, authentication and worker startup. A successful
check reports the expanded process count. Check the exit status in CI.

| Situation | Regular run | Strict validation |
| --- | --- | --- |
| Duplicate YAML key | Warns and keeps the last value | Fails |
| Duplicate process name | Warns and merges the declarations | Fails |
| Undeclared adjacency node | Warns and retains the implicit node | Fails |
| Unknown top-level compute field | Warns and ignores it, with a spelling suggestion when available | Fails |
| Cycle or invalid `depends_on` reference | Fails | Fails |

The strict checker also checks field names at the project root, pipeline and
process levels. Keep application values under `parameters` or prefix custom
annotations with `x-`. Provider `options` remain extensible. A single-item dependency list is accepted for compatibility.
Use one scalar path in new files. Keep `-r` and `-c` includes in requirements files
relative to their parent document.

When upgrading an older project, move `experiment.parameters.pipeline` to
`experiment.pipeline`. Replace `data.path` or a native `dataset` catalogue entry
with `data.inputs.<role>.path` and a matching mount. Existing native projects
can still use the top-level compute `datasets` catalogue. Mounted projects
require `path`. Move database configuration out of `experiment.cache` into
`storage.metadata` and file destinations into `storage.mounts`. Keep historical
storage reachable to read previously published results.
