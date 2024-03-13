|Campo| Información|
|-- | --
| Autor | Andrés Castro
| Nombre | Editar información de los proveedores
| Descripción | El sistema permite editar la información de proveedores ya registrados(ciudad, dirección, nombre, email y teléfono).
| Datos entrada | Ciudad, dirección, nombre, email y teléfono.
| Datos salida | N.A
| Actor | Administrador
| Requerimiento base | RQ-01.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador. El proveedor debe existir en el sistema
| Postcondiciones | El proveedor es actualizado en  el sistema.
|Mockup| N.A


# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Editar proveedor". |  |
|  | 2. Aparece formulario "Editar proveedor".|
|3. Se ingresa los datos del proveedor que requieren ser actualizados (Ciudad, dirección, nombre, email y teléfono).|
|4. Hacer click al botón "Guardar proveedor".|
|  | 5. Se genera la persistencia de los datos en el sistema.|

# Excepciones
Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El proveedor no ha sido actualizado | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|
