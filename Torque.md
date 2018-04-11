In your `~/.Rprofile` on your computing cluster, use the SGE scheduler with a Torque template:

```r
options(
    clustermq.scheduler = "sge",
    clustermq.template.lsf = "/path/to/file/below"
)
```

The option `clustermq.template` should point to a Torque template file like the one below.

```r
#PBS -N {{ job_name }}
#PBS -l nodes={{ n_jobs }}:ppn=1,walltime={{ walltime | 30:00 }}
#PBS -o {{ log_file | /dev/null }}
#PBS -q default
#PBS -j oe

ulimit -v $(( 1024 * {{ memory | 4096 }} ))
R --no-save --no-restore -e 'clustermq:::worker("{{ master }}")'
```

In this file, `#PBS-*` defines command-line arguments to the `qsub` program.

* Queue: `#PBS -q default`. Use the queue with name *default*. This will most likely not exist on your system, so choose the right name (or comment out this line with an additional `#`)
* For other options, see the Torque documentation. Do not change the identifiers in curly braces (`{{ ... }}`), as they are used to fill in the right variables.

Once this is done, the package will use your settings and no longer warn you of the missing options.