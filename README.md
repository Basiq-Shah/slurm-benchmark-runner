# slurm-benchmark-runner

Runs performance tests on a small Slurm cluster, stores every result, and flags a slowdown only when it falls outside normal run-to-run variation.

**Status:** just started. Nothing here runs yet. The checklist below shows what works.

## Why

Clusters slow down quietly. A failing disk, a bad memory stick or a new compiler can cost speed without causing an error. Running the same tests on a schedule catches that, but the same test also varies on its own, so a simple "slower than last time" check raises false alarms. This project measures the normal variation first, then flags only what falls outside it.

## How it will work

1. **Submit.** A Python runner sends three short tests to Slurm as Bash batch scripts: memory speed (STREAM), matrix multiplication, and file reading and writing.
2. **Collect.** It notices when each job finishes, reads the output and stores the result in PostgreSQL with the node, compiler and settings used.
3. **Compare.** Each test runs at least five times to set a baseline. Later runs are compared with the median and the usual spread.
4. **Stay out of the way.** When the cluster is busy, only the shortest tests run.

The cluster is [slurm-docker-cluster](https://github.com/giovtorres/slurm-docker-cluster), so everything runs on one laptop.

## Checklist

- [ ] Cluster starts and runs one test by hand
- [ ] Runner submits a test, notices it finish and stores the result
- [ ] All three tests, with a baseline for each
- [ ] Slowdown check, tested by slowing some runs on purpose
- [ ] Automated tests, run on every push
- [ ] One command to start everything

## What it will report

- Normal variation for each test, in percent
- How many deliberately slowed runs the check caught, and how many false alarms it raised
- Time saved compared with running and recording the tests by hand

## Limits

These numbers come from containers on a laptop. They show that the method works. They say nothing about how fast real cluster hardware is.
