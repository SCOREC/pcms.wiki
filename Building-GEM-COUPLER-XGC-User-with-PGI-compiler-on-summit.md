### Build GEM and XGC-User with PGI compiler on summit 

The GEM branch is here: https://github.com/phyboyzhang/GEM-parallel-coupling/tree/gemcmake

The XGC-User branch is here: https://github.com/Damilare06/XGC-User

To build GEM and XGC-User, the first step is to replace "ADIOS2_dir" in GEM's Makefile-summit and XGC-User's build/make.inc.summit by "/gpfs/alpine/csc143/world-shared/jyc/summit/sw/adios2/v2.6.0-367-g15b8642/pgi19.9"

The rest procedure are given in README.md:  https://github.com/phyboyzhang/testcases/tree/gem_summit_test  

### Build COUPLER with PGI compiler on summit

The coupler branch is here: https://github.com/phyboyzhang/wdmapp_coupling-1/tree/gemxgc
and https://github.com/Damilare06/wdmapp_coupling/tree/gemxgc

The loaded modules are:   1) python/2.7.15   3) cmake/3.17.3   5) spectrum-mpi/10.3.1.2-20200121   7) fftw/3.3.8
  2) cuda/10.1.105   4) pgi/20.4       6) netlib-lapack/3.8.0

To build it, the first step is to replace "ADIOS2_dir" in CMake/find_dependencies_summit by "/gpfs/alpine/csc143/world-shared/jyc/summit/sw/adios2/v2.6.0-367-g15b8642/pgi19.9"

Then, under coupler fold
```
mkdir build
cmake .. -DBUILD_TESTING=OFF
```

The test case to run the codes is given here: https://github.com/phyboyzhang/testcases/tree/gem_summit_test

