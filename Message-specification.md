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
* Field has to be `time` with a object returned by `Sys.time()`

### Master

`DO_SETUP`

* Message contains common data, like the function to call and its arguments
* Required fields are: `fun`, `const`, `export`, `rettype`, `common_seed`, `token`
* Worker will respond with `WORKER_READY`

`DO_CHUNK`

* Chunk of iterated arguments for the worker
* Field has to be `chunk`, a `data.frame` where each row is a call and columns are arguments
* Row names of `chunk` are used as call IDs

`DO_CALL`

* ***not yet implemented, likely to support drake***
* Perform a specific function call
* Needs fields of both `DO_SETUP` and `DO_CHUNK`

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

### Single-use workers, no proxy

* `WORKER_UP`
  * `DO_SETUP`
* `WORKER_READY` *[repeat]*
  * `DO_CHUNK` *[repeat]*
* `WORKER_READY`
  * `WORKER_STOP`
* `WORKER_DONE`

### drake *(proposed, not implemented)*

* `WORKER_UP` *[repeat]*
  * `DO_CALL` *[repeat]*
* `WORKER_UP`
  * `WORKER_STOP`
* `WORKER_DONE`