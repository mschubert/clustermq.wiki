

## Installing the package

As this package is not yet available on [CRAN](https://cran.r-project.org/), the recommended way to install is via [`devtools`](https://github.com/hadley/devtools).

The stable version of the package is available on the [`master`](https://github.com/mschubert/clustermq) branch of the repository. For most users, we recommend you use this.

```r
# install.packages('devtools')
devtools::install_github('mschubert/clustermq')
devtools::install_github('krlmlr/ulimit') # protect workers from memory overflow
```

In the [`develop`](https://github.com/mschubert/clustermq/tree/develop) branch, we will introduce code changes and new features. These may contain bugs, poor documentation, or other inconveniences. This branch may not install at times. However, [feedback is very welcome](https://github.com/mschubert/clustermq/issues/new).

```r
# install.packages('devtools')
devtools::install_github('mschubert/clustermq', ref="develop")
devtools::install_github('krlmlr/ulimit') # protect workers from memory overflow
```

## Setting up the scheduler

An HPC cluster's scheduler ensures that computing jobs are distributed to available worker nodes. Hence, this is what `clustermq` interfaces with in order to do computations. See the links below to set up the respective schedulers.

* [LSF](LSF)
* if you want another scheduler, [open an issue](https://github.com/mschubert/clustermq/issues/new)

You can also use the schedulers above [from your local machine via SSH](SSH).

## Comparison to other packages

### Features

This is a feature comparison of R packages that provide high-level parallelization of function calls from within R. We do not consider low-level APIs that require substantial code engineering (such as [`rmpi`](https://cran.r-project.org/web/packages/Rmpi/index.html) and [`nws`](https://cran.r-project.org/web/packages/nws/index.html)) or full-fledged workflow systems (such as [`flowr`](https://github.com/sahilseth/flowr) or [Snakemake](https://snakemake.readthedocs.io/en/latest/)). We also ignore the [`batch`](https://cran.r-project.org/web/packages/batch/index.html) package that was last updated in 2013 and superseded by [`BatchJobs`](https://github.com/tudo-r/BatchJobs).

| | clustermq | BatchJobs | multicore, snow, parallel |
| --- | --- | --- | --- | --- |
| Parallelization | jobs | jobs or threads | processes or sockets<sup>[`snow`](https://cran.r-project.org/web/packages/snow/index.html)</sup> |
| Schedulers | LSF | LSF, SGE, Torque, SLURM | none |
| Scalability | high | moderate<sup>[BatchJobs#96](https://github.com/tudo-r/BatchJobs/issues/96)</sup> | low |
| Reproducible seeds | yes | yes | partial |
| Backend | [ZeroMQ](http://zeromq.org/) | [RSQLite](https://cran.r-project.org/web/packages/RSQLite/index.html) | [`fork()`](https://en.wikipedia.org/wiki/Fork_(system_call)) |
| Load balancing | yes | no | yes<sup>`mc.preschedule=FALSE`</sup> |
| Disk I/O | none | all arguments to call, per call | none |
| Overhead | TCP/IP packet per chunk | R process per function call | negligible |
| Transparent remote access | yes (experimental) | no | no |

### Performance