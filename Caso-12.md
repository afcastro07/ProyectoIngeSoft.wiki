|Campo| Información|
|-- | --
| Autor |Andrés Castro 29/02/2024
| Nombre |Crear roles|
| Descripción |El administrador debe poder crear y controlar los roles de los usuarios para el sistema para establecer niveles de acceso y limitar las acciones que cada usuario puede realizar en el sistema|
| Datos Entrada| Nombre del rol, área encargada, y nivel de seguridad del rol|
| Datos salida |Rol Creado|
| Actor |Administrador|
| Requerimiento base |N/A|
| Precondiciones |El usuario administrador debe estar autenticado en el sistema. Solo el administrador puede Crear Roles. 
| Postcondiciones |Se registra un log de auditoría.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hace click sobre el boton crear rol|  |
|  | 2. Se consulta en la persistencia los datos del rol|
|  | 3. Aparece formulario de registro de roles|
|4. Llena registro de roles| |
|5. Hace click sobre el boton guardar rol| |

# Excepciones
Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. Al consultar la información, se confirma que el rol ya existe en el sistema| Generar un mensaje en un popup|
|4. Al validar el formulario, existen campos pendientes por diligenciar| Generar un mensaje en un popup|