# sklearn-basic

```bash
expops create classifier --template sklearn-basic
cd classifier
expops validate
expops run --local
```

The generated project reads `data/train.csv` through the declared `training`
input. `src/model.py` trains a logistic regression classifier and passes it to
evaluation. Both processes use the same small fixture to exercise model handoff.
The accuracy values measure the training sample.

`src/plot_metrics.py` reads the recorded metrics and writes `accuracy.png`.
The model and chart dependency documents are `requirements.txt` and
`requirements-charts.txt`. The [compute configuration](../project-structure/configuration.md)
uses SQLite and local mounts for the example. The template retains a Slurm provider
selection, so use `--local` for this run. Configure shared storage and site options
before submitting to Slurm.
