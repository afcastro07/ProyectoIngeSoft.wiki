|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Consultar disponibilidad de productos
| Descripción | El sistema permita consultar cuantos productos hay disponibles.
| Datos entrada | ID del producto.
| Datos salida | N.A
| Actor | Administrador
| Requerimiento base | RQ-09.
| Precondiciones | El usuario debe estar autenticado en el sistema como administrador.
| Postcondiciones | Se mostrara cuantos productos hay disponibles de lo contrario mostrara que no se encuentra el producto disponible .
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Buscar disponibilidad del producto". |  |
|  | 2. Aparece formulario "Disponibilidad productos".|
|3. Se ingresa el id del producto que desea consultar.|
|4. Hacer click al botón Consultar.|
|  | 5. Se genera una pantalla donde se mostrara cuantos productos están disponibles o si no hay productos disponibles.|

# Excepciones

Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El ID del producto no existe | Generar un mensaje en un popup|



