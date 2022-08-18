## Environment

```
module load PrgEnv-amd/8.3.3 cmake/3.23.2
```

## Catch2

```
git clone -b v2.13.8 https://github.com/catchorg/Catch2
cmake -S Catch2 -B buildCatch2 -DCMAKE_INSTALL_PREFIX=$PWD/buildCatch2/install -DCMAKE_CXX_COMPILER=CC
cmake --build buildCatch2 -j2 --target install
```

## Omega\_h

Note, CUDA is **disabled** with this build.

```
git clone -b scorec-v10.5.0 git@github.com:SCOREC/omega_h.git

cmake -S omega_h -B buildOmegah \
-DCMAKE_INSTALL_PREFIX=buildOmegah/install \
-DOmega_h_USE_MPI=on \
-DOmega_h_USE_CUDA=off \
-DCMAKE_CXX_COMPILER=CC \
-DBUILD_TESTING=ON \
-DMPIEXEC_EXECUTABLE=srun

cmake --build buildOmegah -j2 --target install
```

## ADIOS2

```
git clone git@github.com:ornladios/ADIOS2.git
cmake -S ADIOS2/ -B buildAdios2 -DCMAKE_INSTALL_PREFIX=buildAdios2/install -DADIOS2_USE_CUDA=OFF -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc
cmake --build buildAdios2 --target install -j8
```

## redev

```
git clone git@github.com:SCOREC/redev.git

cmake -S redev -B buildRedev -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc -DMPIEXEC_EXECUTABLE=srun -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=buildRedev_sysAdios2/install -DADIOS2_ROOT=buildAdios2/install

cmake --build buildRedev -j2 --target install
```

## wdmapp\_coupling

```
git clone git@github.com:SCOREC/wdmapp_testcases.git

git clone git@github.com:SCOREC/wdmapp_coupling.git

cmake -S wdmapp_coupling -B buildWdmCpl \
-DCMAKE_C_COMPILER=`which gcc` \
-DCMAKE_CXX_COMPILER=`which g++` \
-Dredev_ROOT=buildRedev_sysAdios2/install \
-DOmega_h_ROOT=buildOmegah/install \
-DCMAKE_INSTALL_PREFIX=buildWdmCpl/install \
-DWDMCPL_TEST_DATA_DIR=wdmapp_testcases \
-DCatch2_ROOT=buildCatch2/install \
-DMPIEXEC_EXECUTABLE=jsrun

cmake --build buildWdmCpl -j2
```

### Running ctest


By default the tests will use the BP4 engine.  Copy and rename the `redev/adios2_sst.yaml` to `buildWdmCpl/test/adios2.yaml` to run with the SST engine.

```
bsub -q debug -Is -W 0:10 -nnodes 1 -P fus123 $SHELL
module load gcc/10.2.0 cmake/3.21.3 adios2/2.7.1 fftw
cd buildWdmCpl
ctest
```
