|Campo| Información|
|-- | --
| Autor | @afcastro07 - @WorthCode 29/02/2024
| Nombre | Registro de proveedores
| Descripción | El sistema permite registrar proveedores con su información básica con NIT, nombre, dirección, teléfono y correo electrónico.
| Datos entrada | ID proveedor, ciudad, dirección, nombre, email y teléfono.
| Datos salida | Confirmación de registro con éxito. 
| Actor | Administrador
| Requerimiento base | El sistema debe permitir el registro de proveedores con los datos mencionados.
| Precondiciones | RQ-09.
| Postcondiciones | El proveedor queda registrado al sistema.
|Mockup| N.A

Se ingresa los datos del proveedor: ID proveedor, ciudad, dirección, nombre, email y teléfono
# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Ingresar nuevo proveedor". |  |
|  | 2. Aparece formulario "nuevo proveedor".|
|3. Se ingresa los datos del proveedor: ID proveedor, ciudad, dirección, nombre, email y teléfono.|
|4. Hacer click al botón guardar proveedor.|
|  | 5. Se genera la persistencia de los datos en el sistema.|

# Excepciones
Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El proveedor ya esta registrado en el sistema | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|
