|Campo| Información|
|-- | --
| Autor | David Martínez 
| Nombre | Calcular el 20% adicional de la compra
| Descripción | El sistema debe calcular el del 20% adicional al valor total de la venta.
| Datos entrada | Valor total de la compra.
| Datos salida | valor total de la compra con el 20% adicional.
| Actor | Administrador
| Requerimiento base | RQ-03.
| Precondiciones | El usuario debe hacer una compra mínimo de 3 productos.
| Postcondiciones | Se aplica el 20% adicional al total de la venta.
|Mockup| N.A


# Flujo

|Actor | Sistema
-- | --
|1. Hacer click al botón llamado "Aplicar el 20% adicional". |  |
|  | 2. Aparece formulario "20% adicional".|
|3. Se ingresa los productos de la venta : Id de los productos de la venta y la venta total.|
|4. Hacer click al botón aplicar Adicionar el 20% total de la venta.|
|  |5. El sistema cuenta si hay mínimo 3 productos ingresados para aplicar.| |
|  |6. Se realiza el descuento del 20% al total de de la venta .| |
|  |7. Si la venta aplica se muestra "20% adicionado" y el  valor total de la venta con la adición.| |

# Excepciones

Paso | Solución
|-- | --|
|2. Al ingresar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup|
|3. La venta no hay mínimo 3 productos para generar la venta | Generar un mensaje en un popup|
|4. El formulario tiene uno o varios campos pendientes o vacíos | Generar un mensaje en un popup|
