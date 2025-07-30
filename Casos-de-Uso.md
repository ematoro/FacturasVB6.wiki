# Casos de Uso del sistema SistemaFact
A partir de los formularios y el código del repositorio FacturasVB6 se pueden identificar cuatro casos de uso principales. Cada uno representa una tarea que el sistema permite realizar a los usuarios que inician sesión.
## CU01 - Gestionar clientes
* **Actor principal:** empleado administrativo o responsable de ventas.
* **Descripción general:** el actor administra la información de los clientes: crea nuevos registros, los modifica, los consulta o los elimina.
* **Precondición:** el usuario está autenticado y accede al formulario “Actualización de Clientes”.
* **Flujo principal:**
1. Elegir la acción: “Incluir” para crear un cliente nuevo, “Modificar” para actualizar uno existente, “Buscar” para localizarlo, “Eliminar” para borrarlo o “Guardar” para confirmar cambios
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L107-L166).
2. Introducir/actualizar los datos solicitados: cédula, nombre, fecha de nacimiento, sexo, estado civil, teléfono y dirección
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L27-L89).
3. Pulsar “Guardar”. El sistema verifica que la cédula no exista y ejecuta un INSERT o UPDATE sobre la tabla Clientes con los campos Cedula, Nombre, Fecnac, Sexo, Estadoc, Telefono y Direccion [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L546-L559).
* **Escenarios alternativos:**
> * Si la cédula ya está registrada, el sistema notifica el error y no graba el registro
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L541-L544).
> * Si se selecciona “Eliminar”, se solicita confirmación y luego se ejecuta DELETE FROM Clientes WHERE Cedula=…
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L525-L528).
* **Postcondición:** los datos de cliente quedan persistidos o actualizados en la base.

## CU02 - Gestionar artículos
* **Actor principal:** encargado de inventario.
* **Descripción general:** permite dar de alta, actualizar, consultar o eliminar productos en stock.
* **Precondición:** el usuario accede al formulario “Actualización de Artículos”.
* **Flujo principal:**
1. Seleccionar la acción: “Incluir”, “Modificar”, “Buscar”, “Eliminar” o “Guardar”.
2. Introducir/editar los datos del artículo: código, descripción, existencia (stock) y precio.
3. Al guardar, el sistema ejecuta una sentencia `INSERT INTO Articulos (Codigo,Descripcion,Existencia,Preciou)` o un `UPDATE` para actualizar los campos.
4. El botón “Imprimir” permite generar un reporte del artículo seleccionado.
* **Escenarios alternativos:**
  * Si el código ya existe, muestra un mensaje de error y no graba.
  * Al eliminar un producto se muestra un mensaje de confirmación y se ejecuta `DELETE FROM Articulos WHERE Codigo=…`.
## CU03 - Gestionar usuarios
* **Actor principal:** administrador del sistema.
* **Descripción general:** crea y administra cuentas de acceso y niveles de permisos.
* **Precondición:** el usuario abre el formulario “Actualización de Claves”.
* **Flujo principal:**
1. Elegir “Incluir” para crear un usuario o “Modificar” para editar uno existente; también puede buscar o eliminar.
2. Introducir los campos: clave, usuario, nombre y seleccionar el nivel (1 o 2).
3. Al guardar se ejecuta `INSERT INTO Usuarios (Clave,Usuario,Nombre,Nivel)` o su correspondiente `UPDATE`.
4. Se puede listar los usuarios registrados en un catálogo para seleccionarlos.
* **Escenarios alternativos:**
  * Si la clave ya existe, el sistema lo informa y no almacena el registro.
  * Al eliminar se solicita confirmación antes de ejecutar el `DELETE`.
## CU04 - Emitir y gestionar facturas
* **Actor principal:** operador de ventas.
* **Descripción general:** genera comprobantes de venta asociando un cliente y diversos artículos, calcula totales y actualiza inventario.
* **Precondición:** el usuario accede al formulario “Facturas”.
* **Flujo principal:**
1. Registrar o seleccionar el cliente: número de factura, fecha, cédula, nombre, teléfono y dirección.
2. Agregar artículos mediante el botón “Agregar Artículos”; el sistema abre un catálogo de artículos y rellena código, descripción, cantidad y precio en una rejilla de cinco columnas.
3. Calcular subtotal, impuesto y total; seleccionar la forma de pago (contado o crédito) mediante los botones de opción.
4. Guardar la factura (o “Emitir”), lo que insertaría un registro en la tabla *Facturas* y múltiples registros en *DetalleFacturas* (no visible en el código pero implícito).  Al confirmar, se actualiza la existencia de cada artículo (funciones `RestarExistencia` y `SumarExistencia`).
5. Opcionalmente imprimir la factura o cancelar la operación mediante los botones correspondientes.
* **Escenarios alternativos:**

  * Si se cancela o se elimina un artículo, la existencia se suma de nuevo mediante `SumarExistencia`.
  * Si el stock de un artículo no es suficiente, debería avisar al usuario (este control no está explicitado en el código).

---

Estos casos de uso proporcionan una visión estructurada de cómo interactúan los diferentes tipos de usuarios con el sistema, reflejando las operaciones observadas en los formularios y las consultas a la base de datos del proyecto.


