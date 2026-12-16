# Premier League

```bash
expops create football --template premier-league
cd football
expops validate
expops run --local
```

The project uses `input/England CSV.csv` through the `training` input. The
`input` mount points to the generated `data` folder. Edit its binding to move
the data while keeping `src/premier_league_model.py` unchanged.

The pipeline compares logistic regression, neural networks and XGBoost. Two
partitions and two seeds expand downstream model branches before aggregation.
`src/plot_metrics.py` provides static reports and `src/plot_metrics.js` provides
a dynamic chart. Training can take substantially longer than the small templates.

Use `--local` with the bundled SQLite and local mounts. Before using the selected
Slurm provider, configure the site queue, compatible worker environments, a
shared metadata store and worker-accessible input and output mounts. See
[Distributed computing](../features/distributed.md).
