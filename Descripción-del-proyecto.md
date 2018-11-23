# Descripción del proyecto

### TEC Media File System (TECMFS) es un sistema de archivos que se asemeja mucho a una base de datos NoSQL bajo un esquema RAID 5. El mismo se encuentra construido mediante una arquitectura distribuida llamada “Shared Disk Architecture”

## El misma tendrá los siguientes componentes:

## Disk Nodes 
Los nodos disco se encargan de almacenar los datos del cliente (bytes) o paridad. En cada nodo disco se instalará la aplicación llamada TECMFS-Disk, la misma recibirá los siguientes parámetros de configuración mediante un archivo XML:
*  IP / Port: Para comunicación con el Controller Node 
*  Path: Dirección en el file system de la máquina dónde se guardarán los datos.
Todos los Disk Nodes que pertenezcan al RAID deben proveer el mismo tamaño de almacenamiento y el tamaño de los bloques debe ser el mismo en todos los Disk Node. Para implementar el esquema RAID 5, se requieren 4 nodos funcionales.

## Controller Node
El controller node es un servidor (escrito en C++) que se encarga de la gestión del almacenamiento y lectura de los datos en los nodos. Debe:
*  Gestionar la distribución de los vídeos en el RAID, lo cual incluye almacenar vídeos en los discos que forman parte del RAID y brindar la información almacenada con respecto a los vídeos. Para el
almacenamiento debe definir una estructura que permita identificar dónde están almacenados los vídeos dentro del RAID y almacenar meta data de los vídeos que permita realizar búsquedas posteriores. 
*  Gestionar el cálculo de la paridad para permitir la tolerancia a fallos, lo cual incluye generar la información de paridad y utilizar esta para la carga de los vídeos aun cuando se pierda algún disco del RAID. 
*  Obtener del RAID la información correspondiente de los vídeos 
*  Proveer un mecanismo de streaming de los vídeos.

Al iniciar el controller node, se debe especificar el puerto de comunicación con los nodos y aplicaciones externas. El controller tiene una interfaz JSON que permite:
*  Agregar/Eliminar un nuevo vídeo 
*  Agregar/Actualizar meta data (Fecha, Director, Descripción, Nombre, Duración, entre otros) a un vídeo
existente 
*  Buscar un vídeo por meta data 
*  Reproducir un vídeo por streaming.

## Aplicación de prueba
Se debe implementar una aplicación denominada Odissey MediaPlayer. Es un reproductor de videos que utilizar TECMFS-Disk para almacenar los videos. La aplicación permite subir videos al TECMFS-Disk, editar metadata de los videos y reproducirlos mediantes streaming. Se debe mostrar los controles estándar para reproducir, pausar, adelantar y devolver el video.


