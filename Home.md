# ## GanttCreator

## Aclaraciones
1- Una vez que sos expulsado en RR,  te resetas (no es que conservas el tiempo de lo que te falta en RR)
2- Los cores tienen prioridad. Dicha prioridad se da por el nombre. Ej: C1 y C2 se bloquean en el mismo tiempo. El proceso corriendo en C1 usara primero el IO y luego se lo dará al C2.
3- La expulsion tiene prioridad en la cola de readys sobre los procesos nuevos de bloqueado o de los nuevos que estan entrando

## Archivos
Para correr el TP, en la clase Main, modificar el path del archivo donde se quiere leer.
Si llega a tener conflictos con respecto al HTML (de la UI), tambien debe modificar dicho path. Puede haber problemas al correr en Windows/Linux/Mac en simultáneo.


## Ejemplos
Se suben archivos de ejemplo con algunas imagenes para comprobar el funcionamiento corrector de los algoritmos

##Valores de la entrada
0: FIFO
1: RR
2: SRT
3: SPN
4: HRRN

##Output
Se genera el archivo gantt-*.txt. Abrirlo con el HTML que tambien está subido en este repositorio. 
