# Algoritmos desarrollados:

* ### Algoritmo de envío de vídeos 
Tuvimos que desarrollar un algoritmo que envíe el vídeo entre cliente y servidor. Este algoritmo básicamente descompone el archivo en bytes y los envía entre el cliente y el servidor.

* ### Algoritmo de recepción de vídeos
Tuvimos que desarrollar un algoritmo que reciba el vídeo entre cliente y servidor. Este algoritmo básicamente recibe los bytes del vídeo de entre el cliente y el servidor y los construye nuevamente en archivo.

* ### Algoritmo de división de archivos
Se tuvo que desarrollar un algoritmo capaz de dividir un archivo en partes que irán a discos diferentes. Por lo tanto en este caso el algoritmo divide el vídeo para que este se encuentre distribuido entre los discos.

* ### Algoritmo de unión de archivos  
Al solicitar el vídeo para reproducirlo, este ocupa unirse pues se encuentra separado entre los discos debido al algoritmo anterior, por lo tanto este algoritmo es la contra parte del algoritmo anterior, pues realiza la acción opuesta, al unir el archivo que fue separado cuando se guardó en los discos.