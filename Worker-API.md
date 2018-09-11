

# Base API and schedulers

The main worker functions are wrapped in an `R6` class with the name of `QSys`. This provides a standardized API to the [lower-level messages](https://github.com/mschubert/clustermq/wiki/Message-specification) that are sent via [`rzmq`](https://github.com/ropensci/rzmq).

The base class itself is derived in scheduler classes that add the required functions for submitting and cleaning up jobs:

```
+ QSys
  |- Multicore
  |- LSF
  + SGE
    |- PBS
    |- Torque
  |- etc.
```

A pool of workers can be created using the `workers()` function, which instantiates an object of the corresponding `QSys`-derived scheduler class. See `?workers` for details.

```r
# start up a pool of three workers using the default scheduler
w = workers(n_jobs=3)

# if we make an unclean exit for whatever reason, clean up the jobs
on.exit(w$finalize())
```

# Worker startup

For workers that are started up via a scheduler, we do not know which machine they will run on. This is why we start up every worker with a TCP/IP address of the master socket that will distribute work.

This is achieved by the call to R common to all schedulers:

```sh
R --no-save --no-restore -e 'clustermq:::worker("{{ master }}")'
```

On the master's side, we wait until a worker sends data:

```r
# this will block until a worker is ready
w$receive_data()
```

# Common data and exports

Workers will start up without any knowledge of what they should process or how. In order to transfer initial data to the worker, we first create and serialize a list object with the following fields:

* `fun` - the function to call with iterated data
* `const` - the constant data each function call should receive
* `export` - objects that will be exported to the workers' `.GlobalEnv`
* `rettype` - character string which data type to return; e.g. `list`, `logical`
* `common_seed` - random seed for function calls; will be offset by job ID
* `token` - character string to identify this data set

```r
# create a reusable, serialized ZeroMQ object with the common data on the master
w$set_common_data(fun, const, export, rettype, common_seed, token)
```

```r
# send this object to a worker
w$send_common_data()
```

# Iterated data

# Custom calls

# Main event loop

```r
cmq_master <- function(config){
  on.exit(config$workers$finalize())
  while (not all results are in){
    msg <- config$workers$receive_data()
    cmq_conclude_build(msg = msg, config = config)
    if (!identical(msg$token, "set_common_data_token")){
      config$workers$send_common_data()
    } else if (cmq_work_remains(config)){
      cmq_send_target(config)
    } else {
      config$workers$send_shutdown_worker()
    }
  }
  if (config$workers$cleanup())
    on.exit()
}
```

An example of how this is implemented can be found here: https://github.com/ropensci/drake/blob/master/R/clustermq.R