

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