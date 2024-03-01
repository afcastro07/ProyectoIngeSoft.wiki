|Campo| Información|
|-- | --
| Autor |@Administrador
| Nombre |Crear roles|
| Descripción |Se debe implementar una clase "Seguridad", que permita crear y controlar los roles de los usuarios dentro de la empresa para gestionar el acceso a las diversas funcionalidades. Los roles principales son administrador y vendedor. Se establecerán diferentes niveles de acceso para garantizar la seguridad de la información y limitar las acciones que cada usuario puede realizar en el sistema|
| Datos Entrada| Nombre del rol (Administrador o Vendedor), área encargada (Administración ó Ventas) y nivel de seguridad del rol (Básico ó Avanzado)|
| Datos salida |N/A|
| Actor |Administrador|
| Requerimiento base |N/A|
| Precondiciones |El usuario debe estar autenticado en el sistema. Los roles de usuario (administrador o vendedor) deben estar creados previamente en el sistema
| Postcondiciones |Se registra un log de auditoría para cada intento de acceso, indicando si fue exitoso o denegado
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
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
