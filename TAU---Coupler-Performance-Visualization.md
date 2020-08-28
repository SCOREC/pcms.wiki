Your spack install of wdmapp should already install `tau@develop+pthreads` as a default; this can be used for visualization.

Within the job submission directory, run the following
```
$ module unload darshan-runtime
$ spack load tau@develop
```
you might `export` these optional parameters
```
TAU_TRACE=0
TAU_OPTION=optVerbose
TAU_COMM_MATRIX=1
TAU_PROFILE_FORMAT=profile
TAU_CALLPATH=0
TAU_OPENMP_RUNTIME=0
TAU_TRACK_MEMORY_LEAKS=0
TAU_OPENMP_RUNTIME_EVENTS=0
TAU_OPTIONS=-optTauSelectFile=select.tau -optVerbose
TAU_TRACK_MESSAGE=1
TAU_CALLPATH_DEPTH=2
TAU_PROFILE=1
```
Also, ensure the coupler is compiled with this flag `-DPERFSTUBS_USE_TIMERS=ON`
Run the job using either the `batch` script method or the `effis` method, pointing to the correct `tau_exec` install

After the jobs runs successfully (TAU results are only produced after the application exits cleanly), there should be a `N` (number of processes) X 23 [0-22] profiles within the output `coupler` directory. Only a subset of these files are needed for visualization. Within this  `coupler` directory, run the following

```
$ mkdir final
$ cp profile.*.0.0 final
$ cd final
$ paraprof --pack tau-mpi.ppk
$ paraprof tau-mpi.ppk
``` 
This should display the visualization for the `N` processes run.
