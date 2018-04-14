In some cases, it may be necessary to activate a specific computing environment on the scheduler jobs prior to starting up the worker. This can be, for instance, because *R* was only installed in a specific environment or container.

Examples for such environments or containers are:

* [Bash module](http://modules.sourceforge.net/) environments
* [Conda](https://conda.io/docs/user-guide/overview.html) environments
* [Docker](https://www.docker.com/)/[Singularity](https://singularity.lbl.gov/) containers

It should be possible to activate them in the job submission script (i.e., the template file). This is widely untested, but would look the following for the [LSF](LSF) scheduler (analogous for others):

```r
#BSUB-J {{ job_name }}[1-{{ n_jobs }}]  # name of the job / array jobs
#BSUB-o {{ log_file | /dev/null }}      # stdout + stderr
#BSUB-M {{ memory | 4096 }}             # Memory requirements in Mbytes
#BSUB-R rusage[mem={{ memory | 4096 }}] # Memory requirements in Mbytes
##BSUB-q default                        # name of the queue (uncomment)
##BSUB-W {{ walltime | 6:00 }}          # walltime (uncomment)

module load {{ bashenv | default_bash_env }}
# or: source activate {{ conda | default_conda_env_name }}
# or: your environment activation command
ulimit -v $(( 1024 * {{ memory | 4096 }} ))
R --no-save --no-restore -e 'clustermq:::worker("{{ master }}")'
```

This template still needs to be filled, so in the above example you need to pass either

```r
Q(..., template=list(bashenv="my environment name"))
```

or set it via an *.Rprofile* option:

```r
options(
    clustermq.defaults = list(bashenv="my default env")
)
```