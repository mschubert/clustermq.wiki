# ZeroMQ

The `rzmq` package (which this package depends on) needs the system library ZeroMQ.

```sh
# You can skip this step on Windows and macOS, the rzmq binary has it
brew install zeromq # Linuxbrew, Homebrew on macOS
conda install zeromq # Conda
sudo apt-get install libzmq3-dev # Ubuntu
sudo yum install zeromq3-devel # Fedora
pacman -S zeromq # Arch Linux
```

More details can be found at the [rzmq project README](https://github.com/ropensci/rzmq#installation).

# R package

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