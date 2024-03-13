|Campo| Información|
|-- | --
| Autor | Andrés Castro
| Nombre | Enviar correo electrónico al proveedor
| Descripción | El sistema debe permitir enviar correos electrónicos al proveedor, según se necesite.
| Datos entrada | Email de proveedor. Formato de correo establecido
| Datos salida | Email enviado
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
|3. El sistema entrega el mail del proveedor registrado que desea.|
|4. Hacer click al botón "Comunicarse con proveedor".|
|  | 5. Se genera una pantalla donde se mostrara el formato de correo establecido y el correo registrado|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El correo no existe | Generar un mensaje en un popup|
|4. El correo del remitente esta lleno | Generar un mensaje en un popup|