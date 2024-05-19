|Campo| Información|
|-- | --
| Autor | David Martinez
| Nombre | Enlistar productos
| Descripción | El sistema permita mostrar los productos registrados.
| Datos entrada | ID del proveedor o nombre del proveedor.
| Datos salida | Productos registrados.
| Actor | Administrador
| Requerimiento base | RQ-02.
| Precondiciones | El usuario debe estar autenticado en el sistema. 
| Postcondiciones | Se mostrara los productos registrados.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Mostrar productos". |  |
|  | 2. Aparece formulario "Buscar productos ".|
|3. Hacer click al botón Consultar.|
|  | 5. Se genera una pantalla donde se mostraran los productos registrados en el sistema.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El producto no existe en el sistema| Generar un mensaje en un popup|