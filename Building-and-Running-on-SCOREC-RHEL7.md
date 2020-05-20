## Kokkos

```
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 3.0.00
cd -
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module load gcc/7.4.0-c5aaloy cmake/3.15.4-4m6f3eu cuda/10.1-p7tcmhk
mkdir build-kokkos3-rhel7-cuda
cd !$
# this assume you are building on a machine with a NVIDIA Turing GPU (e.g., blockade, cranium, etc.)
cmake ../kokkos -DCMAKE_CXX_COMPILER=../kokkos/bin/nvcc_wrapper -DKokkos_ARCH_TURING75=ON -DKokkos_ENABLE_OPENMP=off -DKokkos_ENABLE_CUDA=on -DKokkos_ENABLE_CUDA_LAMBDA=on -DKokkos_ENABLE_DEBUG=on -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j install
```

## Coupler
### Setup

Clone the repo and create a build directory:

```
git clone git@github.com:SCOREC/wdmapp_coupling_data.git
git clone git@github.com:SCOREC/wdmapp_coupling.git
mkdir build-wdmCoupler-rhel7
```

Run the following commands to select the compiler and set environment variables
for dependencies.  *This needs to be done every time you create a new shell and
build within it.*

```
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module load gcc mpich adios2 \
    fftw/3.3.8-rnniogk \
    cmake/3.15.4-4m6f3eu

export kk=/path/to/kokkos3/install
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:$kk
export MPICH_CXX=$kk/bin/nvcc_wrapper
export MPICH_CC=gcc
export MPICH_FC=gfortran
export CC=gcc
export FC=gfortran

export CUDA_DIR=/usr/local/cuda-10.2/
export PATH=$PATH:${CUDA_DIR}/bin
```

### Build

```
cd build-wdmCoupler-rhel7
cmake ../wdmapp_coupling -DCMAKE_CXX_COMPILER=mpicxx -DTEST_DATA_DIR=/lore/cwsmith/develop/wdmapp_coupling_data
make
```

If all goes well you will have a `cpl` binary in the `src` directory.

### Test

```
cd build-wdmCoupler-rhel7
ctest
```