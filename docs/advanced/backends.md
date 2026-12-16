# Storage providers

Choose one metadata store and any number of file mounts in the compute document.
The [YAML reference](../project-structure/configuration.md) shows a complete local
configuration. The fragments below replace individual parts of that document.

## Metadata

The store tracks runs, process status, metrics, cache indices and published file
references. SQLite is suitable for a local project. Use a network service when
a separate monitor or workers on other hosts need to see the same records.

| Provider | Example value for `storage.metadata` | Installation extra |
| --- | --- | --- |
| SQLite | `{type: sqlite, path: .demo/metadata.sqlite}` | Core |
| PostgreSQL | `type: sql` with `dialect: postgresql` | `postgres` |
| MySQL or MariaDB | `type: sql` with `dialect: mysql` | `mysql` |
| Firestore | `{type: firestore, gcp_project: my-project}` | `gcp` |
| Redis | `{type: redis, host: redis.example.org, port: 6379, db: 0}` | `redis` |
| Memory | `{type: memory}` | Process-local tests only |

For example, configure a PostgreSQL database and resolve its password from
the deployment environment.

```yaml
storage:
  metadata:
    type: sql
    dialect: postgresql
    driver: psycopg
    connection:
      host: db.example.org
      port: 5432
      database: expops
      username: expops
    password_ref: {source: environment, name: MLOPS_SQL_PASSWORD, required: true}
```

Keep secret values in an untracked local `expops.env` or the launch environment.
Give a separately deployed monitor its own access to the stores.

## Mounts

The following example gets project source from Git, reads the dataset from GCS
and publishes cache files and charts to different prefixes in S3. Replace the
repository, bucket names and prefixes with your own. Install the `aws` and `gcp`
extras and configure provider credentials wherever the mounts are used.

```yaml
storage:
  mounts:
    code: {type: git, url: "https://github.com/owner/project/tree/main"}
    input: {type: gcs, bucket: example-inputs, prefix: data, read_only: true}
    cache:
      type: s3
      bucket: example-results
      prefix: cache
      policy: {ttl_hours: 24}
    artefact: {type: s3, bucket: example-results, prefix: reports}
```

Pin the Git URL to a commit for repeatable source selection. A change of mount
binding does not transfer data. Keep old bindings accessible for historical file
references. See [Caching](../features/caching.md) and the platform's
[storage plugin guide](https://github.com/local-minima-lab/expops-platform/blob/staging/docs/storage-plugins.md)
for provider extensions.
