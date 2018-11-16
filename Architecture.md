## Architecture

The framework is a master-slave architecture, communicate through RPC.
```
       / slave 
master - slave
       \ slave
         ...
```
### Master
Master is responsible for loading and parsing benchmark configuration and allocating jobs to slaves to execute the benchmark.

### Slave
All slaves execute benchmark at the same time to evaluate the performance.