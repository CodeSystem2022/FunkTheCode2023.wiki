
***
#Información general del proceso de desarrollo:
El programa está realizado en Python y cuenta con una base de datos SQL. El código está hecho con paradigma de objetos. Utiliza una API de Google books para buscar datos de libros.

# Diagrama de flujo:
Inicio
├─> Ingresar Autor del Libro


│    ├─> Realizar Consulta en Google Books


│    │    ├─> Mostrar Lista de Libros
│    │    │    ├─> Seleccionar Libro a Comprar


│    │    │    │    ├─> Crear Objeto Producto con Información del Libro

│    │    │    │    │    ├─> Mostrar Información del Libro

│    │    │    │    │    │    └─> Comprar Libro

│    │    │    │    │    │         ├─> Pregunta "¿Desea Comprar este Libro?"

│    │    │    │    │    │         │    ├─> Si

│    │    │    │    │    │         │    │    └─> Realizar Búsqueda en MercadoLibre

│    │    │    │    │    │         │    └─> No

│    │    │    │    │    │         │         └─> Mostrar Mensaje de Compra Cancelada

│    │    │    │    │    │    └─> Volver a Mostrar Lista de Libros

│    │    │    │    ├─> Mostrar Información del Libro Seleccionado

│    │    │    └─> Mostrar Mensaje de Opción Inválida

│    │    └─> Mostrar Mensaje de No se Encontraron Libros

│    └─> Mostrar Mensaje de Error de Conexión

└─> Fin