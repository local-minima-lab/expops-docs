# Distributed computing

ExpOps schedules processes through Dask. Steps execute inside their parent process.
Choose the provider in the compute document. Keep the same project YAML when
the mount aliases and dependency requirements stay the same.

## Local workers

```yaml
provider: local
num_workers: 2
options:
  local_cluster_kwargs: {memory_limit: 0}
```

Local workers use isolated processes with one thread each. The example disables
Dask's worker memory limit. Omit that setting to keep its default. Use
`expops run --local` to override the selected provider while retaining storage.

## Slurm

Install the `slurm` extra, configure the account and queue for your site,
and supply worker-accessible data and durable storage.

```yaml
provider: slurm
num_workers: 4
options:
  queue: normal
  worker_cores: 2
  worker_processes: 1
  worker_memory: 4GB
  walltime: "01:00:00"
```

The controller uses `dask-jobqueue` for worker jobs. Slurm must already be
available. See [Environments](environments.md) for interpreter setup.

## Existing scheduler

```yaml
provider: ansible
num_workers: 2
options:
  scheduler_address: tcp://scheduler.example.org:8786
```

The historically named `ansible` provider connects to an existing scheduler.
The operator starts the scheduler and workers. ExpOps closes its client after
the run. See [Storage providers](../advanced/backends.md) for shared storage.
