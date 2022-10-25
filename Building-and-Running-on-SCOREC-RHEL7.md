## Overview

The following instructions will install the full stack of software for the WDMCoupler.  They were tested on the `blockade` system.

## Setup Environment

Run the following commands to setup your environment.

```
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core 
module use /opt/scorec/spack/v0154_2/lmod/linux-rhel7-x86_64/Core
module use /opt/scorec/modules
module load gcc/10.1.0 cmake cuda/11.4 mpich/3.3.2 fftw/3.3.8
```

## Install Dependencies


### catch2

```
git clone -b v2.13.8 https://github.com/catchorg/Catch2

cmake -S Catch2 -B buildCatch2 -DCMAKE_INSTALL_PREFIX=buildCatch2/install 

cmake --build buildCatch2 -j2 --target install
```

### adios2

```
git clone git@github.com:ornladios/ADIOS2.git
bdir=buildAdios2
cmake -S ADIOS2/ -B $bdir -DCMAKE_INSTALL_PREFIX=$bdir/install -DADIOS2_USE_CUDA=OFF
cmake --build $bdir --target install -j8
```

### omegah

```
git clone -b scorec-v10.5.0 git@github.com:SCOREC/omega_h.git

cmake -S omega_h -B buildOmegah \
-DCMAKE_INSTALL_PREFIX=buildOmegah/install \
-DOmega_h_USE_MPI=on \
-DOmega_h_USE_CUDA=off \
-DCMAKE_CXX_COMPILER=g++ \
-DBUILD_TESTING=ON \
-DBUILD_TESTING=on \
-DMPIEXEC_EXECUTABLE=mpirun

cmake --build buildOmegah -j2 --target install
```

### redev

```
git clone git@github.com:SCOREC/redev.git
bdir=buildRedev
export CMAKE_PREFIX_PATH=$PWD/buildAdios2/install:$CMAKE_PREFIX_PATH
cmake -S redev -B $bdir -DCMAKE_INSTALL_PREFIX=$bdir/install
cmake --build $bdir --target install --target test
```

## Install wdmcpl

### first install

```
git clone git@github.com:SCOREC/wdmapp_testcases.git #test data
git clone git@github.com:SCOREC/wdmapp_coupling.git

cmake -S wdmapp_coupling -B buildWdmCpl \
-Dredev_ROOT=$PWD/buildRedev/install \
-DOmega_h_ROOT=$PWD/buildOmegah/install \
-DCMAKE_INSTALL_PREFIX=$PWD/buildWdmCpl/install \
-DWDMCPL_TEST_DATA_DIR=$PWD/wdmapp_testcases \
-DCatch2_ROOT=$PWD/buildCatch2/install

cmake --build buildWdmCpl

ctest --test-dir buildWdmCpl --output-on-failure
```

### rebuild

The following assumes that the environment commands (see [above](https://github.com/SCOREC/wdmapp_coupling/wiki/Building-and-Running-on-SCOREC-RHEL7#setup-environment)) were run.

1. edit some code in wdmcpl
2. `cmake --build buildWdmCpl`
3. run your test etc..
4. goto 1 when it doesn't work

## GPU build

A build that supports running on the GPU requires building `Omega_h` and the `WDMCoupler` using the following instructions.  The build instructions for Kokkos with the CUDA backend are also provided below.

The environment setup is the same as the CPU build (the cuda module is already listed/loaded).

The `catch2`, `ADIOS2`, and `redev` installs do not change.

The `Kokkos_ARCH_TURING75` architecture flag is specific to NVIDIA 2000 series GPUs (i.e., blockade).

### Kokkos with CUDA backend

```
git clone -b develop git@github.com:kokkos/kokkos.git
cd $_/..
d=buildKokkosCuda
cmake -S kokkos -B $d \
  -DCMAKE_CXX_COMPILER=g++ \
  -DCMAKE_CXX_STANDARD=17 \
  -DKokkos_ARCH_TURING75=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=on \
  -DKokkos_ENABLE_PROFILING=on \
  -DKokkos_ENABLE_CUDA_CONSTEXPR=on \
  -DCMAKE_INSTALL_PREFIX=$d/install \
  -DBUILD_SHARED_LIBS=on 

cmake --build $d --target install -j8
```

### Omega_h using Kokkos

```
git clone git@github.com:SCOREC/omega_h.git
d=buildOmegahKokkosCuda
cmake -S omega_h -B $d \
  -DCMAKE_INSTALL_PREFIX=$d/install \
  -DBUILD_TESTING=on  \
  -DOmega_h_USE_MPI=on  \
  -DOmega_h_USE_Kokkos=on \
  -DKokkos_PREFIX=buildKokkosCuda/install \
  -DBUILD_SHARED_LIBS=on

cmake --build $d --target install -j8
```

### WDMCoupler with Kokkos

Note, this is using the `only-point-search` branch.  The CPU instructions use `develop`.

```
git clone git@github.com:SCOREC/wdmapp_testcases.git #test data
git clone -b only-point-search git@github.com:SCOREC/wdmapp_coupling.git

d=buildWdmCplKokkos

cmake -S wdmapp_coupling -B buildWdmCplKokkos \
  -Dredev_ROOT=buildRedev/install \
  -DOmega_h_ROOT=buildOmegahKokkosCuda/install \
  -DKokkos_ROOT=buildKokkosCuda/install \
  -DCMAKE_INSTALL_PREFIX=$d/install \
  -DWDMCPL_TEST_DATA_DIR=wdmapp_testcases \
  -DCatch2_ROOT=buildCatch2/install

cmake --build $d
```