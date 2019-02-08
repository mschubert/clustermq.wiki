# Debugging workers

Function calls evaluated by workers are wrapped in event handlers, which means that even if a call evaluation throws an error, this should be reported back to the main R session.

However, there are reasons why workers might crash, and in which case they can not report back. These include:

* A segfault in a low-level process
* Process kill due to resource constraints (e.g. walltime)
* Reaching the wait timeout without any signal from the master process
* Probably others

In this case, it is useful to have the worker(s) create a log file that will also include events that are not reported back. It can be requested using:

```r
Q(..., template=list(log_file="/path/to.file"))
```

Note that `log_file` is a template field of your scheduler script, and hence needs to be present there in order for this to work. The default templates all have this field included.

In order to log each worker separately, some schedulers support wildcards in their log file names. For instance:

* LSF: `log_file="/path/to.file.%I"`
* Slurm: `log_file="/path/to.file.%a"`

Your scheduler documentation will have more details about the available options.

When reporting a bug that includes worker crashes, please always include a log file.

# SSH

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

If the forward itself works, set the following option in your *local* `~/.Rprofile`:

```r
options(clustermq.ssh.log = "~/ssh_proxy.log")
```

This will create a log file *on the remote server* that will contain any errors
that might have occurred during `ssh_proxy` startup.