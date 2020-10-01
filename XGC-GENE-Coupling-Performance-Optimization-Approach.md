## Versions Used

- The GENE version used is from the `rpi` branch of [GENE](https://github.com/phyboyzhang/gene)
- The XGC version used is the `rpi` branch of [XGC](https://github.com/wdmapp/XGC-Devel)
- [This](https://github.com/Damilare06/wdmapp_coupling/tree/perfstubs) is the coupler version used, built using my local `spack  setup` with the flag `-DPERFSTUBS_USE_TIMERS=ON`
- The run script is [here](https://github.com/Damilare06/testcases/tree/effisConfigs).We are running (1 to 25 timesteps of) the circular testcase provided by Gabriele


## Existing Performance Overview

![Cut comparison](https://github.com/Damilare06/wdmapp_coupling/blob/9747a60f2fc6065d6d0e4c4ae6efee904b859910/ccomparison-25.jpg)

The image above shows the most expensive routines within the coupler and for which we are seeking optimization using `TAU`. It also shows the load imbalance, which can be attributed to the parallelization (with most expensive routines not being done by all processes because they represent different dimensions). This imbalance might also be minimized.

## Software Optimization Actions
1. Remove and/or minimize print statements within loops (where possible)
2. Precompute constant (non-changing) data used in multiple/all loop iteration e.g. (RK loops)
3. Identify and optimize the most time-consuming loops in function 

### Optimizing the Most Expensive routine - `AssemDensiSendtoPart3`

At a high level, 4 phases have been identified within `AssemDensiSendtoPart3`

1. [setup1](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L460-L469): creating the global 3D array to contain the density values from all processes 
2. [setup2](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L486-L530): transferring some local and interpolated density values into the global array at the correct indices
3. [exchange](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L536-L583): performing the mpi_gather and reshuffle in the z-direction
4. [cleanup](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/dataprocess.cc#L585-L603): freeing allocated memory

Preliminary `MPI_Wtime` timing for the 4 phases within the routine shows that:

![phase timing](https://github.com/Damilare06/wdmapp_coupling/blob/perfstub/Assem-timing-1.jpg)

Notes:
- `setup2` was the most expensive and should be optimized, if feasible.
- `setup1` and `cleanup` are performed for each timestep; this is not optimal, considering they involve constant-sized allocations and deallocations.

#### Optimization Steps

**Code Cleanup**: This involves removing the fixed-size memory allocations and deallocations that occurs during each RK loop (within the routine). This is expected to offer no significant time saving but it would promote better coding practice and efficient memory use during production runs. A [version](https://github.com/Damilare06/wdmapp_coupling/blob/5d1fd90aa41ba118cbdfd0652e1945d9ac0fbd6d/src/dataprocess.cc) of this routine has been modified to include this change. Further action would be to replicate similar allocation and deallocation extractions to be outside the loop for other routines.

**Reduce copying**: Based on the results shown above, `setup2` should be optimized via minimizing the copying shown [here](https://github.com/Damilare06/wdmapp_coupling/blob/5d1fd90aa41ba118cbdfd0652e1945d9ac0fbd6d/src/dataprocess.cc#L548-L568) to gain some performance (since it is the most expensive chunk of the routine as it occurs every RK loop). This copying involves creating a local buffer to hold the interpolated density values prior to the transformation from gene's `xyz` coordinates to xgc planes. We expect this to give a more significant performance gain. 

From sources such as [here](http://www.cplusplus.com/forum/general/103106/), `std::copy` is deemed a fast copying function within the C++ library. So we decided to use it to copy the entire buffer from `&densinterpo[0][0][0]` to `&densinterpo[0][0][0]+(p1->li0)*(p1->lj0)*(p3->mylk0[p1->li0])` into the buffer, starting at `&loc_data[0][0][0]`. My [attempt](https://github.com/Damilare06/wdmapp_coupling/blob/dca9052edbfd7e0a7199d2f5da40c70333cdfbe7/src/dataprocess.cc#L547) to use `std::copy` proved difficult (the copy is works but the values copied appear to be wrong and returns a `seg-fault`) as the third dimension of the `densinterpo` and `loc_data` has a varying size `p3->mylk0[i]`. My guess is that since `p3->mylk0[i]` varies on each process, this is not a `regular` 3D memory chunk that can be copied using this method.

Alternatively, I used a pointer copy method seen here [here](https://github.com/Damilare06/wdmapp_coupling/blob/0a56e7731782e5913bbb9b83e4b5fe0256c1fd9a/src/dataprocess.cc#L550) but got no performance gain (most likely given its deployment within the loop).

## Hardware Optimization Actions

In the event that the above software optimization actions fail to deliver desirable improvements, we would use the `TAU` hardware performance counters for performance analysis, including identifying cache misses and FLOPS measurement. This approach would be tested on a single function (considering a function-level analysis) to highlight the cache performance within the function; thereby verifying and improving cache-friendliness, if lacking. Also, this `TAU` implementation would be setup to ignore `adios2` and `mpi` noise/ output for ease of tracing. Once at this stage of the analysis, some decisions have to be made such as deciding what events to measure, how many `TAU` counters to use (papi, cpu, linux) and how to ignore timing for the adios2 and mpi routines. Given Summit's support of `papi`, the `TAU` papi counter would be used. The expectation for this action is that it points to hotspots within the functions identified by tau timers that can be optimized, either for memory optimization or for performance improvement.


**UPDATE**
I proceeded to optimize the initialization (to 0) of some arrays within the routines by utilizing the calloc method as shown [here](https://github.com/Damilare06/wdmapp_coupling/blob/ce5f5fe72b982db16be4501a119c9da1d604f349/src/dataprocess.cc#L567). However, there were no gains.  Moreover, `AssemDensiSendtoPart3` involved only dense matrix operations and some answers to the questions raised on the 09/24/20 meeting are listed below. 

For each RK loop, there is a loop over each node in the toroidal space (y-direction) and a nested loop over each node in the radial direction (r ~ each flux surface), that does the following:

What are the operands? 
1. Sum the count of all nodes from the beginning of the coupling regime to the current flux surface for the xgc mesh [here](https://github.com/Damilare06/wdmapp_coupling/blob/ce5f5fe72b982db16be4501a119c9da1d604f349/src/dataprocess.cc#L609)
2. From this beginning node, copy all nodal density values from a `tmp` 2D array into a 1D array [here](https://github.com/Damilare06/wdmapp_coupling/blob/ce5f5fe72b982db16be4501a119c9da1d604f349/src/dataprocess.cc#L612)
3. Multiply the values in this 1d vector by a normalizing scalar value and save the value in a global 1d density array [here](https://github.com/Damilare06/wdmapp_coupling/blob/ce5f5fe72b982db16be4501a119c9da1d604f349/src/dataprocess.cc#L619)

Potential options for improving it 
1. Attempt condensing the operations into fewer loops instead of multiple loops within each other
2. Use libraries that offer performance gains to perform certain multiplications.


How much time are we spending in this routine? The percentage of time spent in this routine for each process is shown below![Mean time for 25 time steps](https://github.com/Damilare06/wdmapp_coupling/blob/9cb6e1a1564edf34a381cdc7b651a268ffea86ff/25-assem-mean.jpg).


#### Load balancing

The domain decomposition is given as (x,y,z) = (2,1,2); with no decomposition in the y-direction - like there is less variance/ activity in the y-direction across processes, hence the minimal process used. ![domain decomposition](https://github.com/Damilare06/wdmapp_coupling/blob/4fadea6594460cbe173a823efb687c09e732b152/domain_decomp.jpg)

From the [issue](https://github.com/SCOREC/wdmapp_coupling/issues/95), it readily becomes apparent that the major difference between processes 0-1 and 2-3 is the `blockcount` variable (which changes by a factor of >2.5) which is similar to the load imbalances we observed from the tau performance analysis. Thus it is safe to say that the load imbalances observed within the coupler are a function of this

What does `blockcount` represent? From the code, it represents
`blockcount` is seen to be a sum of nodes across relevant flux surfaces and can be seen [here](https://github.com/SCOREC/wdmapp_coupling/blob/1fa8726657fa356561e015ece53d7a23501eeab4/src/importpart3mesh.cc#L136)

```
741 x rank: 0, z rank: 1, li0: 90, li1: 0
742 x rank: 1, z rank: 1, li0: 90, li1: 90
743 x rank: 1, z rank: 0, li0: 90, li1: 90
744 x rank: 0, z rank: 0, li0: 90, li1: 0
```
The above shows the values of some variables used in its computation

Furthermore,

```
760 x rank: 0, z rank: 1, p1->blockcount: 2160, p3->blockcount: 62213
761 x rank: 0, z rank: 0, p1->blockcount: 2160, p3->blockcount: 62213
762 versurf[xl]: 69
763 versurf[xl]: 76
764 versurf[xl]: 82
765 versurf[xl]: 88
...
3638 versurf[xl]: 1332
3639 versurf[xl]: 1342
3640 versurf[xl]: 1351
3641 versurf[xl]: 1361
...
3644 x rank: 1, z rank: 0, p1->blockcount: 2160, p3->blockcount: 160326
3645 x rank: 1, z rank: 1, p1->blockcount: 2160, p3->blockcount: 160326
```

From the above output, GENE's `blockcount` appear to be the same on all 4 processes but xgc's doesnt
Also, the value of `versurf[xl]` which is the number of nodes on the `xl` surface appears to be increasing, hinting to the increasing node counts as the flux surface size increases radially. Thus, this is most likely the reason for the increasing `blockcount` size.
