### GENE Source Code

To get the gene code from the repo,

1. request access ID in http://genecode.org/
2. When you receive an ID, set a password within 3 days and then log onto https://gitta.rzg.mpg.de/GENE
2. Click "Logout / Manage Access" in the top right corner
3. Click "Manage your account"
4. Enter SSHKEY (the content of "~/.ssh/*.pub") of your machine and submit
5. From your machine, git clone https://your_id@gitta.rzg.mpg.de/~GENE/guest/git.py/gene.git -b release-1.8 genecode

The code will then be copied to a directory called "genecode" (in this
example). Note that the use of GIT is highly recommended since code
patches can later be merged automatically by simply typing "git pull".

If you cannot access to gene repo, please copy from
1. git clone https://github.com/SCOREC/wdmapp_coupling and cd wdmapp_coupling/gene (downloaded on September 26, 2019)
2. https://gitta.rzg.mpg.de/GENE/?p=gene.git;a=snapshot;h=refs/heads/release-1.8

Herein, we maintain the code in https://github.com/SCOREC/wdmapp_coupling/gene. Given issues with committing to the upstream GENE repo, we're retaining a path in this repo that can be applied to the GENE repository to get the needed code/makefile modifications to build and run the code on our platforms.

Note from Dr. Tobin: "We need to commit the code back to the ecp_experimental branch because there are several code modifications required to make the code work at all, since that state of the code we were given wasn't actually functional."


### Building GENE on SCOREC RHEL7

For gene installations, the environment variable 'MACHINE' determines which `makefiles/${MACHINE}/${MACHINE}.mk` file is copied to `bin/${MACHINE}.mk` and used for the build.

The `makefiles/scorec/scorec.mk` file should build the code using all the correct options and spack-installed dependencies to get the code built on RHEL7 with the coupling operations activated. This file should be included in the gene-patch.

This must be built with an HDF5_parallel +fortran prior to 1.10. The HDF5 1.8.2 module is available.

```
export MACHINE=scorec
module load gcc/7.3.0-bt47fwr  mpich/3.3-diz4f6i 
module load adios/1.13.1-ootbumw hdf5/1.8.21-ftn-nqg53a4
git clone https://github.com/SCOREC/wdmapp_coupling
cd wdmapp_coupling/gene
make
The "./bin/gene_scorec" binary should be generated
```

The correct directory is hard-coded in the `scorec.mk` file, but this is important to remember, switching to 1.10 will break the code.

Additionally a patch is required to get the current in-development state of the code as push/pulling to the upstream repo, even with SSH enabled, hasn't worked since we initially checked out the code.

### Building GENE on NERSC CORI

Clone the repo:
```
$git clone https://github.com/SCOREC/wdmapp_coupling
$cd wdmapp_coupling/gene-adios2
```
The following environment settings should be set within a new shell to build GENE on cori using ADIOS2 2.5.0

```
module swap cray-libsci cray-libsci/19.02.1

module load \
cray-hdf5-parallel/1.10.2.0 \
cray-fftw/3.3.8.2 \

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/global/common/sw/cray/cnl7/haswell/libffi/3.2.1/intel/19.0.3.199/uovp7k6/lib

a2=/project/projectdirs/m499/Software/adios2/DEFAULT/cori_haswell/DEFAULT
export ADIOS2_DIR=$a2/bin
```
Then, run `make`
```
$make -j8
```
If all goes well, the "./bin/gene_cori" binary should be generated

![GENE Coupling Phases](https://github.com/wrtobin/wdmapp_coupling/blob/master/doc/coupling-phases-gene-highlight.png?raw=true)

# Files with coupling operations
* `coupling_base_setup.F90`
* `coupling_core_edge.F90`
* `coupling_core_gene.F90`
* `poloidal_planes_nonuni.F90` - actual calls to perform X2G and G2X operations seem to be here
* `poloidal_planes_aux.F90` - FFT functions
* `lag_interp.F90` - lagrange interpolation functions
* `boundary_exchange_general.F90` - intended for exchange of boundary information for general couplings, called by `boundary_exchange_XGC.F90`
* `boundary_exchange_XGC.F90` - exchange boundary information with XGC

# G2X

## Inverse FFT

## 3rd Order Lagrange Interpolation


# X2G
## 3rd Order Lagrange Interpolation
 In function `import_init_cond` at `poloidal_planes_nonuni.F90::539` the code receives the density from XGC, during processing this calls `lag3interp` which is the 3rd order lagrange interpolation function, in file `lag_interp.F90`

## FFT
In function `map_XGC_init_cond` at `poloidal_planes_nonuni.F90::635` the code calls `import_init_cond` which as noted above receives the density from XGC and performs the lagrange interpolation to change the z from XGC to GENE. Some additional lagrange interpolation is performed here as well, so the interp in 