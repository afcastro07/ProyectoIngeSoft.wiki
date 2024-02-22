

ID : String

Producto: String

Cantidad_Prod: Integer

Precio_Venta: Integer


VENTAS

                              
PRODUCTOS
*

ID: String

Costo: Integer

Referencia: String

Marca: String

Modelo: String

Descripción: String

Imagen: String

Proveedor: String

*



Nombre_Provedor: String

ID_Proveedor: String

correo_electronico: String
PROVEEDORES


Email
ID : String

Proveedor: String

Sujeto: String

Cuerpo: String 





*


|Concepto | Descripción | Observaciones|
|--- |--- |--- |
|Ventas| Representa las ventas de los diferentes productos para vehículos.|  |
|Productos| Representa las diferentes características y/o atributos de los elementos que están a la venta.|  |
|Email| Representa la solicitación  que se envía al proveedor para saber que productos este dispone. | |
|Proveedores| Representa las características e información acerca del proveedor.  |  |
|Ventas - Productos| Relaciona las ventas con la identificación del producto vendido. | |
| Productos - Proveedores | Relaciona el producto vendido con el numero de identificación del proveedor del articulo. | |
|Email - Proveedores| Relaciona el correo del cliente con el ID del proveedor para así identificarlo.| |
