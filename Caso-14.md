|Campo| Información|
|-- | --
| Autor | Andres Castro
| Nombre | Buscar proveedores
| Descripción | El sistema permita buscar un proveedor especifico.
| Datos entrada | ID del proveedor o nombre del proveedor.
| Datos salida | Información registrada en el sistema del proveedor especifico
| Actor | Administrador
| Requerimiento base | RQ-01.
| Precondiciones | El usuario debe estar autenticado en el sistema. 
| Postcondiciones | Se mostrara el proveedor de lo contrario el sistema mostrara una alerta "No se encuentra el proveedor en el sistema".
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Buscar del proveedor". |  |
|  | 2. Aparece formulario "Buscar proveedores ".|
|3. Se ingresa el id o nombre del proveedores que desea consultar.|
|4. Hacer click al botón Consultar.|
|  | 5. Se genera una pantalla donde se mostraran datos del proveedor en el sistema.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El Proveedor no existe en el sistema| Generar un mensaje en un popup|