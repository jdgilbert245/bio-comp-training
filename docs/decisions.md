# Decisions

Where this project departs from what the course teaches, and why. Kept here
because a reader who spots an inconsistency deserves an explanation rather than
having to guess whether it was deliberate.

## Generated files are tracked by git

The course says `data/` and `results/` hold working copies and generated output,
and that neither is tracked. Two things here are tracked anyway:

- `data/raw/molerat_activity_v1.csv` and `_v2.csv`. These are synthetic, about
  23 KB each, and this repository is the only copy — there is no backed-up
  authoritative version elsewhere to point at. Tracking them means the example
  runs as soon as it is cloned.
- `results/activity.png`. So that someone reading the repository can see what
  notebook 03 produces without running it.

In a real project with real data, neither would be tracked, and
`data/raw/README.md` would name the RDSS or group storage path instead.

## Two versions of the dataset

`v1` and `v2` are two independent studies of the same colony type: same shape,
same row layout, different values. A script written against one runs on the
other unchanged, which is the point — it is the cheapest demonstration of why
you read a filename from one place in a script rather than typing it in several.

## Notebooks live in the repository root

`code/README.md` says scripts go in `code/`, numbered in run order. The
notebooks are in the root because that is where the Week 3 restructuring
exercise leaves them, and the repository should match what participants end up
with. Past a handful of notebooks, they would move into `code/`.

## Absolute paths in the HPC scripts

`code/activity_stats.py` and `code/submit_job.sh` contain absolute paths to a
specific cluster account, which the course tells people to avoid. On the cluster
the script, the environment and the data sit in three unrelated places, so
relative paths would obscure rather than clarify. The lines needing editing are
marked in both files.

## The analysis is trivial

Reading a matrix and taking two means is not interesting science. It is small
enough that the structure around it stays visible, which is what the example is
for.
