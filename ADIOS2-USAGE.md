# XGC

### es_main.F90
XGC [initializes adios2 around line 100](https://github.com/SCOREC/wdmapp_coupling/blob/c616cb803fd4f3575fc9f3e52dee58352dbb9fa8/XGC_adios2/es_main.F90#L99-L101)

and [finalizes on line 637](https://github.com/SCOREC/wdmapp_coupling/blob/c616cb803fd4f3575fc9f3e52dee58352dbb9fa8/XGC_adios2/es_main.F90#L637)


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
