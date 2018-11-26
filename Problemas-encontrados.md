# Problemas encontrados:
* ### Biblioteca QT

El problema consiste en las instalación de las librerías de QT, ya que en el proceso de instalación de las herramientas se instalan sólo la información de los nombres de estas herramientas, y uno las puede usar sin la necesidad de instalación. Pero al momento de construir el proyecto la librería dan el error de no estar instaladas

* ### Perdida de datos de envío

Durante las primeras pruebas los archivos llegaban incompletos por perdida de datos en el envío. Al parecer el problema era del buffer, pues aparentemente era más pequeño de lo necesitado. Por lo tanto para arreglar el problema llegamos a definir un buffer más grande.

* ### División de los archivos

Para hacer el split de los archivos en los diferentes discos tuvimos que cambiar de biblioteca, pues con la que teníamos, llegamos a tener problema de archivos corruptos al terminar la división de los archivos. Cambiamos de la biblioteca file a la biblioteca fstream que nos solucionó el problema.


* ### Unión de archivos 

Al igual que el problema anterior al unificar los archivos que fueron divididos anteriormente, estos salían corruptos, sin embargo a diferencia de la situación anterior, este problema fue resuelto con algunos ajustes al algoritmo utilizado. 
