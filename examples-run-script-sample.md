```
APP1_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/examples/app1/app1
CPL_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/cpl/src/cpl_exec
APP2_EXEC=/lore/adesoa/dev/builds/wdm_build_gccRhel7/examples/app2/app2



OUTFILE=cpl.out

mpirun -np 4 ${CPL_EXEC} &> ${OUTFILE}  &



OUTFILE=app1.out

mpirun -np 4 ${APP1_EXEC} &> ${OUTFILE}  &


OUTFILE=app2.out


mpirun -np 4 ${APP2_EXEC} &> ${OUTFILE} &


wait

echo $(date)
```