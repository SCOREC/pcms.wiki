#### VERSIONS USED 

The GENE version used is from the `rpi` branch of https://github.com/phyboyzhang/gene 

The XGC version used is the `rpi` branch of https://github.com/wdmapp/XGC-Devel 

The coupler version is https://github.com/Damilare06/wdmapp_coupling/tree/perfstubs built using my local `spack  setup` with the flag -DPERFSTUBS_USE_TIMERS=ON 

The run scripts are adapted from the `effisConfigs` branch of https://github.com/SCOREC/testcases 
We are running (1 to 25 timesteps of) the circular testcase provided by Gabriele at the `effisConfigs` branch of git@github.com:SCOREC/testcases


#### SUGGESTED APPROACH

Preliminary Actions
- Removing print statements from those loops, and when possible
- Optimizing the most time-consuming loops in function 
- Precomputing any data used by multiple/all loop iteration


In-depth actions

https://drive.google.com/file/d/1XrkMphFjJ8IGPxJUWze_-Gj_92huuply/view?usp=sharing[Here] is an image of the most expensive routines within the coupler and for which we are seeking hardware-level optimization using `tau`, which should have the following properties:

- We propose to use `tau` hardware counter to identify cache misses
- Begin at the function level and possibly with only one function at first
- Show the cache performance within the functions; thereby facilitating cache-friendliness.
- This `tau` implementation should be able to ignore `adios2` and `mpi` noise/ output for ease of tracing.
- Which TAU counters to use?
- How will you measure/record the?

#### Optimizing the Most Expensive routine - `AssemDensiSendtoPart3`

At a high level, 4 phases have been identified within `AssemDensiSendtoPart3`

- [setup1](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L460-L469): creating the global 3D array
- [setup2](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L486-L530): transferring some local and interpolated density values into the global array
- [exchange](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L536-L583): performing the mpi_gather and reshuffle in the z direction
- [cleanup](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L585-L603): freeing allocated memory

Preliminary timing results show that

``` 
 5731 rank 1 setup1 took 0.009642 seconds
 5732 rank 0 setup1 took 0.009823 seconds
 5733 rank 2 setup1 took 0.025053 seconds
 5734 rank 3 setup1 took 0.025047 seconds

 5735 rank 1 setup2 took 1.436609 seconds
 5736 rank 0 setup2 took 1.469711 seconds
 5741 rank 2 setup2 took 3.735463 seconds
 5742 rank 3 setup2 took 3.735804 seconds

 5737 rank 0 exchange took 0.113759 seconds
 5738 rank 1 exchange took 0.140350 seconds
 5743 rank 2 exchange took 0.237557 seconds
 5744 rank 3 exchange took 0.236666 seconds

 5739 rank 0 cleanup took 0.000424 seconds
 5740 rank 1 cleanup took 0.000430 seconds
 5745 rank 2 cleanup took 0.000416 seconds
 5746 rank 3 cleanup took 0.000384 seconds
```

Notes:
- `setup2` was the most expensive and should be optimized, if feasible.

- `setup1` and `cleanup` are performed for each timestep; this is not optimal, considering they involve constant-sized allocations and deallocations.

#### Actions

- **Code Cleanup**: Remove the fixed-size memory allocations and deallocations that occurs for each timestep within the most expensive routine - `AssemDensiSendtoPart3`. 
  - Expectation: No apparent time saving but better code and memory use.
  - Result: This has been done and the code for this is found https://github.com/Damilare06/wdmapp_coupling/blob/5d1fd90aa41ba118cbdfd0652e1945d9ac0fbd6d/src/dataprocess.cc[here].

- **Reduce copying**: Based on the results shown in this git issue, https://github.com/SCOREC/wdmapp_coupling/issues/95 .The second step would be to minimize the copying within the `setup2` phase defined https://github.com/Damilare06/wdmapp_coupling/blob/5d1fd90aa41ba118cbdfd0652e1945d9ac0fbd6d/src/dataprocess.cc#L548-L568[here] to gain some performance (since it is the most expensive chunk of the routine).
   - Expectation: Eliminating the iterative copy should gain some performance.
   - Results: My [attempt](https://github.com/Damilare06/wdmapp_coupling/blob/dca9052edbfd7e0a7199d2f5da40c70333cdfbe7/src/dataprocess.cc#L547) to use `std::copy` proved difficult (and returns a seg-fault) as the third dimension of the `densinterpo` and `loc_data` has a varying size `p3->mylk0[i]`
