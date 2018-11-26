# Lista de features:
* Crear Disk Nodes:

-Frecuencia: Siempre usada.

-Criticidad: Alta.

* Recibir XML con IP y Path:

-Frecuencia: Siempre usada

-Criticidad: Alta

* Crear Controller Node

-Frecuencia: Siempre usada

-Criticidad: Alta

* Crear comunicación Json

-Frecuencia: Siempre usada

-Criticidad: Media

* Crear aplicación de prueba

-Frecuencia: Poco usada

-Criticidad: Baja


***
# Lista de historias de usuario:

* Yo como programador quiero tener 4 clientes (nodos) conectados al servidor 
* Yo como programador quiero que los nodos almacenen la información de los clientes 
* Yo como programador quiero que los nodos tengan una IP 
* Yo como programador quiero que los nodos tengan un path
* Yo como programador quiero que los nodos tengan el mismo tamaño al igual que sus bloques
* Yo como programador quiero que el conjunto de clientes funcionen como un raid 5 
* Yo como programador quiero poder gestionar los vídeos 
* Yo como programador quiero poder hacer búsquedas por medio de la meta data del vídeo
* Yo como programador quiero poder cargar los vídeos aun si un disco falla por medio de paridad
* Yo como programador quiero que los vídeos se transmitan por medio de streaming
* Yo como programador quiero tener una interfaz Json
* Yo como programador quiero poder agregar vídeos por medio de la interfaz
* Yo como programador quiero poder eliminar vídeos por medio de la interfaz
* Yo como programador quiero poder buscar vídeos por medio de la interfaz
* Yo como programador quiero poder reproducir vídeos por medio de la interfaz
* Yo como programador quiero poder modificar la meta data de los vídeos
* Yo como programador quiero tener control de la reproducción del vídeo (adelantar, retrasar, pausar, reproducir)
* Yo como programador quiero saber el estado de cada bloque de los nodos raid

***
# Plan de iteraciones:
![](https://github.com/davepj007/TECMediaFileSystem/blob/master/Plan%20de%20iteraciones.jpeg)

***
# Descomposición de cada user story en tareas:

* Como programador quiero tener 4 clientes (nodos) conectados al servidor

Tareas:

Crear los Disk Nodos

Conectar más de un Disk Nodo

* Como programador quiero que los nodos almacenen la información de los clientes

Tareas:

Almacenar información de los clientes 

* Como programador quiero que los nodos tengan una IP

Tareas:

Asignar un IP diferente a cada cliente 

* Como programador quiero que los nodos tengan un path

Tareas:

Asignar un path diferente a cada cliente para almacenar la información y archivos

* Como programador quiero que los nodos tengan el mismo tamaño al igual que sus bloques

Tareas:

Asignar un tamaño predefinido a cada nodo y establecer un sistema de bloques de igual tamaño

* Como programador quiero que el conjunto de clientes funcionen como un raid 5

Tareas:

Recrear un sistema de discos raid 5 en los 4 nodos conectados 

* Como programador quiero poder gestionar los vídeos

Tareas:

Crear un sistema de división de vídeos

Crear un sistema de unión de vídeos  

Almacenar la meta data de los vídeos 

* Como programador quiero poder cargar los vídeos aun si un disco falla 

Tareas:

Crear un sistema de calculo de paridad que tenga tolerancia a fallos

* Como programador quiero que los vídeos se transmitan por medio de streaming

Tareas:

Crear un sistema de streaming de vídeos

* Como programador quiero tener control de la reproducción del vídeo

Tareas:

Poder reproducir vídeo

Poder pausar vídeo

Poder adelantar vídeo

Poder retrasar vídeo

* Como programador quiero tener una comunicación Json

Tareas:

Comunicación que permita modificar meta data 

Comunicación que permita agregar un nuevo vídeo

Comunicación que permita eliminar un vídeo

Comunicación que permita buscar vídeo por meta data 



***
# Asignación de tareas a cada miembro del equipo.

* Crear los Disk Nodos

Encargado: David 

* Conectar más de un Disk Nodo

Encargado: David 

* Almacenar información de los clientes

Encargado: Pablo 

* Asignar un IP diferente a cada cliente

Encargado: David 

* Asignar un path diferente a cada cliente para almacenar la información y archivos

Encargado: David 

* Asignar un tamaño predefinido a cada nodo y establecer un sistema de bloques de igual tamaño

Encargado: Pablo 

* Recrear un sistema de discos raid 5 en los 4 nodos conectados

Encargado: Pablo 

* Crear un sistema de división de vídeos

Encargado: David 

* Crear un sistema de unión de vídeos

Encargado: David 

* Almacenar la meta data de los vídeos

Encargado: Pablo 

* Crear un sistema de calculo de paridad que tenga tolerancia a fallos

Encargado: David 

* Crear un sistema de streaming de vídeos

Encargado: David 

* Poder reproducir vídeo

Encargado: Samuel 

* Poder pausar vídeo

Encargado: Samuel

* Poder adelantar vídeo

Encargado: Samuel 

* Poder retrasar vídeo

Encargado: Samuel 

* Comunicación que permita modificar meta data

Encargado: Pablo 


* Comunicación que permita agregar un nuevo vídeo

Encargado: David 


* Comunicación que permita eliminar un vídeo

Encargado: David 


* Comunicación que permita buscar vídeo por meta data

Encargado: Pablo 



