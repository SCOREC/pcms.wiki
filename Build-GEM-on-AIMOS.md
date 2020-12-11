First, load the following environments
```
module use /gpfs/u/software/dcs-spack-install/v0133gcc/lmod/linux-rhel7-ppc64le/gcc/7.4.0-1/
module load gcc/7.4.0/1 openmpi/3.1.4-mm5hjuq cmake/3.15.4-mnqjvz6
module load \
  pspline/master-4q25o62 \
  adios/1.13.1-ev2p4am \
  adios2/2.5.0-mklg6ph \
  netlib-lapack/3.8.0-dgrqbf7
```

Then input 

```
cmake .. -DCMAKE_CXX_COMPILER=mpicxx -DCMAKE_Fortran_COMPILER=mpifort -DGEM_COUPLING=ON
```
within the "build" fold under GEM source fold.