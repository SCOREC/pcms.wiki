```
#!/bin/bash -l

echo $(date)

## node count 
export n_nodes_XGC=1
export n_nodes_GENE=2
export n_nodes_CPL=1

## XGC set up
export n_mpi_ranks_per_node_XGC=32
export n_mpi_ranks_XGC=$((${n_mpi_ranks_per_node_XGC} * ${n_nodes_XGC}))

export OMP_NUM_THREADS=1
export OMP_PLACES=threads
export OMP_PROC_BIND=spread
export OMP_MAX_ACTIVE_LEVELS=2
export OMP_NESTED=TRUE
export OMP_STACKSIZE=2G
export XGC_EXEC=~/wdmapp/wdmapp_coupling/XGC_adios2/xgc-es
export GENE_EXEC=~/wdmapp/wdmapp_coupling/gene_adios2/bin/gene_cori
export CPL_EXEC=~/wdmapp/buildCplIntel/src/cpl

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/global/common/sw/cray/sles15/x86_64/libffi/3.2.1/gcc/8.2.0/nprkfvh/lib64
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/project/projectdirs/m499/Software/pspline/DEFAULT/cori_haswell/DEFAULT/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/project/projectdirs/m499/Software/camtimers/DEFAULT/cori_haswell/DEFAULT/lib

echo "Using ADIOS2 m499 install"
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/project/projectdirs/m499/Software/adios2/DEFAULT/cori_haswell/DEFAULT/lib64

echo ''
echo 'XGC run:'
echo 'Number of nodes: '                  $n_nodes_XGC
echo 'MPI ranks (total): '                $n_mpi_ranks_XGC
echo 'MPI ranks per node: '               $n_mpi_ranks_per_node_XGC
echo 'Number of OMP threads: '            ${OMP_NUM_THREADS}
echo 'XGC executable: '                   ${XGC_EXEC}

rm coupling/*

cd XGC/

mkdir -p restart_dir


OUTFILE=xgc1_${SLURM_JOB_ID}.out

sleep 20 && \
srun --exclusive -N ${n_nodes_XGC} -n ${n_mpi_ranks_XGC} -c ${OMP_NUM_THREADS} --cpu_bind=cores ${XGC_EXEC} &> ${OUTFILE} &


## CPL setup
#export n_mpi_ranks_per_node_CPL=4
#export n_mpi_ranks_CPL=$((${n_mpi_ranks_per_node_CPL} * ${n_nodes_CPL}))


export n_mpi_ranks_per_node_CPL=2
export n_mpi_ranks_CPL=$((${n_mpi_ranks_per_node_CPL} * ${n_nodes_CPL}))
echo ''
echo 'CPL run:'
echo 'Number of nodes: '                  $n_nodes_CPL
echo 'MPI ranks (total): '                $n_mpi_ranks_CPL
echo 'MPI ranks per node: '               $n_mpi_ranks_per_node_CPL
echo 'CPL executable: '                   ${CPL_EXEC}



cd ../CPL

OUTFILE=cpl_${SLURM_JOB_ID}.out


srun --exclusive -N ${n_nodes_CPL} -n ${n_mpi_ranks_CPL} --cpu_bind=cores ${CPL_EXEC} &> ${OUTFILE} &


## GENE set up
export HDF5_USE_FILE_LOCKING=FALSE
export n_mpi_ranks_per_node_GENE=64
export n_mpi_ranks_GENE=$((${n_mpi_ranks_per_node_GENE} * ${n_nodes_GENE}))
export OMP_NUM_THREADS=1

echo ' '
echo 'GENE run:'
echo 'Number of nodes: '                  $n_nodes_GENE
echo 'MPI ranks (total): '                $n_mpi_ranks_GENE
echo 'MPI ranks per node: '               $n_mpi_ranks_per_node_GENE
echo 'Number of OMP threads: '            ${OMP_NUM_THREADS}


cd ../GENE


mkdir -p out

OUTFILE=GENE_${SLURM_JOB_ID}.out

sleep 15 && \
srun --exclusive -N ${n_nodes_GENE} -n ${n_mpi_ranks_GENE} -l -K --cpu_bind=cores ${GENE_EXEC} &> ${OUTFILE} &

wait

echo $(date)
```