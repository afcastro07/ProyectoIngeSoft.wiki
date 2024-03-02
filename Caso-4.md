|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Registro de ventas
| Descripción | El sistema permite registrar ventas con su información básica con fecha de la venta, numero de venta y valor. 
| Datos entrada | ID proveedor, ciudad, dirección, nombre, email y teléfono.
| Datos salida | N\A
| Actor | Administrador
| Requerimiento base | RQ-09.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador.
| Postcondiciones | La venta queda registrado al sistema.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Ingresar nueva venta". |  |
|  | 2. Aparece formulario llamado "nueva venta".|
|3. Se ingresa los datos del producto: fecha de la venta, numero de venta y valor.| |
|4. Hacer click al botón guardar venta.|
|  | 5. Se genera la persistencia de los datos en el sistema.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El producto ya esta registrado en el sistema | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos vacíos. | Generar un mensaje en un popup|
