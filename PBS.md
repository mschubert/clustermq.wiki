In your `~/.Rprofile` on your computing cluster, use the SGE scheduler with a PBS template:

```r
options(
    clustermq.scheduler = "sge",
    clustermq.template.lsf = "/path/to/file/below"
)
```

The option `clustermq.template` should point to a PBS template file like the one below.

```r
#PBS -N {{ job_name }}
#PBS -l select=1:ncpus={{ cores | 1 }}
#PBS -l nodes=1:ppn={{ n_jobs }}
#PBS -l walltime={{ walltime | 1:00:00 }}
#PBS -q default
#PBS -o {{ log_file | /dev/null }}
#PBS -j oe

ulimit -v $(( 1024 * {{ memory | 4096 }} ))
R --no-save --no-restore -e 'clustermq:::worker("{{ master }}")'
```

In this file, `#PBS-*` defines command-line arguments to the `qsub` program.

* Queue: `#PBS-q default`. Use the queue with name *default*. This will most likely not exist on your system, so choose the right name (or comment out this line with an additional `#`)
* For other options, see the PBS documentation. Do not change the identifiers in curly braces (`{{ ... }}`), as they are used to fill in the right variables.

Once this is done, the package will use your settings and no longer warn you of the missing options.