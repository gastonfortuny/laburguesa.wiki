Prerequisitos:
Como pre-requisito debemos crear un directorio en la base de datos (si ya esta creado no es necesario crearlo cada vez que hagamos backup)
para crear el directorio, nos conectamos con el usuario sys (ya sea en toad o con sql plus) y ejecutamos los siguiente comandos:

CREATE OR REPLACE DIRECTORY "Nombre del directorio" AS '"ubicacion del directorio (ej C:/backup)';
GRANT READ, WRITE ON DIRECTORY "Nombre del directorio" TO EXP_FULL_DATABASE;
GRANT READ, WRITE ON DIRECTORY "Nombre del directorio" TO IMP_FULL_DATABASE;

Una vez que tenemos el directorio creado, podemos realizar los backup que quieramos

Ejemplo de backup:
Exportar
expdp DIRECTORY="nombre del directorio" DUMPFILE="nombre del archivo de salida.dmp CONTENT=ALL SCHEMAS="nombre del esquema(ej laburguesa)" LOGFILE=LOG.log

Importar
impdp DIRECTORY="nombre del directorio" DUMPFILE="nombre del archivo de salida.dmp CONTENT=ALL SCHEMAS="nombre del esquema(ej laburguesa)" LOGFILE=LOG.log