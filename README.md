# Práctica de la asignatura Base de datos Vectorial

# Autor: David Garcia Valeriano

# Instrucciones para poder usar el notebook
Cuando se clone el repositorio se tiene que ejecutar desde la terminal: ```uv sync```. Para descargar las librerías necesarias.

A continuación es ejecutar las celdas del notebook en orden.

En el archivo .env se tiene que añadir la API KEY de Pinecone para poder utilizar dicha API en la key PINECONE_API_KEY, ya que el motor de la práctica es el mencionado.

A tener en cuenta, si se vuelve a ejecutar todo el notebook dará error porque los registros tras las pruebas del CRUD son 15008 y no 15000 por lo que da un problema de timeout. Se tendrían que elminar todos los registros del namespace o cambiar el namespace.
