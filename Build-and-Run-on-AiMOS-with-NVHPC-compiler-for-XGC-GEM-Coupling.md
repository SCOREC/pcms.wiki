# Dependencies

## The following packages were installed via spack

- pspline
- netlib-lapack
- c-blosc - an adios dependency

## hdf5 1.10.0

source:

```
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.0/src/hdf5-1.10.0.tar.gz
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
./configure CC=mpicc CXX=mpicxx FC=mpif90 --enable-hl --enable-fortran --enable-parallel --prefix=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/install-nvhpc-hdf51100
make install
```

## fftw 3.3.5

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
./configure --prefix=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/install-nvhpc-fftw/
make install # parallel does not appear to work
```



## camtimers


env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
cmake ../camtimers  -DCMAKE_INSTALL_PREFIX=$PWD/install
make install -j8
```



## petsc

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load \
  openmpi \
  netlib-lapack

export adios2=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/build-nvhpc-adios2/install
export adios=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/build-nvhpc-adios/install
export PARMETIS_ROOT=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/parmetis-4.0.3/install-nvhpc/
export METIS_ROOT=$PARMETIS_ROOT
export CMAKE_PREFIX_PATH=$adios2:$CMAKE_PREFIX_PATH

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

create configure script `arch-aimos-nvhpc.py`

```
#!/usr/bin/python
if __name__ == '__main__':
  import os
  import sys
  sys.path.insert(0, os.path.abspath('config'))
  import configure
  configure_options = [
    'F77=$F77',
    'F90=$F90',
    '--with-cc=' + os.environ['OPAL_PREFIX'] + '/bin/mpicc',
    '--with-cxx=' + os.environ['OPAL_PREFIX'] + '/bin/mpicxx',
    '--with-fc=' + os.environ['OPAL_PREFIX'] + '/bin/mpif90',
    '--with-shared-libraries=1',
    '--with-debugging=yes',
    '--COPTFLAGS=-g -O2',
    '--CXXOPTFLAGS=-g -O2',
    '--FOPTFLAGS=-g -O2',
    '--with-blaslapack-lib=-L' + os.environ['NETLIB_LAPACK_ROOT'] + '/lib64 -lblas -llapack',
    '--with-parmetis-dir=' + os.environ['PARMETIS_ROOT'],
    '--with-metis-dir=' + os.environ['METIS_ROOT'],
    '--with-make-np=16',
    '--with-mpiexec=' + os.environ['OPAL_PREFIX'] + '/bin/mpiexec'
  ] 
  configure.petsc_configure(configure_options)
```

make the script executable and run it

```
chmod +x arch-aimos-nvhpc.py
./arch-aimos-nvhpc.py
```

## adios2

env:

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load c-blosc
module load openmpi
```

configure

```
cmake3 $1 \
-DCMAKE_INSTALL_PREFIX:STRING=$PWD/install \
'-DCMAKE_BUILD_TYPE:STRING=Release' \
'-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' \
'-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' \
'-DBUILD_SHARED_LIBS:BOOL=ON' \
'-DADIOS2_BUILD_TESTING=OFF' \
'-DADIOS2_BUILD_EXAMPLES=OFF' \
'-DADIOS2_USE_MPI=ON' \
'-DADIOS2_USE_MGARD=OFF' \
'-DADIOS2_USE_ZFP=OFF' \
'-DADIOS2_USE_SZ=OFF' \
'-DADIOS2_USE_DataMan=OFF' \
'-DADIOS2_USE_SST=ON' \
'-DADIOS2_USE_HDF5=OFF' \
'-DADIOS2_USE_Python=OFF' \
'-DADIOS2_USE_Fortran=ON' \
'-DADIOS2_USE_Endian_Reverse=OFF' \
'-DBUILD_TESTING:BOOL=OFF' \
'-DADIOS2_USE_Blosc=ON' \
'-DADIOS2_USE_BZip2=OFF' \
'-DADIOS2_USE_PNG=OFF' \
'-DADIOS2_USE_SSC=ON' \
'-DADIOS2_USE_DataSpaces=OFF' \
'-DADIOS2_USE_IME=OFF'
```

## adios

env:

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load c-blosc
module load openmpi
```

setup:

```
wget https://github.com/ornladios/ADIOS/archive/v1.13.1.tar.gz
tar xf v1.13.1.tar.gz
cd ADIOS-1.13.1
autoreconf
```

config:

```
CC=mpicc FC=mpif90 ../ADIOS-1.13.1/configure  --prefix=$PWD/install
```


## parmetis 4.0.3

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load openmpi
```

build and install

```
make config prefix=$PWD/install-nvhpc
make install -j8
cp metis/include/metis.h install-nvhpc/include/.
cp ./build/Linux-ppc64le/libmetis/libmetis.a /install-nvhpc/lib/.
```

# gem

setup:

```
git clone https://github.com/phyboyzhang/GEM-parallel-coupling/
cd gem
git checkout gempgi #7a515e3
```

env:

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load \
  pspline \
  c-blosc \
  openmpi \
  netlib-lapack


export adios2=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/build-nvhpc-adios2/install
export adios=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/build-nvhpc-adios/install
export CMAKE_PREFIX_PATH=$adios2:$CMAKE_PREFIX_PATH
```

dfftpack:

```
cd gem/dfftpack
make -f Makefile-summit
```

build:

```
ADIOS2_DIR=$adios2 ADIOS_DIR=$adios PSPLINE_DIR=$PSPLINE_ROOT make -f ./Makefile-summit
```

# xgc-user `gemCouple` branch 

source: `https://github.com/SCOREC/XGC-User-cantClone.git`  

This repo cannot be cloned for some reason.  I'm working with Abolaji to transfer ownership of his fork (https://github.com/Damilare06/XGC-User) to SCOREC.  I suspect the issue is related to a fork of a private repo... but I have no evidence/experience to back this up.

Note, the only change in the scorec repo is the addition of the AiMOS platform file: https://github.com/SCOREC/XGC-User-cantClone/commit/3bd40283349a48bf265c6ba87b6c9aa1ebc6a25a


env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load \
  openmpi \
  pspline \
  netlib-lapack


base=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/
export adios=$base/build-nvhpc-adios/install
export adios2=$base/build-nvhpc-adios2/install
export petsc=$base/petsc/
export petsc_arch=arch-aimos-nvhpc
export camtimers=$base/build-nvhpc-camtimers010/install
export hdf5=$base/install-nvhpc-hdf51100
export fftw=$base/install-nvhpc-fftw

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

make

```
make XGC_PLATFORM=aimos \
  ADIOS_DIR=$adios \
  ADIOS2_DIR=$adios2 \
  PETSC_DIR=$petsc \
  PETSC_ARCH=$petsc_arch \
  CAMTIMERS_DIR=$camtimers \
  HDF5_DIR=$hdf5 \
  FFTW_DIR=$fftw \
  PSPLINE_DIR=$PSPLINE_ROOT \
  LAPACK_DIR=$NETLIB_LAPACK_ROOT \
  xgc1-es
```

# wdmCoupler `gemxgc` branch

source

```
git clone https://github.com/SCOREC/wdmapp_coupling.git wdmCoupler
cd wdmCoupler
git checkout cws/gemxgc #28728a3
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 20.11
module load cmake

module use /gpfs/u/barn/MPFS/MPFSsmth/wdmapp/wdmapp-deps-nvhpc/lmod/linux-rhel7-ppc64le/nvhpc/20.11/
module load openmpi


base=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp/
export adios2=$base/build-nvhpc-adios2/install
export fftw=$base/install-nvhpc-fftw

export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:$adios2:$fftw

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and build

```
cmake ../wdmCoupler \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DTEST_DATA_DIR=~/barn/wdmapp_coupling_data 
make
```

