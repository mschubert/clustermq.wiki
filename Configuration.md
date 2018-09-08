# Setting up the scheduler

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

# Compute environments

In some cases, it may be necessary to activate a specific computing environment on the scheduler jobs prior to starting up the worker. This can be, for instance, because *R* was only installed in a specific environment or container. Compute environments [can be activated from the template file](https://github.com/mschubert/clustermq/wiki/Environments).

Examples for such environments or containers are:

* [Bash module](http://modules.sourceforge.net/) environments
* [Conda](https://conda.io/docs/user-guide/overview.html) environments
* [Docker](https://www.docker.com/)/[Singularity](https://singularity.lbl.gov/) containers

# SSH connector

There are reasons why you might prefer to not to work on the computing cluster directly but rather on your local machine instead. [Rstudio](https://www.rstudio.com/) is an excellent local IDE, it's more responsive than and feature-rich than browser-based solutions ([RStudio server](https://www.rstudio.com/products/rstudio/download-server/), [Project Jupyter](http://jupyter.org/)), and it avoids X forwarding issues when you want to look at plots you just made.

Using this setup, however, you lost access to the computing cluster. Instead, you had to copy your data there, and then submit individual scripts as jobs, aggregating the data in the end again. `clustermq` is trying to solve this by providing a transparent SSH interface (available in the [`develop`](https://github.com/mschubert/clustermq/tree/develop) branch).

In order to use `clustermq` from your local machine, the package needs to be installed on both there and on the computing cluster. On the computing cluster, [set up your scheduler](https://github.com/mschubert/clustermq/wiki#setting-up-the-scheduler) and make sure `clustermq` runs there without problems. On your local machine, add the following options in your `~/.Rprofile`:

```r
options(
    clustermq.scheduler = "ssh",
    clustermq.ssh.host = "user@host" # use your user and host, obviously
)
```

We recommend that you [set up SSH keys](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server) for password-less login.