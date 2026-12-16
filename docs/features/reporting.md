# Chart Generation

This guide covers how to write chart code for ExpOps. For configuration details, see the Probe paths and Chart Dependencies sections below.

## Component Charts

The [expops-matplotlib](../components/matplotlib.md) library provides `BarChart` and `Histogram` chart components that run as pipeline processes — no Python chart code required. If you only need standard bar charts or histograms, start there.

The rest of this page covers custom `@chart()` functions, which give you full control over matplotlib output.

## Static Charts

Static charts generate PNG image files that are saved to disk.

Register the chart script under `scripts.reporting`, then select
`code: reporting.my_chart` in `experiment.pipeline.processes`. Include dependencies
on the metric producers. Probe selectors determine which recorded metrics to read.

```yaml
scripts:
  main: code/src/model.py
  reporting: code/src/plot_metrics.py
experiment:
  pipeline:
    process_adjlist: |
      train_model evaluate_model
      evaluate_model my_chart
    processes:
      - name: train_model
      - name: evaluate_model
      - name: my_chart
        type: chart
        code: reporting.my_chart
        probe_paths:
          train: "//*[@name='train_model']"
          eval: "//*[@name='evaluate_model']"
```

### Chart functions

In `src/plot_metrics.py`, the chart receives the selected metrics. Accept `ctx`
to write directly to the report directory. This example requires Matplotlib.

```python
from expops.reporting import chart
from matplotlib.figure import Figure

@chart()
def my_chart(metrics, ctx):
    fig = Figure()
    labels = ["train", "eval"]
    values = [metrics[label]["accuracy"]["1"] for label in labels]
    fig.subplots().bar(labels, values)
    fig.savefig(ctx.output_dir / "accuracy.png")
```

### Probe paths

Probe paths must be **XPath selectors**: strings that look like XPath (e.g. start with `//` and contain `@` and `[`). They are evaluated against an internal pipeline tree and may resolve to one or many concrete probe paths.

#### XPath format and pipeline structure

The pipeline is represented as a tree: root `pipeline`, then nested `process` elements with `@name`, optional `@partition` (data split, e.g. `p1`, `p2`) and `@seed` (seed value, e.g. `41`, `42`), and optional child `step` elements with `@name`. XPath is evaluated over this tree (standard lxml). Use `//` for descendant-or-self, `/` for path steps, `*` for any element, and `[@name="..."]` for attribute predicates.

Common patterns:

| Goal | XPath pattern |
|------|----------------|
| Process by name | `//*[@name='process_name']` |
| Process + step | `//*[@name='process_name']/*[@name='step_name']` or `//*[@name='step_name']` if the step name is unique among process names |
| Specific partition/seed | `//*[@partition='p1']/*[@seed='41']/*[@name='process_name']` |
| Any partition/seed | `//*[@partition]/*[@seed]/*[@name='process_name']` |

#### How keys map to chart metrics

- **One XPath match**: The config key is preserved (e.g. `train` → `metrics['train']`).
- **Multiple XPath matches**: Each resolved probe path becomes a key. The key is the canonical XPath-style identifier for that process/step (e.g. `"//*[@partition='p1']/*[@seed='41']/*[@name='nn_training_a']/step[@name='train_and_evaluate_nn_classifier']"`). Chart code can iterate over keys or use prefix/grouping logic to aggregate across partitions or seeds.
- **Literal path**: Single key as in config (e.g. `train: "train_model"` → `metrics['train']`).

### Output

ExpOps publishes the files in the chart output directory through the `artefact`
mount and records their references in the metadata store.

## Dynamic Charts

Dynamic charts provide real-time, interactive visualizations.

**Configuration**: Dynamic charts are defined as **pipeline processes** in `project_config.yaml` (under `experiment.pipeline.processes`). Each dynamic chart process must have:

- `code` - a unified code reference that points to your JS chart script and function (e.g. `code: "reporting_js.nn_losses"`), where `reporting_js` is defined under `scripts:` at the top of the config
- `chart_type: "dynamic"`
- `probe_paths` - same XPath semantics as static charts (see [Probe paths](#probe-paths) below)

### Example

**Config** (excerpt from premier-league): register the JS script under `scripts`, then add a process with `chart_type: "dynamic"`:

```yaml
# Under experiment.pipeline.processes:
        - name: "nn_losses"
          code: "reporting_js.nn_losses"
          environment: "premier-league-env-reporting"
          chart_type: "dynamic"
          probe_paths: ...
```

**Client-side** (subscribe to metrics and update a Chart.js chart):

```javascript
// Subscribe to metrics
subscribeToMetrics((metrics) => {
    // Update Chart.js chart
    chart.data.datasets[0].data = metrics;
    chart.update();
});
```