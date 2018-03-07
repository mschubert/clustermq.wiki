In your `~/.Rprofile` on your computing cluster, set the following options:

```r
options(
    clustermq.scheduler = "slurm",
    clustermq.template.slurm = "/path/to/file/below"
)
```

The option `clustermq.template.slurm` should point to a SLURM template file like the one below.

```r
#!/bin/sh
#SBATCH --job-name={{ job_name }}
#SBATCH --partition=default
#SBATCH --output={{ log_file | /dev/null }} # you can add .%a for array index
#SBATCH --error={{ log_file | /dev/null }}
#SBATCH --mem-per-cpu={{ memory | 4096 }}
#SBATCH --array=1-{{ n_jobs }}

ulimit -v $(( 1024 * {{ memory | 4096 }} ))
R --no-save --no-restore -e 'clustermq:::worker("{{ master }}")'
```

In this file, `#SBATCH` defines command-line arguments to the `sbatch` program.

* Queue: `SBATCH --partition default`. Use the queue with name *default*. This will most likely not exist on your system, so choose the right name (or comment out this line with an additional `#`)
* For other options, see [the SLURM documentation](https://slurm.schedmd.com/sbatch.html). Do not change the identifiers in curly braces (`{{ ... }}`), as they are used to fill in the right variables.

Once this is done, the package will use your settings and no longer warn you of the missing options.