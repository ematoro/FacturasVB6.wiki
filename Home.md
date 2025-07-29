# Welcome to the FacturasVB6 wiki!

Pequeño sistema de facturación que maneja varias entidades clave (clientes, artículos, usuarios/claves e incluso catálogos), cada una con sus propios formularios de mantenimiento.
## Módulo de clientes
El formulario Actualización de Clientes permite gestionar la ficha de cada cliente. Incluye campos para número de identificación (cédula), nombre, teléfono, dirección y fecha de nacimiento
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L242-L281)
. También incorpora opciones de sexo (masculino/femenino) y estado civil (soltero, casado, viudo o divorciado) mediante botones de opción
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L27-L89)
. Los botones disponibles permiten incluir clientes nuevos, modificarlos, buscar registros, eliminarlos, guardar cambios o cancelar la operación
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L107-L166)
; además se puede navegar entre registros (primero, anterior, siguiente, último) e imprimir la ficha del cliente
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L167-L220)
.
## Módulo de artículos
Otro formulario gestiona los artículos o productos que se venderán. Este formulario incluye campos para código, descripción, existencia (stock) y precio
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmarticulos.frm#L163-L194)
. Se proporcionan botones para incluir, modificar, buscar, eliminar, guardar, cancelar y navegar por los registros, así como para imprimir la ficha del artículo. El código también contiene procedimientos que verifican si un artículo existe, muestran sus datos y activan o desactivan controles según la acción (incluir, modificar, buscar o cancelar)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmarticulos.frm#L203-L297)
.
## Módulo de facturación
El formulario de facturas es la pantalla central donde se emiten los comprobantes de venta. Permite introducir el número y la fecha de la factura, seleccionar al cliente (cédula, nombre, teléfono y dirección) y agregar artículos con su código, descripción, cantidad y precio. Un cuadro de rejilla muestra las líneas de detalle de la factura. Existen botones para emitir la factura, modificar, buscar, eliminar, guardar, cancelar, imprimir o salir
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L35-L114).
También se pueden agregar o eliminar artículos dentro de la factura [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L115-L128).
El formulario calcula el subtotal, impuesto e importe total de la factura y permite escoger la forma de pago (crédito o contado) a través de opciones en un marco titulado “Forma de Pago” [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L187-L208).
Hay campos para mostrar subtotal, impuesto y total [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L266-L289), así como etiquetas descriptivas para los datos del cliente y del artículo [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L314-L372).

## Resumen
En términos generales, FacturasVB6 es un sistema de facturación básico que permite:
* Registrar y mantener información de clientes con controles de sexo y estado civil [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L27-L89).
* Registrar artículos con código, descripción, existencia y precio [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmarticulos.frm#L163-L194).
* Generar facturas: seleccionar cliente, añadir y quitar artículos, especificar cantidades y precios, elegir la forma de pago y calcular subtotal, impuestos y total [GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L35-L128)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L187-L208).
* Ejecutar operaciones comunes como incluir, modificar, buscar, eliminar, guardar, cancelar, imprimir y navegar por registros en cada módulo
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmclientes.frm#L107-L166)
[GitHub](https://github.com/ematoro/FacturasVB6/blob/main/frmfacturas.frm#L35-L114).

Es, en definitiva, un ejemplo de aplicación de escritorio que implementa un flujo completo de facturación con mantenimiento de maestros (clientes y artículos) y generación de comprobantes de venta.
