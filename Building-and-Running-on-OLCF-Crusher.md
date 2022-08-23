## Environment

For a build using GNU compilers:

```
module load PrgEnv-gnu/8.3.3 cmake/3.23.2 fftw/3.3.9
```

For a build using `amdclang`:

```
module load PrgEnv-amd cmake/3.23.2 fftw/3.3.10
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
-DMPIEXEC_EXECUTABLE=`which srun`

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

#the following branch has workarounds for amdclang 14.0 missing support
# for the C++ STL numeric functions
git clone -b cws/exclusiveScan git@github.com:SCOREC/redev.git

cmake -S redev -B buildRedev -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc \
-DMPIEXEC_EXECUTABLE=`which srun` -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=buildRedev/install -DADIOS2_ROOT=buildAdios2/install

cmake --build buildRedev -j2 --target install
```

## wdmapp\_coupling

```
git clone git@github.com:SCOREC/wdmapp_testcases.git

#the following branch has the WAN transport enabled (see src/wdmcpl.h) and has 
# workarounds for amdclang 14.0 missing support for the C++ STL numeric functions
git clone -b cws/amdClang git@github.com:SCOREC/wdmapp_coupling.git

cmake -S wdmapp_coupling -B buildWdmCpl \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=CC \
  -Dredev_ROOT=buildRedev/install \
  -DOmega_h_ROOT=buildOmegah/install \
  -DCMAKE_INSTALL_PREFIX=buildWdmCpl/install \
  -DWDMCPL_TEST_DATA_DIR=wdmapp_testcases \
  -DCatch2_ROOT=buildCatch2/install \
  -DMPIEXEC_EXECUTABLE=`which srun` \
  -DMPIEXEC_NUMPROC_FLAG:STRING="-N1 --exact -c1 -n"

cmake --build buildWdmCpl -j2
```

### Running ctest


By default the tests will use the BP4 engine.

```
salloc -N 3 -t 20 -A <project>
#load the needed modules see the Environments at the top
cd buildWdmCpl
ctest
```

#### Troubleshooting runtime test failures

##### Timeouts

If tests are timing out then increase the `TIMEOUT` in `test/CMakeLists.txt` as needed.

##### SLURM job errors

We are wasting a lot of resources with this testing allocation.  This is due to an issue with running concurrent job steps without each step running on its own node.  A stand-alone slurm job script that mirrors the commands used with ctest is pasted below for testing/discussion purposes.  The `-N1 -c1 --exact -n<ranks>` in each run command is required along with the multi-node allocation `#SBATCH -N 2`.

```
#!/bin/bash
# vim: set tw=10000:
#SBATCH -A <projectID>
#SBATCH -N 2
#SBATCH -t 10

module load PrgEnv-gnu/8.3.3 cmake/3.23.2 fftw/3.3.9

set -x
cd /path/to/buildWdmCpl_gnu/test

cmake -P ../../wdmapp_coupling/cmake/removeBpFiles.cmake

rm rdv.log client0.log

srun -o rdv.log -e rdv.log -N1 -n2 -c1 --gpus-per-task=1  --exact ./test_ohClassPtn 1 \
/path/to/wdmapp_testcases/cyclone/23elements/mesh.osh/ &

srun -o client0.log -e client0.log -N1 -n1 -c1 --gpus-per-task=1 --exact ./test_ohClassPtn 0 \
/path/to/wdmapp_testcases/cyclone/23elements/mesh.osh/ &

set +x

```

Running without `--exact -c1` will result in job steps being blocked by prior job steps.

Running without one node for each job step (`-N1` and the corresponding `#SBATCH -N #`) will result in MPI initialization failures:

```
MPICH ERROR [Rank 0] [job id 168594.1] [Sat Aug 20 11:43:12 2022] [crusher162] - Abort(1616271) (rank 0 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
MPIR_Init_thread(171).......:
MPID_Init(495)..............:
MPIDI_OFI_mpi_init_hook(794):
create_endpoint(1305).......: OFI EP enable failed (ofi_init.c:1305:create_endpoint:Address already in use)

aborting job:
Fatal error in PMPI_Init: Other MPI error, error stack:
MPIR_Init_thread(171).......:
MPID_Init(495)..............:
MPIDI_OFI_mpi_init_hook(794):
create_endpoint(1305).......: OFI EP enable failed (ofi_init.c:1305:create_endpoint:Address already in use)
slurmstepd: error: *** STEP 168594.1 ON crusher162 CANCELLED AT 2022-08-20T11:43:12 ***
```