# Modelo de datos del sistema Sisfact
A partir de las consultas SQL embebidas en los formularios de Visual Basic 6 puede inferirse el esquema básico de la base de datos. La aplicación usa una DSN llamada sisfact y trabaja con tablas simples para maestros, usuarios y facturación. A continuación se resume el modelo de datos deducido:
* **Clientes** – mantiene la información personal de los compradores. Las operaciones de inserción/modificación construyen la sentencia
INSERT INTO Clientes (Cedula, Nombre, Fecnac, Sexo, Estadoc, Telefono, Direccion)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L546-L559)
, lo que indica que la tabla tiene como clave primaria la cédula de identidad (Cedula) y campos para nombre (Nombre), fecha de nacimiento (Fecnac), sexo (Sexo), estado civil (Estadoc), teléfono (Telefono) y dirección (Direccion). Los valores de Sexo se expresan como “M” o “F” en el formulario, y Estadoc adopta opciones como Soltero, Casado, Viudo o Divorciado (según los botones de opción mostrados en el formulario).
* **Artículos** – almacena los productos que se venden. El formulario de artículos utiliza la consulta
INSERT INTO Articulos (Codigo, Descripcion, Existencia, Preciou)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmarticulos.frm#L368-L384)
. Por tanto, la tabla incluye un campo clave Codigo (código del artículo), la descripción (Descripcion), la existencia o unidades en stock (Existencia) y el precio unitario (Preciou). Los procedimientos RestarExistencia y SumarExistencia en el formulario de facturas actualizan la cantidad en existencias cuando se emite o cancela una factura, lo que sugiere que Existencia es numérico
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L403-L433).
* **Usuarios** – gestiona credenciales y niveles de acceso. El formulario de claves ejecuta consultas como
INSERT INTO Usuarios (Clave, Usuario, Nombre, Nivel)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclaves.frm#L321-L329)
 para crear registros, por lo que la tabla Usuarios contiene la clave de acceso (Clave), un identificador de usuario (Usuario), el nombre completo (Nombre) y un campo Nivel que indica el nivel de permisos (opciones “1” o “2” se eligen en el formulario).
* **Facturas** – aunque el código de facturación no muestra una sentencia completa de inserción, el formulario dispone de campos para el número de factura, fecha, cédula del cliente, nombre, teléfono, dirección, y totales (subtotal, impuesto y total)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L266-L289)
. También permite elegir la forma de pago (contado o crédito)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L187-L208)
. Es razonable deducir que existe una tabla Facturas con campos como Numero (clave), Fecha, Cedula (clave foránea a Clientes), FormaPago, Subtotal, Impuesto y Total.
* **Detalle de facturas** – el formulario de facturas utiliza una rejilla con cinco columnas para listar artículos, cantidades, precios e importes. Los botones “Agregar Artículos” y “Eliminar Artículos” insertan o quitan líneas, y las funciones RestarExistencia/SumarExistencia actualizan el stock
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L115-L128)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L403-L433)
. Aunque no se ve la instrucción SQL, normalmente se usaría una tabla DetalleFacturas con campos Numero (clave foránea a Facturas), Codigo (clave foránea a Artículos), Cantidad, Precio e Importe.

En síntesis, la base de datos del sistema está compuesta por un pequeño conjunto de tablas relacionales:
* **Clientes** (Cedula, Nombre, Fecnac, Sexo, Estadoc, Telefono, Direccion)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L546-L559).
* **Articulos** (Codigo, Descripcion, Existencia, Preciou)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmarticulos.frm#L368-L384).
* **Usuarios** (Clave, Usuario, Nombre, Nivel)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclaves.frm#L321-L329).
* **Facturas** (probablemente Numero, Fecha, Cedula, FormaPago, Subtotal, Impuesto, Total y campos de totales)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L266-L289).
* **DetalleFacturas** (para las líneas de la factura: Numero, Codigo, Cantidad, Precio, Importe)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L115-L128).

Estas tablas se relacionan a través de claves: las facturas apuntan al cliente mediante Cedula, y el detalle de la factura referencia tanto la factura (Numero) como al artículo (Codigo).
