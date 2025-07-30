# Casos de Uso del sistema Sisfact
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