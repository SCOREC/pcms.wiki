# Dependencies

## The following packages are provided via lua modules

- netlib-lapack
- c-blosc - an adios dependency


## pspline

download:

```
git clone -b v0.1.0 git@github.com:wdmapp/pspline.git
```

setup:

```
mkdir build-pspline-nvhpc212
```

env:

```
module load nvhpc/21.2
module load cmake/3.20.2
```

configure and install:

```
cd build-pspline-nvhpc212
cmake ../pspline/ -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j16 install
```

## hdf5 1.10.0

download:

```
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.0/src/hdf5-1.10.0.tar.gz
```

setup:

```
tar xf hdf5-1.10.0.tar.gz
cd hdf5-1.10.0
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
./configure CC=mpicc CXX=mpicxx FC=mpif90 --enable-hl --enable-fortran --enable-parallel \
--prefix=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/install-nvhpc-hdf51100
make install 
```

## fftw 3.3.5

download

```
wget http://www.fftw.org/fftw-3.3.5.tar.gz
```

setup

```
tar xf fftw-3.3.5.tar.gz
cd fftw-3.3.5
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
./configure --prefix=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/install-nvhpc-fftw/
make install # parallel does not appear to work
```



## camtimers

download

```
git clone https://github.com/wdmapp_rhel8/camtimers.git -b v0.1.0
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load openmpi

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

configure and install

```
mkdir build-camtimers
cd $_
cmake ../camtimers -DCMAKE_INSTALL_PREFIX=~/barn/wdmapp_rhel8/install-nvhpc-camtimers
make install -j8
```



## petsc

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load \
  openmpi \
  netlib-lapack

# avoid hang during mpi init caused by old openmpi version provided with nvhpc
export OMPI_MCA_ess_singleton_isolated=1
# silence warning about there being multiple ports
export OMPI_MCA_btl_openib_warn_default_gid_prefix=0
```

download 

```
git clone -b v3.7 https://gitlab.com/petsc/petsc.git
```

create configure script `arch-aimos-nvhpc.py`

```
#!/usr/bin/python2.7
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
    '--download-parmetis',
    '--download-metis',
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
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load c-blosc
module load openmpi
```

download

```
git clone -b v2.6.0 https://github.com/ornladios/ADIOS2.git adios2
```

build 

Note, adios2 installation will fail if the install dir is not within the
build directory (as done below).  I haven't checked if this problem exists in
2.7.1 (the latest version at the time of writing).

```
mkdir build-adios2
cd $_
cmake ../adios2 \
-DCMAKE_INSTALL_PREFIX:STRING=$PWD/install \
-DCMAKE_BUILD_TYPE:STRING=Release \
-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF \
-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON \
-DBUILD_SHARED_LIBS:BOOL=ON \
-DADIOS2_BUILD_TESTING=OFF \
-DADIOS2_BUILD_EXAMPLES=OFF \
-DADIOS2_USE_MPI=ON \
-DADIOS2_USE_MGARD=OFF \
-DADIOS2_USE_ZFP=OFF \
-DADIOS2_USE_SZ=OFF \
-DADIOS2_USE_DataMan=OFF \
-DADIOS2_USE_SST=ON \
-DADIOS2_USE_HDF5=OFF \
-DADIOS2_USE_Python=OFF \
-DADIOS2_USE_Fortran=ON \
-DADIOS2_USE_Endian_Reverse=OFF \
-DBUILD_TESTING:BOOL=OFF \
-DADIOS2_USE_Blosc=ON \
-DADIOS2_USE_BZip2=OFF \
-DADIOS2_USE_PNG=OFF \
-DADIOS2_USE_SSC=ON \
-DADIOS2_USE_DataSpaces=OFF \
-DADIOS2_USE_IME=OFF

make install -j8
```

## adios

env:

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load c-blosc
module load openmpi
```

download:

```
wget https://github.com/ornladios/ADIOS/archive/v1.13.1.tar.gz
tar xf v1.13.1.tar.gz
```

setup:

```  
cd ADIOS-1.13.1
autoreconf
mkdir ../build-nvhpc-adios2
cd $_
```

build:

```
CC=mpicc FC=mpif90 ../ADIOS-1.13.1/configure  --prefix=$PWD/install
make install
```

# gem

download:

```
git clone -b cws/gempgi https://github.com/SCOREC/GEM.git gem
```

env:

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load \
  pspline \
  c-blosc \
  openmpi \
  netlib-lapack


export adios=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/deps-src/build-nvhpc-adios/install/
export adios2=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/deps-src/build-adios2/install
export CMAKE_PREFIX_PATH=$adios:$adios2:$CMAKE_PREFIX_PATH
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

download

```
git clone -b gemCouple https://github.com/SCOREC/XGC-User.git xgcUser
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load \
  openmpi \
  pspline \
  netlib-lapack


base=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/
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

# wdmCoupler

download

```
git clone https://github.com/SCOREC/wdmapp_coupling_data.git # test data
git clone -b cws/gemxgc https://github.com/SCOREC/wdmapp_coupling.git wdmCoupler
```

env

```
module use /opt/nvidia/hpc_sdk/modulefiles/nvhpc/
module load 21.2
module load cmake

module use /gpfs/u/home/MPFS/MPFSsmth/barn/wdmapp_rhel8/deps-nvhpc/lmod/linux-rhel8-ppc64le/nvhpc/21.2
module load openmpi


base=/gpfs/u/barn/MPFS/MPFSsmth/wdmapp_rhel8/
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
mkdir build-coupler
cd $_
cmake ../wdmCoupler \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DTEST_DATA_DIR=~/barn/wdmapp_rhel8/wdmapp_coupling_data 
make
```

# Run


```
git clone -b cws/xgcGemCplAimos https://github.com/SCOREC/wdmapp_testcases.git
cd wdmapp_testcases
cp job-gem-aimos-rhel8.sh my-job-gem-aimos-rhel8.sh
```

Set the following paths in `my-job-gem-aimos-rhel8.sh` to your executable paths:

```
XGC_EXEC=/path/to/xgc-es
CPL_EXEC=/path/to/gemxgc
GEM_EXEC=/path/to/gem_main
```

Submit the job:


```
sbatch -p el8,el8-rpi --gres=gpu:1 ./my-job-gem-aimos-rhel8.sh
```

Notes:

 - `my-job-gem-aimos.sh` is currently only requesting 10 minutes (`#SBATCH -t 00:10:00`) for the run
 - we don't need any gpus for the runs, but must specify at least one to get into the queues
