## Installation

### ZeroMQ

The `rzmq` package (which this package depends on) needs the system library ZeroMQ.

```sh
sudo apt-get install -y libzmq3-dev # Ubuntu, Debian
brew install zeromq # Homebrew, Linuxbrew
```

More details can be found at the [rzmq project README](https://github.com/ropensci/rzmq#installation).

### R package

As this package is not yet available on [CRAN](https://cran.r-project.org/), the recommended way to install is via [`devtools`](https://github.com/hadley/devtools).

The stable version of the package is available on the [`master`](https://github.com/mschubert/clustermq) branch of the repository. For most users, we recommend you use this.

```r
# install.packages('devtools')
devtools::install_github('ropensci/rzmq') # this is required until XREQ/XREP sockets are on CRAN
devtools::install_github('mschubert/clustermq')
devtools::install_github('krlmlr/ulimit') # protect workers from memory overflow
```

In the [`develop`](https://github.com/mschubert/clustermq/tree/develop) branch, we will introduce code changes and new features. These may contain bugs, poor documentation, or other inconveniences. This branch may not install at times. However, [feedback is very welcome](https://github.com/mschubert/clustermq/issues/new).

```r
# install.packages('devtools')
devtools::install_github('ropensci/rzmq') # this is required until XREQ/XREP sockets are on CRAN
devtools::install_github('mschubert/clustermq', ref="develop")
devtools::install_github('krlmlr/ulimit') # protect workers from memory overflow
```

## Setting up the scheduler

An HPC cluster's scheduler ensures that computing jobs are distributed to available worker nodes. Hence, this is what `clustermq` interfaces with in order to do computations. See the links below to set up the respective schedulers.

* [LSF](LSF)
* [SGE](SGE)
* [SLURM](SLURM)
* if you want another scheduler, [open an issue](https://github.com/mschubert/clustermq/issues/new)

You can also use the schedulers above [from your local machine via SSH](SSH).

## Comparison to other packages

### Features

This is a feature comparison of R packages that provide high-level parallelization of function calls from within R. The goal is to have the equivalent of an `lapply()` for HPC schedulers that can be used with one line of code.

It is not designed to provide optimal low-level cluster configuration (such as [`rmpi`](https://cran.r-project.org/web/packages/Rmpi/index.html), [`nws`](https://cran.r-project.org/web/packages/nws/index.html), but also [`snow`](https://cran.r-project.org/package=snow)) or a full-fledged workflow system (such as [`flowr`](https://github.com/sahilseth/flowr) or [Snakemake](https://snakemake.readthedocs.io/en/latest/)).

For a full list of R packages available in the different categories, see the [CRAN HPC view](https://cran.r-project.org/web/views/HighPerformanceComputing.html).

| | clustermq | BatchJobs<sup>1</sup> | multicore, parallel |
| --- | --- | --- | --- |
| Parallelization | jobs | jobs or processes | processes |
| Schedulers | LSF, SGE, SLURM | LSF, SGE, Torque, PBS, SLURM | none |
| Scalability | high | moderate<sup>[BatchJobs#96](https://github.com/tudo-r/BatchJobs/issues/96)</sup> | low |
| Reproducible seeds | yes | yes | partial |
| Backend | [ZeroMQ](http://zeromq.org/) | [RSQLite](https://cran.r-project.org/web/packages/RSQLite/index.html) | [`fork()`](https://en.wikipedia.org/wiki/Fork_(system_call)) |
| Load balancing | yes | no | yes<sup>`mc.preschedule=FALSE`</sup> |
| Disk I/O | none | all arguments to call, per call<sup>2</sup> | none |
| Overhead | TCP/IP packet per chunk | R process per function call<sup>2</sup> | negligible |
| Transparent remote access | yes | SSH workers but not scheduler | no |

<sup>1</sup> There is also a [`batch`](https://cran.r-project.org/web/packages/batch/index.html) package that was last updated in 2013 and superseded by [`BatchJobs`](https://github.com/tudo-r/BatchJobs)<br/>
<sup>2</sup> The documentation states one R process per chunk

### Performance