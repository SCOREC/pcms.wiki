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