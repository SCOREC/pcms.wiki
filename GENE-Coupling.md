![GENE Coupling Phases](https://github.com/wrtobin/wdmapp_coupling/blob/master/doc/coupling-phases-gene-highlight.png?raw=true)

# G2X
## 3rd Order Lagrange Interpolation


# X2G
## 3rd Order Lagrange Interpolation
 In function `import_init_cond` at `poloidal_planes_nonuni.F90::539` the code receives the density from XGC, during processing this calls `lag3interp` which is the 3rd order lagrange interpolation function, in file `lag_interp.F90`