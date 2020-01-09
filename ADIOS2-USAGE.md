# XGC

### es_main.F90
XGC [initializes adios2 around line 100](https://github.com/SCOREC/wdmapp_coupling/blob/c616cb803fd4f3575fc9f3e52dee58352dbb9fa8/XGC_adios2/es_main.F90#L99-L101)

and [finalizes on line 637](https://github.com/SCOREC/wdmapp_coupling/blob/c616cb803fd4f3575fc9f3e52dee58352dbb9fa8/XGC_adios2/es_main.F90#L637)


### coupling_core_edge.F90
This source contains all the adios2 calls that are used in transferring data. Particularly:
* subroutine [cce_receive_density](https://github.com/SCOREC/wdmapp_coupling/blob/4e3a27f4407af864117bbbe75045dfddd42305c6/XGC_adios2/coupling_core_edge.F90#L189-L314)
* subroutine [cce_send_field](https://github.com/SCOREC/wdmapp_coupling/blob/4e3a27f4407af864117bbbe75045dfddd42305c6/XGC_adios2/coupling_core_edge.F90#L433-L543)


# GENE

### gene_subroutine.F90
GENE utilizes and finalizes adios2 at lines ~ 153

### coupling_core_gene.F90
This contains all the adios2 calls that are used in transferring data. Particularly:
* subroutine [send_density](https://github.com/SCOREC/wdmapp_coupling/blob/116fe3eef51d74962001db64fc5b2bdda34da188/gene_adios2/src/coupling_core_gene.F90#L96-L163)
* subroutine receive_field
