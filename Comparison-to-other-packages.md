# Features

This is a feature comparison of R packages that provide high-level parallelization of function calls from within R. The goal is to have the equivalent of an `lapply()` for HPC schedulers that can be used with one line of code.

It is not designed to provide optimal low-level cluster configuration (such as [`rmpi`](https://cran.r-project.org/web/packages/Rmpi/index.html), [`nws`](https://cran.r-project.org/web/packages/nws/index.html), but also [`snow`](https://cran.r-project.org/package=snow)) or a full-fledged workflow system (such as [`flowr`](https://github.com/sahilseth/flowr) or [Snakemake](https://snakemake.readthedocs.io/en/latest/)).

For a full list of R packages available in the different categories, see the [CRAN HPC task view](https://cran.r-project.org/web/views/HighPerformanceComputing.html).

| | clustermq | batchtools / BatchJobs<sup>1</sup> | multicore, parallel |
| --- | --- | --- | --- |
| Parallelization | jobs | jobs or processes | processes |
| Schedulers | LSF, SGE, SLURM, Torque, PBS | LSF, SGE, SLURM, Torque, PBS, OpenLava, Docker Swarm | none |
| Scalability | high | moderate<sup>[BatchJobs#96](https://github.com/tudo-r/BatchJobs/issues/96)</sup> | low |
| Reproducible seeds | yes | yes | partial |
| Backend | [ZeroMQ](http://zeromq.org/) | nfs / [RSQLite](https://cran.r-project.org/web/packages/RSQLite/index.html) | [`fork()`](https://en.wikipedia.org/wiki/Fork_(system_call)) |
| Load balancing | yes | no | yes<sup>`mc.preschedule=FALSE`</sup> |
| Disk I/O | none | file / db query per call<sup>2</sup> | none |
| Overhead | TCP/IP packet per chunk | R process per function call<sup>2</sup> | negligible |
| Transparent remote access | yes | SSH workers but not scheduler | no |

<sup>1</sup> There are also more specialized packages like [`batch`](https://cran.r-project.org/web/packages/batch/index.html) and [`rslurm`](https://cran.r-project.org/web/packages/rslurm/index.html). See the [HPC task view](https://cran.r-project.org/web/views/HighPerformanceComputing.html) for details.<br/>
<sup>2</sup> The documentation states one R process per chunk

# Performance

For running few long-running jobs on a scheduler, the choice of tool does arguably not matter because the run time is determined by the workers rather than the package that submits the function calls to the scheduler.

For many short-running jobs, however, this makes a difference.

Here, we compare how long it takes different HPC scheduler tools to submit, run and collect function calls of negligible processing time (multiplying a numeric value by 2). This serves to quantify the maximum throughput we can reach with `BatchJobs`, `batchtools` and `clustermq`.

![Overhead comparison](http://image.ibb.co/cRgYNR/plot.png)

Testing code is available at [github.com/mschubert/clustermq-performance](https://github.com/mschubert/clustermq-performance).

We find that `BatchJobs` is unable to process 10<sup>6</sup> calls or more but produces a reproducible `RSQLite` error. `batchtools` is able to process more function calls, but the file system practically limits it at about 10<sup>6</sup> calls. `clustermq` has no problems processing 10<sup>9</sup> calls, and is still faster than `batchtools` at 10<sup>6</sup> calls.