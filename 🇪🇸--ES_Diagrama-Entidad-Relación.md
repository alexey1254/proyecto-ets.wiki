<div align="justify">
<h1>Diagrama Entidad/Relación</h1>

Nuestra base de datos se sustenta en el siguiente modelo __Entidad/Relación__:

<div align="center">
<a href="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/ModeloEntidadRelacionProyecto.drawio.png">
  <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/ModeloEntidadRelacionProyecto.drawio.png" height="300px"  />
</a>
</div>

Del cual se obtienen un total de 15 tablas de las cuales describimos a continuación sus atributos, claves <u>primarias</u> y __foráneas__:

__Empleado__ (<u>codigoEmpleado</u>, dni, nombre, apellido1, apellido2, fechaNacimiento, cargo, __codigoValidarse__)

__Administrador__ (<u>codigoAdministrador</u>, dni, __codigoValidarse__)

__Cliente__ (<u>codigoCliente</u>, dni, nombre, apellido1, apellido2, direccion, __codigoValidarse__)

__Validarse__ (<u>codigoValidarse</u>, contrasenia)

__Horario__ (<u>codigoHorario</u>, horaInicio, horaFin, diasSemana)

__HorarioEmpleado__ (__<u>codigoEmpleado</u>__, __<u>codigoHorario</u>__)

__Proveedor__ (<u>codigoProveedor</u>, cif, nombre, direccion, telefono)

__AdministradorProveedor__ (__<u>codigoAdministrador</u>__, __<u>codigoProveedor</u>__)

__ProveedorProducto__ (__<u>codigoProveedor</u>__, __<u>codigoProducto</u>__)

__Producto__ (<u>codigoProducto</u>, nombre, peso, precio, stock)

__Envio__ (<u>codigoEnvio</u>, fechaSolicitud, fechaEnvio, fechaEstimada, estado, __codigoAdministrador__)

__Compra__ (<u>codigoCompra</u>, numFactura, fecha, codigoEnvio, __codigoCliente__)

__ProductoCompra__ (__<u>codigoProducto</u>__, __<u>codigoCompra</u>__, cantidad)

__Reserva__ (__<u>codigoCliente</u>__, __<u>codigoProducto</u>__, cantidad, fechaInicio, fechaFin)

</div>

### [Volver](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AA%F0%9F%87%B8-ES_Home)