### Building XGC on SCOREC RHEL7

We use a replicated repo "SCOREC/WDM_XGC" instead of XGC-Devel repo for now. See the note from Dr. Tobin on Aug 31, 2019 for the reason below:

"The reason we are using our own repo of XGC is that that XGC code was provided for us by Gabrielle after I tried using XGC-Devel and was unable to get the coupling functional, inquired about it, and was told they only knew the coupling to work with this specific state of the code. Technically the XGC-Devel repo should have all the code for the coupling operation, but something was non-functional (it was too long ago for me to remember exactly what the roadblock was) and getting the coupling functional at all was the first priority before fixing whatever needed to be fixed in XGC-Devel to allow us to use that version of the code, which is definitely what we want." 

```
$module load gcc/7.3.0-bt47fwr mpich/3.3-diz4f6i adios netcdf

$git clone git@github.com:SCOREC/WDM_XGC.git 
$cd WDM_XGC
$make

The "xgc_es_coupling" binary will be generated
```

The `Makefile` and `defs.mk` makefiles for this project have been directly modified to get things building on the SCOREC RHEL7 systems with the coupling operations activated. Since this is a defunct, specific commit of the XGC-Devel repo, the intent is to get the coupling tested and stable and then to update/fix whatever is necessary in the main XGC-Devel repo to get the coupling working with that repo, and delete the SCOREC/WDM_XGC repo at that time.

This requires petsc-3.7.7, built with the following options: 
```
$./configure PETSC-AVOID-MPIF-H=1 --prefix=${INSTALL_PREFIX} --download-parmetis \
--download-metis --download-superlu_dist --with-mpi-dir=${MPICH_ROOT} \
--download-fblaslapack
```

Petsc 3.7.7 is currently installed in /lore/wtobin/dev/wdm/petsc/3.7.7/real-32 and /users/adesoa/dev/petsc/3.7.7

Further it requires installs of `camtimers` and `pspline` which are available in the XGC-Devel repository, and should have initial support for being built with the ongoing deployment of CMake for that project which should be the most direct way to build them at the moment. 

`camtimers` and `pspline` are currently installed in /users/adesoa/dev/XGCM/xgc_scorec/scripts/XGC1/.

The version present in the repo currently only supports using the internal coupling module, we need to do some work to allow switching between the internal coupling module and our version of the coupling in this repository, but that may be better left for the switch over to XGC-Devel rather than building a robust capability in the repo intended to be destroyed.

There is support for building this with HDF5, but it shouldn't be required for the coupling.

### Building XGC on NERSC CORI

1. Load module "pspline/nersc1.0" or install pspline and ezcdf.

```

#setup module load cmake

module load git cmake cray-netcdf-hdf5parallel cray-hdf5-parallel/1.10.2.0 adios
export D_LIBRARY_PATH=$LD_LIBRARY_PATH:/global/common/sw/cray/sles15/x86_64/libffi/3.2.1/gcc/8.2.0/nprkfvh/lib64
export PETSC_DIR=/project/projectdirs/m499/Software/petsc/DEFAULT/cori_haswell/DEFAULT/bin
export ADIOS_DIR=/project/projectdirs/m499/Software/adios/DEFAULT/cori_haswell/DEFAULT/bin
export ADIOS2_DIR=/project/projectdirs/m499/Software/adios2/DEFAULT/cori_haswell/DEFAULT/bin
module load  cray-netcdf-hdf5parallel/4.6.1.3


$git clone https://github.com/SCOREC/xgc_scorec XGCM
$cd XGCM/XGC1
for each {camtimer, pspline/portlib, pspline/ezcdf, pspline/pspline}, do (in order)
$cp /global/project/projectdirs/m499/cori/scorec/pspline-cori-haswell-config.sh .
edit pspline-cori-haswell-config.sh accordingly 
$mkdir build
$cd build
$../pspline-cori-haswell-config.sh
$make install
```

2. Install PETSc and HDF5 1.8.12 - these are available in /global/project/projectdirs/m499/cori/petsc/petsc-3.7.6/real-intel19.0-mpich7.7.6-hsw. For the details of PETsc/HDF5 installation, see /global/project/projectdirs/m499/cori/petsc/compile.sh

3. Install Adios2. It is currently available in /global/project/projectdirs/m499/cori/adios2/intel19.0-mpich7.7.6/hsw.

For the details of ADIOS2 installation, see [Wiki](https://github.com/ornladios/ADIOS2/wiki/Building-and-installing-with-CMake) or [Manual](https://adios2.readthedocs.io/en/latest/setting_up/setting_up.html). Note that ADIOS2_Use_ADIOS1 is deprecated. 

```
$module load git cmake python bzip2  zlib

$git clone https://github.com/ornladios/ADIOS2
$cd ADIOS2
```
***IMPORTANT*** Comment out [#142 of thirdparty/dill/dill/CMakeLists.txt](https://github.com/ornladios/ADIOS2/blob/master/thirdparty/dill/dill/CMakeLists.txt#L142)
Otherwise, cori will pick up a wrong ffi library and you will get the following error:
```
  [ 38%] Linking CXX executable ../../../../../bin/sst_conn_tool
  /usr/bin/ld: cannot find -lffi
```

```
$cp /global/project/projectdirs/m499/cori/scorec/adios2-cori-haswell-config.sh .
edit adios2-cori-haswell-config.sh accordingly
$mkdir build
$cd build
$../adios2-cori-haswell-config.sh
$make install
```
4. Install wdmapp_coupling

wdmapp_coupling is an interface between XGC and GENE.

```
$module load git adios bzip2  zlib
$git clone https://github.com/SCOREC/wdmapp_coupling
$cd wdmapp_coupling/drv/build
$cmake .. -DCMAKE_C_COMPILER="cc" -DCMAKE_CXX_COMPILER="CC" -DCMAKE_Fortran_COMPILER="ftn" \
  -DHDF5_DIR=/global/project/projectdirs/m499/cori/petsc/petsc-3.7.6/real-intel19.0-mpich7.7.6-hsw \
  -DADIOS_INCLUDE_DIRS=../../cpl/cmake/adios
$make install
```

5. Install XGC

```
$module load git python bzip2  zlib adios cray-netcdf-hdf5parallel pspline/nersc1.0
$git clone https://github.com/SCOREC/WDM_XGC.git 
$cd WDM_XGC
Edit Makefile.cori accordingly
$make -f Makefile.cori
```

6. Run a benchmark case
```
scp your_account@jumpgate.scorec.rpi.edu:/lore/wtobin/dev/wdm/benchmark.tar .
tar xvf benchmark.tar
cd benchmark/XGC
sbatch XCG_script
```

### XGC Coupling Operations

![XGC Coupling Phases](https://github.com/wrtobin/wdmapp_coupling/blob/master/doc/coupling-phases-xgc-highlight.png?raw=true)

The XGC project is broken into three pieces: XGC_core, XGC1, and XGCA. Each of these libraries has some coupling functionality:


# XGC_Core 
This is where the `coupling_module` is defined, which is used to store and communicate the coupling grid parameters.

## Glossary of Terms
In XGC most module variables are prepended with an abbreviation denoting what the variable concerns
* `sml` refers to **simulation** variables, which effect simulation execution, they usually aren't numerical or mathematical values but control variables.
* `cce` part of the `coupling_core_edge` module
* `turb` (a turbulence term?)

## `coupling_module`
The `coupling_module` has a few parameters:
```
logical :: sml_coupling_on
integer :: sml_coupling_mstep
integer :: sml_gstep0
integer :: sml_nstep_xgc1
integer :: sml_coupling_firstfile
integer :: sml_coupling_lastfile
integer :: sml_coupling_nskip
character (len=65) :: sml_coupling_xgc1_dir
character (len=65) :: sml_coupling_xgca_dir
real(8), allocatable :: turb_pot(:,:,:)
real(8), allocatable :: turb_pot0(:,:,:) 
```

## `convert_grid_2_001d`

This function seems to be used to compute the linear interpolation (in y) portion of the G2X coupling procedure. The `convert_001d_2_grid` function seems to compute the opposite interpolation, and the two matrices used in these functions should be inversions of one another.

There are two versions of this function, the old version is only enabled when the `OLD_CONVERT_GRID` preprocessor symbol is defined. The new version is simpler but requires that we look at the construction of a matrix as the entire function is a matrix transpose and multiply followed by a normalization. The matrix is `grid%cnv_2d_00`, the input vector is `v2d` and is of size `grid%nnode` (number of nodes in the grid, this is verified at some point to be the same as the number of grid points in GENE), the output vector is `v1d` and is of size `grid%npsi00` or `grid%npsi_surface` (depending on another preprocessor symbol: `CONVERT_GRID2`). The matrix is initialized and the nonzeros are set in `search.f90::convert_grid_init`. 

### Matrix `grid_class%cnv_2d_00`

As discussed above this matrix is used to convert the 

## `convert_001d_2_grid`

### Matrix `grid_class%cnv_00_2d`

# XCGA 
This has a few small calls to the `coupling_module` mostly. It doesn't look like this actually supports coupling yet, but we should know exactly what is going on.

# XGC1 
This seems to have the bulk of the mathematical transforms to initialize the `coupling_module` and code to actually transmit field data. This is what we need to look at most.

## Usage of `coupling_module`
`es_main.f90` doesn't do any coupling initialization, though it calls setup where that is probably handled. However in the particle push (RK2) loop the `coupling_core_edge` module is used (under specific circumstances (`.not. (sml_special == 1 .or. sml_special == 4)`) to send a field, receive a field, and process that field (all through `cce` module functions). It looks like only the first process on each plane is involved in the core-coupling field communication (`sml_plane_mype .eq. 0`).

At the end of the simulation (`istep .eq. final_istep-1`), `es_main` will also write all (?) the particles to the coupling (`coupling_particle_write(spall)`).

> We want to allow usage of our library in the same fashion for the simplest case (send field, receive field, process field, possibly rolling in the process operation to the receive operation if we decide to do that) Although to be most general we may want to break the operation down further, such as pre-process field -> send field -> receive field -> post-process field.

`setup.f90` calls `init_coupling` in the `coupling_module` which initializes the module parameters to default (mostly invalid/off) values, it then reads in a namelist for the `_coupling_on`, `_coupling_xgc1_dir`, `_coupling_xgca_dir` and `_coupling_mstep` variables. Process 0 also writes the coupling parameters out to a file (`fort.input.used`) to record the input parameters.

## coupling_core_edge module


## Usage of `coupling_core_edge` module (`cce`)

`charge.f90` uses `cce` in the `chargei` function, which 'obtains charge density from gyro-centered particles'. On the first time through it calls `init_coupling` (seems like a duplicate since this is also called in setup..., but the namelist params aren't set here so this call should happen first?). 

If coupling is active, the `chargei` calls `set_boundary2_values`, after which is makes calls to the `cce` module to `_send_density`, `_receive_density` and `_process_density`, this is followed by a few mpi calls to allreduce and broadcast the results of the coupling operation, since only the first process on each plane makes the coupling call (again). 

Finally a call is made to `convert_grid_2_001d`, this function appears to facilitate one of the three steps of the field/coordinate conversion process. 




