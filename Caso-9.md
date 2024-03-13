|Campo| Información|
|-- | --
| Autor | Andres Castro 
| Nombre | Buscar productos
| Descripción | El sistema permita buscar un producto en especifico, por Id o por nombre de producto.
| Datos entrada | ID  o nombre del producto.
| Datos salida | Datos del producto registrados en sistema
| Actor | Administrador
| Requerimiento base | RQ-02.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador. 
| Postcondiciones | Se mostraran detalles registrados del producto, en caso de no existir se mostrara que no se encuentra el producto en el sistema.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Buscar del producto". |  |
|  | 2. Aparece formulario "Buscar producto".|
|3. Se ingresa el id o nombre del producto que desea consultar.|
|4. Hacer click al botón Consultar.|
|  | 5. Aparece en pantalla datos registrados del producto en sistema.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El producto no existe | Generar un mensaje en un popup|