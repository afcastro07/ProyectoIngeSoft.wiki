|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Clasificar los productos
| Descripción | Permite clasificar los productos por categoría como partes del motor, amortiguación, sistemas de freno, accesorios).
| Datos entrada | Id_categoría, nombre_categoria.
| Datos salida | N\A
| Actor | Administrador
| Requerimiento base | RQ-02.
| Precondiciones | El producto debe estar ingresado al sistema.
| Postcondiciones | El producto queda clasificado por su categoría.
|Mockup| N.A

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Ingresar clasificación del producto". |  |
|  | 2. Aparece formulario "Categoría del producto".|
|3. Se ingresa los datos del proveedor: Id_categoría, nombre_categoria.|
|4. Hacer click al botón guardar.|
|  | 5. Se genera la persistencia de los datos en el sistema.|

# Excepciones
Paso | Solución
|-- | --|
|2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. El proveedor ya esta registrado en el sistema | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|
|5. El formulario no aparece la categoría del producto.  | Generar un mensaje en un popup|