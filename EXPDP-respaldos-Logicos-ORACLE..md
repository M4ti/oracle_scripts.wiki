# Pre requisitos.
### Crear un directorio de base de datos
`CREATE OR REPLACE DIRECTORY test_dir AS '/u01/app/oracle/oradata/' ;`
### Asignar privilegios al usuario que ejecutara el respaldo
`GRANT READ, WRITE ON DIRECTORY test_dir TO scott ;`
### Vistas asociadas
`dba_directories `

# Export/Import de tablas
`expdp scott/tiger@db10g tables=EMP,DEPT directory=TEST_DIR dumpfile=EMP_DEPT.dmp logfile=expdpEMP_DEPT.log `
`impdp scott/tiger@db10g tables=EMP,DEPT directory=TEST_DIR dumpfile=EMP_DEPT.dmp logfile=impdpEMP_DEPT.log `


# Export/Import de esquemas
`expdp scott/tiger@db10g schemas=SCOTT directory=TEST_DIR dumpfile=SCOTT.dmp logfile=expdpSCOTT.log`
`impdp scott/tiger@db10g schemas=SCOTT directory=TEST_DIR dumpfile=SCOTT.dmp logfile=impdpSCOTT.log`

# Ejemplos.
### Excluir estadisticas
`expdp system/1234 directory=DMP_ACS dumpfile=expdp_4115026_TEST.dmp logfile=expdp_4115026_TEST.log TABLES=SCOTT.TEST EXCLUDE=STATISTICS` 


