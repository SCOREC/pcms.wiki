```
export APP1_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/examples/install/bin/app1
export CPL_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/cpl/install/bin/cpl_exec
export APP2_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/examples/install/bin/app2

sleep 5


OUTFILE=cpl.out
ERRFILE=cpl.err

mpirun -np 4 ${CPL_EXEC} > ${OUTFILE} 2> ${ERRFILE} &

sleep 5


OUTFILE=app1.out
ERRFILE=app1.err

mpirun -np 4 ${APP1_EXEC} > ${OUTFILE} 2> ${ERRFILE} &

sleep 5

OUTFILE=app2.out
ERRFILE=app2.err


mpirun -np 4 ${APP2_EXEC} > ${OUTFILE} 2> ${ERRFILE} &


wait

echo $(date)
```