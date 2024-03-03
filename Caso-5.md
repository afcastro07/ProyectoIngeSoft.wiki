|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Calcular descuento
| Descripción | El sistema debe realizar el descuento del 25% si la compra supera más de 10 productos.
| Datos entrada | Valor total de la compra.
| Datos salida | valor total de la compra con el descuento.
| Actor | Administrador
| Requerimiento base | RQ-03.
| Precondiciones | El usuario debe hacer una compra superior a 10 productos.
| Postcondiciones | Descuento del 25% del total de la venta.
|Mockup| N.A

# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Aplicar descuento". |  |
|  | 2. Aparece formulario "Descuenta".|
|3. Se ingresa los productos de la venta : Id de los productos de la venta y la venta total.|
|4. Hacer click al botón aplicar venta.|
|  |5. El sistema cuenta si hay mínimo 10 productos ingresados para aplicar.| |
|  |6. Se realiza el descuento del 25% al total de de la venta .| |
|  |7. Si la venta aplica se mostrar "descuento aplicado" y el total de la venta con el descuento.| |


# Excepciones

Paso | Solución
|-- | --|
|2. Al ingresar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. La venta no hay mínimo 10 productos para aplicar al descuento | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|


