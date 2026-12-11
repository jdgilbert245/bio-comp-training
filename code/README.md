# code

What is here:

```
activity_stats.py   the summary step from notebook 02, as a standalone script
submit_job.sh       submits activity_stats.py to the cluster scheduler (SGE)
```

The Week 1 notebooks (`01`-`03`) sit in the repository root rather than here, as
in the Week 3 exercise. In a project that had grown past a few notebooks they
would move in here and be numbered in run order:

```
01_clean.py
02_model.py
03_figures.py
```

Zero-pad the numbers if the project will have more than nine steps.

## Paths

Use paths relative to the root of the project, not absolute paths. In Python,
paths built from the project root rather than starting `C:/Users/` or `/home/`;
in R, `here::here("data", "raw", "file.csv")`.

The two scripts here break that rule on purpose: both carry absolute paths into
a specific HPC account, because on the cluster the script, the environment and
the data are in three different places and relative paths would be more
confusing, not less. Edit the marked lines before running them:

- `activity_stats.py` - `filename`, the input data
- `submit_job.sh` - the `source` line for your environment, and the path to the
  python script
