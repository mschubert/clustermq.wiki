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