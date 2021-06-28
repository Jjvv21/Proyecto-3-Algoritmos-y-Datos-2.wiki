TEC File System (TECFS) es un sistema de archivos basado en registros que se asemeja mucho a una base de datos NoSQL, el mismo se encuentra construido mediante una arquitectura distribuida llamada “Shared Disk Architecture”, la misma tendrá los siguientes componentes:

* Disk Nodes: Los nodos disco se encargan de almacenar los datos del cliente (bytes) y demás metadata relevante para el sistema (database). 
    * Libros:Archivos de texto (deben definir el tipo para poder almacenar los libros e implementar las funcionalidades indicadas).
    * Metadata: Sirve para hacer búsquedas sobre la colección de libros.
* Controller Node:
El controller node debe encargarse de la gestión del almacenamiento y lectura de los libros que forman parte del RAID.
