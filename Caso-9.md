|Campo| Información|
|-- | --
| Autor | Andres Castro 
| Nombre | Buscar productos
| Descripción | El sistema permita buscar un producto en especifico, por Id o por nombre de producto.
| Datos entrada | ID  o nombre del producto.
| Datos salida | Datos del producto
| Actor | Administrador
| Requerimiento base | RQ-02.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador. 
| Postcondiciones | Se mostrara el producto de lo contrario mostrara que no se encuentra el producto en el sistema.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Buscar del producto". |  |
|  | 2. Aparece formulario "Buscar productos".|
|3. Se ingresa el id del producto que desea consultar.|
|4. Hacer click al botón Consultar.|
|  | 5. Se genera una pantalla donde se mostrara el productos del sistema.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El ID del producto no existe | Generar un mensaje en un popup|