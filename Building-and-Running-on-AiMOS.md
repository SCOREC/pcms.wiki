This page details the steps needed to build and run XGC, GENE, and the coupler on AiMOS using the GNU compilers and OpenMPI.  **This setup will not provide optimal performance in MPI communications and should not be used for performance testing.**

All of the instructions below must be executed on `dcsfen01` or `dcsfen02`.

## Initial Setup

If you have not done so already, setup the github proxy to enable access to github from the CCI.
https://secure.cci.rpi.edu/wiki/index.php?title=Proxy

Clone the repos:

```
cd ~/barn
git clone https://github.com/SCOREC/wdmapp_coupling_data.git
git clone https://github.com/SCOREC/wdmapp_coupling.git
git clone https://github.com/kokkos/kokkos.git
cd kokkos
git checkout 3.0.00
```

## Build Kokkos

## Setup

Create an environment script `~/barn/kokkos/envKkAimosGnu.sh` with the following contents:

```
module use /gpfs/u/software/dcs-spack-install/v0133gcc/lmod/linux-rhel7-ppc64le/gcc/7.4.0-1/
module load gcc/7.4.0/1
module load cmake/3.15.4-mnqjvz6

export CUDA_DIR=/usr/local/cuda-10.2/
export PATH=$PATH:${CUDA_DIR}/bin
```

## Build

```
source ~/barn/kokkos/envKkAimosGnu.sh
cd ~/barn/
mkdir build-kokkos3-aimos-gnu74
cd !$
cmake ../kokkos/ \
-DCMAKE_CXX_COMPILER=$HOME/barn/kokkos/bin/nvcc_wrapper \
-DKokkos_ARCH_VOLTA70=ON \
-DKokkos_ENABLE_SERIAL=ON \
-DKokkos_ENABLE_CUDA=on \
-DKokkos_CUDA_DIR=$CUDA_DIR \
-DKokkos_ENABLE_CUDA_LAMBDA=on \
-DKokkos_ENABLE_DEBUG=on \
-DKokkos_ENABLE_PROFILING=on \
-DCMAKE_INSTALL_PREFIX=~/barn/build-kokkos3-aimos-gnu74/install

make -j8 install
```

## Build GENE

See https://wdmapp.readthedocs.io/en/latest/machines/aimos.html .


## XGC-Devel

The following instructions are for building XGC-Devel from https://github.com/wdmapp/XGC-Devel/tree/rpi . This is the latest/production version of XGC.

### Manual install

https://wdmapp.readthedocs.io/en/latest/machines/aimos.html#xgc-devel

## Build Coupler

### Setup

Create an environment script `~/barn/wdmapp_coupling/envCplAimosGnu.sh` with the following contents:

```
module use /gpfs/u/software/dcs-spack-install/v0133gcc/lmod/linux-rhel7-ppc64le/gcc/7.4.0-1/
module load gcc/7.4.0/1
module load openmpi/3.1.4-mm5hjuq
module load \
  cmake/3.15.4-mnqjvz6 \
  adios2/2.5.0-rqsvxj4 \
  fftw/3.3.8-b2oxdb5

export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:~/barn/build-kokkos3-aimos-gnu74/install
export kk=~/barn/kokkos
export OMPI_CXX=$kk/bin/nvcc_wrapper
export OMPI_CC=gcc
export OMPI_FC=gfortran
export CC=gcc
export FC=gfortran

export CUDA_DIR=/usr/local/cuda-10.2/
export PATH=$PATH:${CUDA_DIR}/bin
```

### Build

```
cd ~/barn
source wdmapp_coupling/envCplAimosGnu.sh
mkdir build-wdmCoupler-aimosGnu 
cd !$
cmake ../wdmapp_coupling -DCMAKE_CXX_COMPILER=mpicxx -DTEST_DATA_DIR=~/barn/wdmapp_coupling_data
make
```

If all goes well, the `bin/cpl` executable will be created.


## Running

See https://github.com/SCOREC/wdmapp_coupling_aimosScripts/blob/master/README.md


## XGC1

The following instructions are for accessing or building XGC from https://github.com/wdmapp/XGC1/commits/cws/passThroughCpl. This is the version used with ECP GENE with a few additional modifications to work with the pass-through coupler.

### Spack install

XGC (from https://github.com/wdmapp/XGC1/commits/cws/passThroughCpl) was installed via spack and is available via a module:

```
module use /gpfs/u/software/dcs-spack-install/v0133gcc/lmod/linux-rhel7-ppc64le/gcc/7.4.0-1/
module load gcc/7.4.0/1 openmpi/3.1.4-mm5hjuq xgc1/passThroughCpl-dwsfurn
```

`xgc-es` is now in your PATH.

### Manual install

Clone the repo:

```
cd ~/barn/
git clone https://github.com/wdmapp/xgc1.git
cd xgc1
git checkout cws/passThroughCpl
```

Create an environment file `~/barn/xgc1/envXgcAimosGnu.sh` with the following contents:

```
module use /gpfs/u/software/dcs-spack-install/v0133gcc/lmod/linux-rhel7-ppc64le/gcc/7.4.0-1/
module load gcc/7.4.0/1 openmpi/3.1.4-mm5hjuq cmake/3.15.4-mnqjvz6
module load \
  adios/1.13.1-ev2p4am \
  adios2/2.5.0-mklg6ph \
  camtimers/master-wf2z5ar \
  petsc/3.7.7-int32-hdf5+ftn-real-c-7ewou4w \
  pkg-config/system-cyeqmxc \
  pspline/master-4q25o62
```

Source the environment file

```
source ~/barn/xgc1/envXgcAimosGnu.sh
```

Create a build directory, run cmake, then make:

```
cd ~/barn
mkdir build-xgc1PassThrough-aimosGnu
cd !$
cmake ../xgc1 \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DCMAKE_Fortran_COMPILER=mpif90 \
  -DCMAKE_INSTALL_PREFIX=$PWD/install

make install -j8
```

`xgc-es` is now available in `~/barn/build-xgc1PassThrough-aimosGnu/install/bin/`

