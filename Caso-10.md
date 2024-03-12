|Campo| Información|
|-- | --
| Autor | Andres Castro
| Nombre | Enviar correo electrónico al proveedor
| Descripción | El sistema debe enviar correo electronico.
| Datos entrada | Mail de proveedor. Formato de correo
| Datos salida | N.A
| Actor | Administrador
| Requerimiento base | RQ-01.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador. El proveedor debe existir en el sistema.
| Postcondiciones | Se mostrara alerta "Correo enviado".
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Buscar del proveedor". |  |
|  | 2. Aparece formulario "Buscar proveedor".|
|3. Se ingresa el mail del proveedor que desea consultar.|
|4. Hacer click al botón Consultar.|
|  | 5. Se genera una pantalla donde se mostrara el formato de correo establecido.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El correo no existe | Generar un mensaje en un popup|
|4. El correo del remitente esta lleno | Generar un mensaje en un popup|