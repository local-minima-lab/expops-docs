# Caching and reproducibility

ExpOps checks for reusable results at two levels. A process hit skips the process
and can replay recorded metrics. A step hit skips a call inside a running process.

## What changes a result

Process identity includes its code, local settings, environment binding, declared
inputs and upstream identities. Changing the training parameters can rerun training
and evaluation while reusing preparation. A shared helper or a dependency document
can invalidate the entire graph. Declare data that affects results in `data.inputs`.
The engine cannot infer every file opened by arbitrary Python code.

Use `cache_scope: pipeline` on a process that reads unrelated pipeline settings.
The default is `process`. Keep dependency versions pinned and set
`reproducibility.random_seed` when comparing runs. A seed alone cannot guarantee
identical numerical results on different machines.

## Where results live

The compute document separates the metadata index from cached bytes and public
reports. In this fragment all local mount roots are relative to the compute file.

```yaml
storage:
  metadata: {type: sqlite, path: .demo/metadata.sqlite}
  mounts:
    code: {type: local, source: .., read_only: true}
    cache:
      type: local
      source: ../.demo/cache
      policy: {ttl_hours: 24}
    artefact: {type: local, source: ../.demo/reports}
```

Published files carry their original storage binding, key and integrity details.
A matching computation still needs an accessible, valid result. Remapping the input
mount to identical bytes can preserve reuse. Changing the input bytes can invalidate
results even at the same address. The `cleanup` option governs temporary copies
separately from the cache lifetime.

## Try it

Run [mounted-basic](../project-templates/available-templates.md) twice. Compare
the executed and cached counts, then edit a sample value and run again. Use the
[YAML reference](../project-structure/configuration.md) to check the selected
input, cache and artefact mounts.
