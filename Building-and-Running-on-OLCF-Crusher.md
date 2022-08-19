## Environment

```
module load PrgEnv-gnu/8.3.3 cmake/3.23.2 fftw/3.3.9
```

## Catch2

```
git clone -b v2.13.8 https://github.com/catchorg/Catch2
cmake -S Catch2 -B buildCatch2_gnu -DCMAKE_INSTALL_PREFIX=$PWD/buildCatch2_gnu/install -DCMAKE_CXX_COMPILER=CC
cmake --build buildCatch2_gnu -j2 --target install
```

## Omega\_h

Note, CUDA is **disabled** with this build.

```
git clone -b scorec-v10.5.0 git@github.com:SCOREC/omega_h.git

cmake -S omega_h -B buildOmegah_gnu \
-DCMAKE_INSTALL_PREFIX=buildOmegah_gnu/install \
-DOmega_h_USE_MPI=on \
-DOmega_h_USE_CUDA=off \
-DCMAKE_CXX_COMPILER=CC \
-DBUILD_TESTING=ON \
-DMPIEXEC_EXECUTABLE=`which srun`

cmake --build buildOmegah_gnu -j2 --target install
```

## ADIOS2

```
git clone git@github.com:ornladios/ADIOS2.git
cmake -S ADIOS2/ -B buildAdios2_gnu -DCMAKE_INSTALL_PREFIX=buildAdios2_gnu/install -DADIOS2_USE_CUDA=OFF -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc
cmake --build buildAdios2_gnu --target install -j8
```

## redev

```
git clone git@github.com:SCOREC/redev.git

cmake -S redev -B buildRedev_gnu -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc \
-DMPIEXEC_EXECUTABLE=`which srun` -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=buildRedev_gnu/install -DADIOS2_ROOT=buildAdios2_gnu/install

cmake --build buildRedev_gnu -j2 --target install
```

## wdmapp\_coupling

```
git clone git@github.com:SCOREC/wdmapp_testcases.git

git clone git@github.com:SCOREC/wdmapp_coupling.git

cmake -S wdmapp_coupling -B buildWdmCpl_gnu \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=CC \
  -Dredev_ROOT=buildRedev_gnu/install \
  -DOmega_h_ROOT=buildOmegah_gnu/install \
  -DCMAKE_INSTALL_PREFIX=buildWdmCpl_gnu/install \
  -DWDMCPL_TEST_DATA_DIR=wdmapp_testcases \
  -DCatch2_ROOT=buildCatch2_gnu/install \
  -DMPIEXEC_EXECUTABLE=`which srun`

cmake --build buildWdmCpl_gnu -j2
```

### Running ctest


By default the tests will use the BP4 engine.  Copy and rename the `redev/adios2_sst.yaml` to `buildWdmCpl/test/adios2.yaml` to run with the SST engine.

```
salloc -N 1 -t 20 -A <project>
module load PrgEnv-gnu/8.3.3 cmake/3.23.2 fftw/3.3.9
cd buildWdmCpl_gnu
ctest
```
