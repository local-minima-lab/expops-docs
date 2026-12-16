# Available templates

Each template includes `configs/project_config.yaml` and `configs/compute_config.yaml`.
The [YAML reference](../project-structure/configuration.md) explains both files.

| Template | Demonstrates |
| --- | --- |
| `mounted-basic` | Streamed inputs, model handoff, metric replay and a PNG report from eight rows |
| [sklearn-basic](sklearn-basic.md) | Logistic regression and a separate plotting environment |
| [premier-league](premier-league.md) | Multiple model branches, partition and seed expansion, static and dynamic reports |

## mounted-basic

```bash
expops create demo --template mounted-basic
cd demo
expops validate
expops run --local
```

The alias `input` points to `data/`. The input role `samples` selects
`input/samples.csv`. The training process learns a threshold, evaluation uses the
same small fixture and the report renders `accuracy.png`. Repeat the command to
check cache reuse. Storage lives in the sibling `.demo-vfs/storage` directory.

For components, see the [component guide](../components/overview.md).
