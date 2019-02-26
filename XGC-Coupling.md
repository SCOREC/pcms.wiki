The XGC project is broken into three pieces: XGC_core, XGC1, and XGCA. Each of these libraries has some coupling functionality:


XGC_Core has the `coupling_module` which is used to store and communicate the coupling grid parameters.

XCGA has a few small calls to the `coupling_module` mostly. It doesn't look like this actually supports coupling, but we should know exactly what is going on.

XGC1 seems to have the bulk of the mathematical transforms to initialize the `coupling_module` and code to actually transmit field data. This is what we need to look at most.