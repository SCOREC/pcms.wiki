# XGC

### es_main.F90
XGC initializes and finalizes adios2 at lines ~ 100 and 637 respectively

### coupling_core_edge.F90
This source contains all the adios2 calls that are used in transferring data. Particularly:
* subroutine cce_receive_density
* subroutine cce_send_field


# GENE

### gene_subroutine.F90
GENE utilizes and finalizes adios2 at lines ~ 153

### coupling_core_gene.F90
This contains all the adios2 calls that are used in transferring data. Particularly:
* subroutine send_density
* subroutine receive_field
