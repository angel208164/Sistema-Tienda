# Sistema-Tienda
App para registrar ventas e inventario de un negocio
Hecho en Visual Studio con lenguaje C# de .NET Framework.

<img width="797" height="474" alt="image" src="https://github.com/user-attachments/assets/8c9d91ac-42e1-4e7d-a3ec-6e1cb842a8e8" />

<img width="795" height="475" alt="image" src="https://github.com/user-attachments/assets/737bce99-3e52-4c4f-9361-b8de554dd3c2" />

Nota: Los datos que se ven en las capturas son datos de prueba. Los pueden eliminar.

Funciones:
- Añadir, Actualizar y Eliminar productos al inventario.
- Añadir productos al carrito para cada pedido.
- Generar Factura de la venta realizada.

Instrucciones:
- Productos:
  1.  Para añadir un producto se rellenan los campos y se da click en el botón Crear.
  2.  Para Actualizar se selecciona el producto en la tabla, se digita el cambio y se da click en el botón Actualizar.
  3.  Para Eliminar se hace el mismo proceso con Actualizar pero esta vez se da click en el botón Eliminar.
  4.  Si al seleccionar un producto de la tabla quieres que los campos estén vacíos se da click al botón Limpiar.
 
- Venta:
  1. La tabla que está en la parte inferior izquiera contiene los productos disponibles. De ahí se selecciona el producto que se necesita añadir al carrito. También se puede hacer búsqueda del producto escribiendo el código o el nombre en los respectivos campos.
  2. Se define la cantidad del producto y se da al botón Registrar para añadirlo al carrito. Cuando se registra el producto se resta la cantidad del inventario.
  3.  Si se selecciona un producto que no se quiere añadir al carrito se da al botón limpiar para vaciar los campos.
  4.  El total se acumula de forma automática conforme se va añadiendo los productos.
  5.  Después de añadir los productos al inventario se da al botón Actualizar que está en la parte inferior izquierda para que se muestren en la tabla de productos.
  6.  Al terminar el pedido, se da al botón Finalizar Pedido para Generar la Factura.
 
- Factura:
  1. Se ve una tabla con los productos del carrito, junto al total se introduce el valor recibido de parte del cliente y presionando ENTER se muestra el cambio que queda.


