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
ssh -R 54709:localhost:6687 <user@host>
```

Similarly, make sure these commands work on the **remote** machine:

```sh
# this needs to be configured for your user and password-less
ssh localhost

# test your remote forward *on host*
# this creates a forward that is accessible from the host network,
#   not only from localhost there
ssh -g -N -L 6123:localhost:54709 localhost
```

If you get a warning or error try again with `ssh -v` to enable verbose output.

If everything worked, you should have 2 SSH sessions still open:

* the forward (`-R`) you started from your local machine
* the forward (`-L`) you started from your remote machine

Now, we can check with [`netcat`](https://en.wikipedia.org/wiki/Netcat) if everything plays together nicely:

```sh
# set up an echo server using netcat on your local machine
# this should be the same port as the -R above
nc -l -p 6687

# test the forward *from the remote machine*
# this time, we connect to the local network forward we set up
nc localhost 6123
> write something that should show up on your local machine
```