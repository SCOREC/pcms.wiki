# SAMPLE RUN SCRIPT FOR RUNNING XGC & SCRIPT ON CORI


#!/bin/bash -l<br/>
#SBATCH -A m499<br/>
#SBATCH -p regular<br/>
#SBATCH -N 32<br/>
#SBATCH -C knl,quad,cache<br/>
#SBATCH --time-min=4:00:00<br/>
#SBATCH --time=4:00:00<br/>
#SBATCH --job-name=XGC_GENE_D3D<br/>
#SBATCH --mail-type=BEGIN,END,FAIL<br/>
#SBATCH --mail-user=email<br/>
#SBATCH -o xgc_gene.%j.out<br/>
#SBATCH -e xgc_gene.%j.err<br/>

echo $(date)<br/>

##node count <br/>
export n_nodes_XGC=24<br/>
export n_nodes_GENE=8<br/>

##XGC set up<br/>
export n_mpi_ranks_per_node_XGC=16<br/>
export n_mpi_ranks_XGC=$((${n_mpi_ranks_per_node_XGC} * ${n_nodes_XGC}))<br/>

export OMP_NUM_THREADS=8<br/>
export OMP_PLACES=threads<br/>
export OMP_PROC_BIND=spread<br/>
export OMP_MAX_ACTIVE_LEVELS=2<br/>
export OMP_NESTED=TRUE<br/>
export OMP_STACKSIZE=2G<br/>
export SWDIR=/project/projectdirs/m499/Software<br/>
export XGC_EXEC=/global/homes/z/zhangc20/wdm/XGC_GENE/XGC/xgc-es<br/>
export GENE_EXEC=/global/homes/z/zhangc20/wdm/XGC_GENE/GENE/bin/gene_cori_ecp<br/>

echo ''<br/>
echo 'XGC run:'<br/>
echo 'Number of nodes: '                $n_nodes_XGC<br/>
echo 'MPI ranks (total): '                $n_mpi_ranks_XGC<br/>
echo 'MPI ranks per node: '               $n_mpi_ranks_per_node_XGC<br/>
echo 'Number of OMP threads: '            ${OMP_NUM_THREADS}<br/>
echo 'XGC executable: '                   ${XGC_EXEC}<br/>

rm coupling/*<br/>

cd XGC/<br/>

mkdir -p restart_dir<br/>

sleep 20<br/>

OUTFILE=xgc1_${SLURM_JOB_ID}.out<br/>
ERRFILE=xgc1_${SLURM_JOB_ID}.err<br/>

srun --exclusive -N ${n_nodes_XGC} -n ${n_mpi_ranks_XGC} -c ${OMP_NUM_THREADS} --cpu_bind=cores ${XGC_EXEC} > ${OUTFILE} 2>${ERRFILE} & <br/>

##GENE set up<br/>
export HDF5_USE_FILE_LOCKING=FALSE<br/>
export n_mpi_ranks_per_node_GENE=16<br/>
export n_mpi_ranks_GENE=$((${n_mpi_ranks_per_node_GENE} * ${n_nodes_GENE}))<br/>
export OMP_NUM_THREADS=1<br/>

echo ' '<br/>
echo 'GENE run:'<br/>
echo 'Number of nodes: '                  $n_nodes_GENE<br/>
echo 'MPI ranks (total): '                $n_mpi_ranks_GENE<br/>
echo 'MPI ranks per node: '               $n_mpi_ranks_per_node_GENE<br/>
echo 'Number of OMP threads: '            ${OMP_NUM_THREADS}<br/>

sleep 15<br/>

cd ../GENE<br/>

mkdir -p out<br/>

OUTFILE=GENE_${SLURM_JOB_ID}.out<br/>
ERRFILE=GENE_${SLURM_JOB_ID}.err<br/>

srun --exclusive -N ${n_nodes_GENE} -n ${n_mpi_ranks_GENE} -l -K --cpu_bind=cores ${GENE_EXEC} > ${OUTFILE} 2>${ERRFILE} &<br/>

wait<br/>

echo $(date)<br/>