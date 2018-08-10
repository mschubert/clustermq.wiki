Communication between the `master` (main event loop) and workers (`QSys` base class) is organised in *messages*. These are chunks of serialized data with an `id` field, and other data that is required for this type of message.

## Messages per type

Below, the message `id` is listed with the additional fields per message.

### Worker

`WORKER_UP`

* Message ID indicating worker is accepting data
* Field has to be `worker_id` to master or empty to ssh_proxy
* Answer is serialized common data (`fun`, `const`, and `seed`) or `redirect` (with URL where worker can get data)

`WORKER_READY`

* Message ID indicating worker is accepting chunks
* It may contain the field `result` with a finished chunk
* If processing failed, `result` is an object of type `error`
* If success, `result` is a list with the following vectors:
  * `result` is a named `rettype` with results
  * `warnings` is a list with warning messages of individual calls
  * `errors` is a list with error messages of individual calls

`WORKER_DONE`

* Message ID indicating worker is shutting down
* Worker will send this in response to `WORKER_STOP`
* Field has to be `time` (from `Sys.time()`), `mem` (max memory used) and `calls` (number of processed calls)

`WORKER_ERROR`

* Some error occurred in processing flow (not the function calls themselves)
* Field `msg` is describing the error
* Master will shut down after receiving this signal

### Master

`DO_SETUP`

* Message contains common data, like the function to call and its arguments
* Required fields are: `fun`, `const`, `export`, `rettype`, `common_seed`, `token`
* Worker will respond with `WORKER_READY`

`DO_CHUNK`

* Chunk of iterated arguments for the worker
* Field has to be `chunk`, a `data.frame` where each row is a call and columns are arguments
* Row names of `chunk` are used as call IDs

`DO_CALL` (new in `0.8.5`)

* Evaluate a specific expression on the worker
* Needs fields `expr` (the expression to be evaluated) and `env` (list environment to evaluate it in)

`WORKER_WAIT`

* Instruct the worker to wait `wait` seconds
* Worker will respond with `WORKER_READY`

`WORKER_STOP`

* Instruct the worker to exit its main event loop
* This message has no fields

### Proxy

*no documentation yet*

## Control flow stages

The convention here is

* worker > master
  * master > worker

### Batch processing, no proxy

This is the default use case for `Q`, `Q_rows`. It will set the common data (`DO_SETUP`; function to call, constant arguments, exported data, random seed) once and then provide chunks of arguments (`DO_CHUNK`) as `data.frame`s for batch processing.

* `WORKER_UP`
  * `DO_SETUP`
* `WORKER_READY` *[repeat]*
  * `DO_CHUNK` *[repeat]*
* `WORKER_READY`
  * `WORKER_STOP`
* `WORKER_DONE`

### Evaluating custom expressions

This can be mixed with batch processing, as long as `DO_SETUP` is called before `DO_CHUNK` (otherwise it will cause `WORKER_ERROR` on token mismatch).

* `WORKER_UP` or `WORKER_READY` *[repeat]*
  * `DO_CALL` *[repeat]*
* `WORKER_READY`
  * `WORKER_STOP`
* `WORKER_DONE`

