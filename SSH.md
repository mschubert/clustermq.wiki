## Setup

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

## Troubleshooting

Before trying remote schedulers via SSH, make sure that the scheduler works when you first connect to the cluster and run a job from there.

If the terminal is stuck at

```
Connecting <user@host> via SSH ...
```

make sure that each step of your SSH connection works by typing the following commands in your **local** terminal and make sure that you don't get errors or warnings in each step:

```sh
# test your ssh login that you set up in ~/.ssh/config
# if this fails you have not set up SSH correctly
ssh <user@host>

# test port forwarding from 54709 remote to 6687 local (ports are random)
# if the fails you will not be able to use clustermq via SSH
ssh -R 54709:localhost:6687 <user@host> R --vanilla
```

If you get an `Command not found: R` error, make sure your `$PATH` is set up
correctly in your `~/.bash_profile` and/or your `~/.bashrc` (depending on
your cluster config you might need either).

If you get a SSH warning or error try again with `ssh -v` to enable verbose output.

If the forward itself works, set the following option in your `~/.Rprofile`:

```
options(clustermq.ssh.log = "~/ssh_proxy.log")
```

This will create a log file *on the remote server* that will contain any errors
that might have occurred during `ssh_proxy` startup.