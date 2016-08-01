In your `~/.Rprofile`, set the following options:

```
options = (
    clustermq.scheduler = "lsf",
    clustermq.template.lsf = "/path/to/file/below"
)
```

The option `clustermq.template.lsf` should point to a file like the one below.

`#BSUB-*` defines command-line arguments to the `bsub` program. For a full list, see [the documentation](http://www.vub.ac.be/BFUCC/LSF/man/bsub.1.html). Do not change the identifiers in curly braces (`{{ ... }}`), as they are used to fill in the right variables. What you can change is the default values (after `|`). Be sure to set the right queue, as the queue `default` will likely not exist on your system. Also, check your local setup if the memory values supplied are MiB or KiB.

```
#BSUB-J {{ job_name }}                  # name of the job / array jobs
#BSUB-g {{ job_group | /rzmq }}         # group the job belongs to
#BSUB-o {{ log_file | /dev/null }}      # stdout + stderr
#BSUB-M {{ memory | 4096 }}             # Memory requirements in Mbytes
#BSUB-R rusage[mem={{ memory | 4096 }}] # Memory requirements in Mbytes
#BSUB-q default                         # name of the queue

R --no-save --no-restore -e \
    'clustermq:::worker("{{ job_name }}", "{{ master }}", {{ memory }})'
```

Once this is done, the package will no longer warn you of the missing options.