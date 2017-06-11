In your `~/.Rprofile` on your computing cluster, set the following options:

```r
options(
    clustermq.scheduler = "lsf",
    clustermq.template.lsf = "/path/to/file/below"
)
```

The option `clustermq.template.lsf` should point to a LSF template file like the one below.

```r
#BSUB-J {{ job_name }}                  # name of the job / array jobs
#BSUB-g {{ job_group | /rzmq }}         # group the job belongs to
#BSUB-o {{ log_file | /dev/null }}      # stdout + stderr
#BSUB-M {{ memory | 4096 }}             # Memory requirements in Mbytes
#BSUB-R rusage[mem={{ memory | 4096 }}] # Memory requirements in Mbytes
#BSUB-q default                         # name of the queue
##BSUB-W {{ walltime | 6:00 }}          # walltime; not used by default

ulimit -v $(( 1024 * {{ memory | 4096 }} ))
R --no-save --no-restore -e \
    'clustermq:::worker("{{ job_name }}", "{{ master }}", {{ memory | 4096 }})'
```

In this file, `#BSUB-*` defines command-line arguments to the `bsub` program.

* Memory: defined by `BSUB-M` and `BSUB-R`. Check your local setup if the memory values supplied are MiB or KiB, default is `4096` if not requesting memory when calling `Q()`
* Queue: `BSUB-q default`. Use the queue with name *default*. This will most likely not exist on your system, so choose the right name (or comment out this line with an additional `#`)
* Walltime: `BSUB-W {{ walltime }}`. Set the maximum time a job is allowed to run before being killed. The default here is to disable this line. If you enable it, enter a fixed value or pass the `walltime` argument to each function call. The way it is written, it will use 6 hours if no arguemnt is given.
* For other options, see [the LSF documentation](http://www.vub.ac.be/BFUCC/LSF/man/bsub.1.html) and add them via `#BSUB-*` (where `*` represents the argument)
* Do not change the identifiers in curly braces (`{{ ... }}`), as they are used to fill in the right variables

Once this is done, the package will use your settings and no longer warn you of the missing options.