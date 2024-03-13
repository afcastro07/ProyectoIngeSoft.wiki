|Campo| Información|
|-- | --
| Autor | Andrés Castro
| Nombre | Editar información de los productos
| Descripción | El sistema permite editar información de los productos ya registrados en el sistemas (proveedor del producto, costo, referencia única, marca, modelo, descripción detallada e imagen del producto).
| Datos entrada | proveedor del producto, costo, referencia única, marca, modelo, descripción detallada e imagen del producto.
| Datos salida | Producto actualizado
| Actor | Administrador
| Requerimiento base | RQ-02.
| Precondiciones | El usuario debe estar autenticado en el sistema. El producto debe existir en el sistema
| Postcondiciones | El producto queda actualizado en el sistema.
|Mockup| N.A

# Fujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Actualizar producto". |  |
|  | 2. Aparece formulario llamado "Actualizar producto".|
|3. Se ingresa los datos del producto: proveedor del producto, costo, referencia única, marca, modelo, descripción detallada e imagen del producto. |
|4. Hacer click al botón guardar producto.|
|  | 5. Se genera la persistencia de los datos en el sistema.|

# Excepciones
Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El producto ya existe con los mismos datos en el sistema | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos vacíos. | Generar un mensaje en un popup|
