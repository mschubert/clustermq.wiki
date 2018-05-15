## Installation

### ZeroMQ

The `rzmq` package (which this package depends on) needs the system library ZeroMQ.

```sh
# You can skip this step on Windows and OS-X, the rzmq binary has it
brew install zeromq # Linuxbrew, Homebrew on OS-X
conda install zeromq # Conda
sudo apt-get install libzmq3-dev # Ubuntu
sudo yum install zeromq3-devel # Fedora
pacman -S zeromq # Archlinux
```

More details can be found at the [rzmq project README](https://github.com/ropensci/rzmq#installation).

### R package

The latest stable version is available [on CRAN](https://cran.r-project.org/package=clustermq).

Alternatively, it is also available on the [`master`](https://github.com/mschubert/clustermq) branch of the repository.

```r
# from CRAN
install.packages('clustermq')

# from Github
# install.packages('devtools')
devtools::install_github('mschubert/clustermq')
```

In the [`develop`](https://github.com/mschubert/clustermq/tree/develop) branch, we will introduce code changes and new features. These may contain bugs, poor documentation, or other inconveniences. This branch may not install at times. However, [feedback is very welcome](https://github.com/mschubert/clustermq/issues/new).

```r
# install.packages('devtools')
devtools::install_github('mschubert/clustermq', ref="develop")
```

## Configuration

### Setting up the scheduler

An HPC cluster's scheduler ensures that computing jobs are distributed to available worker nodes. Hence, this is what `clustermq` interfaces with in order to do computations.

By default, we will take whichever scheduler we find and fall back on local processing. This will work in most, but not all cases.

To set up a scheduler explicitly,  see the following links:

* [LSF](LSF)
* [SGE](SGE)
* [Slurm](SLURM)
* [Torque](Torque)
* [PBS](PBS)
* if you want another scheduler, [open an issue](https://github.com/mschubert/clustermq/issues/new)

You can also use the schedulers above [from your local machine via SSH](SSH).

### Compute environments

In some cases, it may be necessary to activate a specific computing environment on the scheduler jobs prior to starting up the worker. This can be, for instance, because *R* was only installed in a specific environment or container. Compute environments [can be activated from the template file](https://github.com/mschubert/clustermq/wiki/Environments).

Examples for such environments or containers are:

* [Bash module](http://modules.sourceforge.net/) environments
* [Conda](https://conda.io/docs/user-guide/overview.html) environments
* [Docker](https://www.docker.com/)/[Singularity](https://singularity.lbl.gov/) containers

## Comparison to other packages

### Features

This is a feature comparison of R packages that provide high-level parallelization of function calls from within R. The goal is to have the equivalent of an `lapply()` for HPC schedulers that can be used with one line of code.

It is not designed to provide optimal low-level cluster configuration (such as [`rmpi`](https://cran.r-project.org/web/packages/Rmpi/index.html), [`nws`](https://cran.r-project.org/web/packages/nws/index.html), but also [`snow`](https://cran.r-project.org/package=snow)) or a full-fledged workflow system (such as [`flowr`](https://github.com/sahilseth/flowr) or [Snakemake](https://snakemake.readthedocs.io/en/latest/)).

For a full list of R packages available in the different categories, see the [CRAN HPC view](https://cran.r-project.org/web/views/HighPerformanceComputing.html).

| | clustermq | batchtools / BatchJobs<sup>1</sup> | multicore, parallel |
| --- | --- | --- | --- |
| Parallelization | jobs | jobs or processes | processes |
| Schedulers | LSF, SGE, SLURM | LSF, SGE, Torque, PBS, SLURM | none |
| Scalability | high | moderate<sup>[BatchJobs#96](https://github.com/tudo-r/BatchJobs/issues/96)</sup> | low |
| Reproducible seeds | yes | yes | partial |
| Backend | [ZeroMQ](http://zeromq.org/) | nfs / [RSQLite](https://cran.r-project.org/web/packages/RSQLite/index.html) | [`fork()`](https://en.wikipedia.org/wiki/Fork_(system_call)) |
| Load balancing | yes | no | yes<sup>`mc.preschedule=FALSE`</sup> |
| Disk I/O | none | file / db query per call<sup>2</sup> | none |
| Overhead | TCP/IP packet per chunk | R process per function call<sup>2</sup> | negligible |
| Transparent remote access | yes | SSH workers but not scheduler | no |

<sup>1</sup> There is also a [`batch`](https://cran.r-project.org/web/packages/batch/index.html) package that was last updated in 2013 and superseded by [`BatchJobs`](https://github.com/tudo-r/BatchJobs)<br/>
<sup>2</sup> The documentation states one R process per chunk

### Performance

For running few long-running jobs on a scheduler, the choice of tool does arguably not matter because the run time is determined by the workers rather than the package that submits the function calls to the scheduler.

For many short-running jobs, however, this makes a difference.

Here, we compare how long it takes different HPC scheduler tools to submit, run and collect function calls of negligible processing time (multiplying a numeric value by 2). This serves to quantify the maximum throughput we can reach with `BatchJobs`, `batchtools` and `clustermq`.

![Overhead comparison](http://image.ibb.co/cRgYNR/plot.png)

Testing code is available at [github.com/mschubert/clustermq-performance](https://github.com/mschubert/clustermq-performance).

We find that `BatchJobs` is unable to process 10<sup>6</sup> calls or more but produces a reproducible `RSQLite` error. `batchtools` is able to process more function calls, but the file system practically limits it at about 10<sup>6</sup> calls. `clustermq` has no problems processing 10<sup>9</sup> calls, and is still faster than `batchtools` at 10<sup>6</sup> calls.