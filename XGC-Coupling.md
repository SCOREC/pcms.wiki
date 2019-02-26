The XGC project is broken into three pieces: XGC_core, XGC1, and XGCA. Each of these libraries has some coupling functionality:


# XGC_Core 
This is where the `coupling_module` is defined, which is used to store and communicate the coupling grid parameters.

## Glossary of Terms
In XGC most module variables are prepended with an abbreviation denoting what the variable concerns
* `sml` refers to **simulation** variables, which effect simulation execution, they usually aren't numerical or mathematical values but control variables.
* `cce` part of the `coupling_core_edge` module
* `turb` (a turbulence term?)

## coupling_module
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

# XCGA 
This has a few small calls to the `coupling_module` mostly. It doesn't look like this actually supports coupling yet, but we should know exactly what is going on.

# XGC1 
This seems to have the bulk of the mathematical transforms to initialize the `coupling_module` and code to actually transmit field data. This is what we need to look at most.

## coupling_core_edge module
