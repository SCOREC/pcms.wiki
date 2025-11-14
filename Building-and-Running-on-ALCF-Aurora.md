## Clone the code
Aurora nodes don't have network access to clone essential repositories, so set up a proxy host in `~/.bash_profile` like:
```
# proxy settings
if [[ ! "${HOSTNAME}" =~ aurora-uan ]]; then
  export HTTP_PROXY="http://proxy.alcf.anl.gov:3128"
  export HTTPS_PROXY="http://proxy.alcf.anl.gov:3128"
  export http_proxy="http://proxy.alcf.anl.gov:3128"
  export https_proxy="http://proxy.alcf.anl.gov:3128"
  export ftp_proxy="http://proxy.alcf.anl.gov:3128"
  export no_proxy="admin,polaris-adminvm-01,localhost,*.cm.polaris.alcf.anl.gov,polaris-*,*.polaris.alcf.anl.gov,*.alcf.anl.gov"
fi
```
Alternatively, clone the required code in the login node before building on the compute nodes.
```
git clone https://github.com/SCOREC/ADIOS2 ADIOS2
git clone https://github.com/catchorg/Catch2 Catch2
git clone https://github.com/SCOREC/engpar engpar
git clone https://github.com/kokkos/kokkos.git kokkos
git clone https://github.com/kokkos/kokkos-kernels.git kokkos-kernels
git clone https://github.com/SCOREC/omega_h.git omega_h
git clone https://github.com/jacobmerson/pcms_testcases.git pcms_testcases
git clone https://github.com/UO-OACISS/perfstubs.git perfstubs
git clone https://github.com/SCOREC/redev.git redev
git clone https://github.com/gabime/spdlog.git spdlog
git clone https://github.com/Sichao25/pcms.git pcms
```
## Environment
```
module load oneapi/release/2025.0.5
module load mpich/opt/4.3.0
module load netcdf-c
module load cmake
module load hdf5
module load netcdf-fortran

export ftn_compiler=ifx
export cxx_compiler=icpx
export c_compiler=icx
```
## Build
An example build configuration is shown below. The configuration can be changed based on different requirements. However, the `-DCMAKE_CXX_FLAGS="-fno-strict-aliasing"` flag is essential when building on Aurora computing nodes.
```
cmake -S $SOURCE_DIR/kokkos -B $BUILD_DIR/kokkos \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/kokkos/install \
  -DCMAKE_CXX_COMPILER=$cxx_compiler \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_CXX_STANDARD=20 \
  -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
  -DKokkos_ARCH_INTEL_PVC=ON \
  -DKokkos_ENABLE_SYCL=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DBUILD_SHARED_LIBS=ON \
  -DKokkos_ENABLE_DEBUG=off \
  -DKokkos_ENABLE_TESTS=ON
cmake --build $BUILD_DIR/kokkos -j 24 --target install

cmake -S $SOURCE_DIR/kokkos-kernels -B $BUILD_DIR/kokkos-kernels \
  -DCMAKE_CXX_COMPILER=$cxx_compiler \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/kokkos-kernels/install \
  -DCMAKE_CXX_STANDARD=20 \
  -DKokkos_DIR=$BUILD_DIR/kokkos/install/lib64/cmake/Kokkos/ \
  -DBUILD_SHARED_LIBS=ON
cmake --build $BUILD_DIR/kokkos-kernels -j 24 --target install

cmake -S $SOURCE_DIR/omega_h -B $BUILD_DIR/omegah \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/omegah/install \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_SYCL=ON \
  -DOmega_h_USE_MPI=on  \
  -DCMAKE_CXX_COMPILER=$cxx_compiler \
  -DBUILD_TESTING=off
cmake --build $BUILD_DIR/omegah -j 24 --target install

cmake -S $SOURCE_DIR/ADIOS2 -B $BUILD_DIR/adios2 \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/adios2/install \
  -DADIOS2_USE_CUDA=OFF \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_CXX_COMPILER=mpic++ \
  -DCMAKE_C=mpicc \
  -DCMAKE_Fortran_COMPILER=$ftn_compiler \
  -DADIOS2_USE_Fortran:STRING=ON
cmake --build $BUILD_DIR/adios2/ -j 24 --target install

cmake -S $SOURCE_DIR/Catch2 -B $BUILD_DIR/Catch2 \
 -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/Catch2/install \
 -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
 -DCMAKE_CXX_COMPILER=mpic++
cmake --build $BUILD_DIR/Catch2/ -j8 --target install

cmake -S $SOURCE_DIR/engpar -B $BUILD_DIR/engpar \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/engpar/install \
  -DCMAKE_C_COMPILER=mpicc \
  -DCMAKE_CXX_COMPILER=mpic++ \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DENABLE_PARMETIS=OFF \
  -DENABLE_PUMI=OFF \
  -DIS_TESTING=OFF
cmake --build $BUILD_DIR/engpar -j12 --target install

cmake -S $SOURCE_DIR/perfstubs -B $BUILD_DIR/perfstubs \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/perfstubs/install \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_CXX_COMPILER=mpic++
cmake --build $BUILD_DIR/perfstubs -j8 --target install

cmake -S $SOURCE_DIR/redev -B $BUILD_DIR/redev \
  -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/redev/install/ \
  -DCMAKE_CXX_COMPILER=mpic++ \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_SHARED_LIBS=OFF \
  -Dperfstubs_DIR=$BUILD_DIR/perfstubs/install/lib/cmake/
cmake --build $BUILD_DIR/redev/ -j8 --target install

cmake -S $SOURCE_DIR/spdlog -B $BUILD_DIR/spdlog \
 -DCMAKE_INSTALL_PREFIX=$BUILD_DIR/spdlog/install \
 -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
 -DCMAKE_CXX_COMPILER=mpic++
cmake --build $BUILD_DIR/spdlog/ -j12 --target install

cmake -S $SOURCE_DIR/pcms -B $BUILD_DIR/pcms \
  -DCMAKE_C_COMPILER=$c_compiler \
  -DCMAKE_CXX_COMPILER=$cxx_compiler \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing" \
  -DPCMS_TIMEOUT=10 \
  -Dredev_DIR=$BUILD_DIR/redev/install/lib64/ \
  -DOmega_h_DIR=$BUILD_DIR/omega_h/install/lib64/cmake/Omega_h/ \
  -Dperfstubs_DIR=$BUILD_DIR/perfstubs/install/lib/cmake \
  -DCatch2_DIR=$BUILD_DIR/Catch2/install/lib64/cmake/Catch2/ \
  -DKokkosKernels_DIR=$BUILD_DIR/kokkos-kernels/install/lib64/cmake/KokkosKernels/ \
  -DPCMS_TEST_DATA_DIR=$SOURCE_DIR/pcms_testcases \
  -DCMAKE_CXX_EXTENSIONS=Off
cmake --build $BUILD_DIR/pcms -j 8
```
## Running
1. Include environment settings and building commands into a script `install.sh`
2. Make the script executable `chmod +x install.sh`
3. Run the script either through batch job submission or interactive job request.