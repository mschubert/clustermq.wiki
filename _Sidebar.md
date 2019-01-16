# User guide

### [Installation](https://github.com/mschubert/clustermq/wiki/Installation)
* [ZeroMQ](https://github.com/mschubert/clustermq/wiki/Installation#zeromq)
* [R package](https://github.com/mschubert/clustermq/wiki/Installation#r-package)

### [Configuration](https://github.com/mschubert/clustermq/wiki/Configuration)
* [Testing locally](https://github.com/mschubert/clustermq/wiki/Configuration#testing-locally)
* [Setting up the scheduler](https://github.com/mschubert/clustermq/wiki/Configuration#setting-up-the-scheduler)
* [Compute environments](https://github.com/mschubert/clustermq/wiki/Configuration#compute-environments)
* [SSH connector](https://github.com/mschubert/clustermq/wiki/Configuration#ssh-connector)

### [Usage](https://github.com/mschubert/clustermq/wiki/Usage)
* [The `Q` function](https://github.com/mschubert/clustermq/wiki/Usage#the-q-function)
* [Examples](https://github.com/mschubert/clustermq/wiki/Usage#examples)
* [As parallel `foreach` backend](https://github.com/mschubert/clustermq/wiki/Usage#as-parallel-foreach-backend)
* [With `drake`](https://github.com/mschubert/clustermq/wiki/Usage#with-drake)

### [Troubleshooting](https://github.com/mschubert/clustermq/wiki/Troubleshooting)
* [Debugging workers](https://github.com/mschubert/clustermq/wiki/Troubleshooting#debugging-workers)
* [SSH](https://github.com/mschubert/clustermq/wiki/Troubleshooting#ssh)

### [Comparison to other packages](https://github.com/mschubert/clustermq/wiki/Comparison-to-other-packages)
* [Features](https://github.com/mschubert/clustermq/wiki/Comparison-to-other-packages#features)
* [Performance](https://github.com/mschubert/clustermq/wiki/Comparison-to-other-packages#performance)

# Technical documentation

### [Worker API](https://github.com/mschubert/clustermq/wiki/Worker-API)
* [Base API and schedulers](https://github.com/mschubert/clustermq/wiki/Worker-API#base-api-and-schedulers)
* [Worker startup](https://github.com/mschubert/clustermq/wiki/Worker-API#worker-startup)
* [Common data and exports](https://github.com/mschubert/clustermq/wiki/Worker-API#common-data-and-exports)
* [Iterated data](https://github.com/mschubert/clustermq/wiki/Worker-API#iterated-data)
* [Custom calls](https://github.com/mschubert/clustermq/wiki/Worker-API#custom-calls)
* [Main event loop](https://github.com/mschubert/clustermq/wiki/Worker-API#main-event-loop)

### [ZeroMQ message specification](https://github.com/mschubert/clustermq/wiki/ZeroMQ-message-specification)
* [Messages per type](https://github.com/mschubert/clustermq/wiki/ZeroMQ-message-specification#messages-per-type)
* [Control flow stages](https://github.com/mschubert/clustermq/wiki/ZeroMQ-message-specification#control-flow-stages)

# Appendix: Scheduler templates
* [LSF](https://github.com/mschubert/clustermq/wiki/LSF)
* [SGE](https://github.com/mschubert/clustermq/wiki/SGE)
* [SLURM](https://github.com/mschubert/clustermq/wiki/SLURM)
* [PBS](https://github.com/mschubert/clustermq/wiki/PBS)
* [Torque](https://github.com/mschubert/clustermq/wiki/Torque)