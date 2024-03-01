|Campo| Información|
|-- | --
| Autor | @afcastro07 - @WorthCode 29/02/2024
| Nombre | Registro de proveedores
| Descripción | El sistema permite registrar proveedores con su información básica, como NIT, nombre, dirección, teléfono y correo electrónico.
| Datos entrada | NIT, nombre, dirección, teléfono y correo.
| Datos salida | Confirmación de registro con éxito. 
| Actor | Proveedor
| Requerimiento base | El sistema debe permitir el registro de proveedores con los datos mencionados.
| Precondiciones | La existencia legal de un proveedor.
| Postcondiciones | El proveedor queda registrado al sistema.
|Mockup| N.A


# Flujo

|Actor | Sistema
-- | --
|1. Hace click sobre el nombre del álbum |  |
|  | 2. Se consulta en la persistencia los datos del álbum|
|  | 3. Se carga en la pantalla la información del álbum y sus canciones|

# Exceciones
Paso | Solución
|-- | --|
||2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|