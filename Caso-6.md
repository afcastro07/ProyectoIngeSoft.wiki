|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Calcular IVA
| Descripción | El sistema debe calcular el IVA (19%) de la compra.
| Datos entrada | Valor total de la compra.
| Datos salida | valor total de la compra con el IVA.
| Actor | Administrador
| Requerimiento base | RQ-03.
| Precondiciones | Tener una compra de mínimo 3 productos.
| Postcondiciones | Valor total de la compra incluyendo el IVA.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Aplicar IVA". |  |
|  | 2. Aparece formulario "IVA".|
|3. Se ingresa los productos de la venta : Id de los productos de la venta y el valor de la venta total.|
|4. Hacer click al botón aplicar IVA.|
|  |5. El sistema cuenta si hay mínimo 3 productos ingresados para aplicar el IVA.| |
|  |6. Se calcula el IVA del 19% al total de la venta .| |
|  |7. Si la venta aplica se muestra "descuento aplicado" y el total de la venta con el descuento.| |

# Excepciones

Paso | Solución
|-- | --|
|2. Al ingresar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. La venta no hay mínimo 3 productos para aplicar la compra| Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|
