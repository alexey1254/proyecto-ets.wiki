# Especificación de casos de uso

<div align="justify">
Partiendo del proyecto <a href="https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AA%F0%9F%87%B8-ES_Home-%F0%9F%87%AA%F0%9F%87%B8">anteriormente descrito</a>, obtenemos el siguiente diagrama de casos de uso
</div>

<div align="center">
<a href="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/CasoDeUsoProyecto-CasosDeUso2.0.drawio.png">
  <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/CasoDeUsoProyecto-CasosDeUso2.0.drawio.png" height="450px"  />
</a>
</div>

<div align="justify">
Donde vemos tres actores el Jefe/Administrador que es quien podrá realizar la mayoría de las tareas y el Empleado que podrá acceder solo a algunas de ellas y el Cliente que también podrá acceder solo a alguna de las tareas. Para poder realizar cualquiera de ella cada uno de los actores deberá identificarse previamente. 

<div>

## __Actores__

- ### Cliente

    |  Actor | Cliente |
    |---|---|
    | Descripción  | Es la persona que realiza una búsqueda o compra |
    | Características  |  |
    | Relaciones |  |
    | Referencias | Realizar Compra, Buscar Producto |
    |  Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 23/03/2022 |

- ### Administrador

    |  Actor | Administrador |
    |---|---|
    | Descripción  | Jefe de la empresa  |
    | Características  |  |
    | Relaciones | Empleado |
    | Referencias | Realizar Envío, Gestionar Stock, Gestionar Proveedor, Gestionar Horarios, Gestionar Cliente, Gestionar Empleado |
    |  Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 23/03/2022 |

- ### Empleado

    |  Actor | Empleado |
    |---|---|
    | Descripción  | Cualquier empleado que trabaje en la empresa  |
    | Características  |  |
    | Relaciones | Administrador |
    | Referencias | Realizar Envío, Ver-Gestionar Stock, Ver-Gestionar Proveedor, Ver-Gestionar Horarios, Gestionar Cliente |
    |  Notas |   |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 23/03/2022 |

## __Casos de uso__

- ### Validarse

    |  Caso de Uso CU | Validarse |
    |---|---|
    | Fuentes  | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor  | Cliente, Administrador, Empleado |
    | Descripción | Se deberán identificar para poder obtener el rol correspondiente en la aplicación. |
    | Flujo básico | Validarse |
    | Pre-condiciones | Validarse |  
    | Post-condiciones  |  |  
    |  Requerimientos | Haber sido dado de alta por el Administrador |
    |  Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 21/04/2022 |

- ### Buscar Producto

    |  Caso de Uso CU | Buscar Producto |
    |---|---|
    | Fuentes  | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor  | Cliente |
    | Descripción | Busca cualquier producto publicado por la empresa. |
    | Flujo básico | Validarse -> Buscar Producto |
    | Pre-condiciones | Validarse |  
    | Post-condiciones  |  |  
    |  Requerimientos |  |
    |  Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 24/03/2022 |

- ### Realizar Compra

    |  Caso de Uso CU | Realizar compra  |
    |---|---|
    | Fuentes  | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki) |
    | Actor  | Cliente |
    | Descripción | El cliente realiza la compra |
    | Flujo básico | Validarse -> Buscar Producto -> Realizar Compra |
    | Pre-condiciones | El cliente deberá tener alguno de los métodos de pago con los que se trabaja: Tarjeta de crédito/debito, dinero en metálico, PayPal o Bizum |  
    | Post-condiciones  | Solicitar Envío, Recoger, Devolver|  
    |  Requerimientos | Estar registrado y haber iniciado sesión (validarse) |
    |  Notas | |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    |Fecha | 24/03/2022 |

- ### Realizar Envío

    |  Caso de Uso CU | Realizar Envío  |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Empleado, Administrador |
    | Descripción | Cuando Cliente solicita el Envío, tanto Empleado como Administrador podrán Realizar Envío.  |
    | Flujo básico | Realizar Compra -> Solicitar Envío -> Realizar Envío |
    | Pre-condiciones | El Cliente deberá Solicitar el Envío |  
    | Post-condiciones | |  
    | Requerimientos | Confirmación de compra |
    | Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

- ### Gestionar Stock

    |  Caso de Uso CU | Gestionar Stock  |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Administrador, Empleado |
    | Descripción | Este caso de uso sirve para que Administrador pueda Dar Alta, Dar Baja, Ver y Editar productos en stock. Mientras que Empleado solo podrá Ver el stock. |
    | Flujo básico | Validarse -> Gestionar Stock |
    | Pre-condiciones | Validarse |  
    | Post-condiciones |  |  
    | Requerimientos | Ser Empleado o Administrador |
    | Notas | Al editar un producto se puede eliminar |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

- ### Gestionar Proveedor

    |  Caso de Uso CU | Gestionar proveedor  |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Empleado, Administrador |
    | Descripción | Este caso de uso sirve para que Administrador pueda Dar Alta, Dar Baja, Ver y Editar proveedores. Mientras que Empleado solo podrá Ver proveedores. |
    | Flujo básico | Validarse -> Gestionar Proveedor |
    | Pre-condiciones | Validarse |  
    | Post-condiciones |  |  
    | Requerimientos | |
    | Notas | Al editar un proveedor se puede eliminar |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

- ### Gestionar Horarios

    |  Caso de Uso CU | Gestionar Horarios  |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Administrador, Empleado |
    | Descripción | Este caso de uso sirve para que Administrador pueda Ver, Crear y Editar los horarios de los empleados. Mientras que Empleado solo podrá Ver horario. |
    | Flujo básico | Validarse -> Gestionar Horarios |
    | Pre-condiciones | Validarse |  
    | Post-condiciones |  |  
    | Requerimientos | |
    | Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

- ### Gestionar Cliente

    |  Caso de Uso CU | Gestionar Cliente |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Empleado, Administrador |
    | Descripción | Este caso de uso sirve para que Administrador y Empleado puedan Dar Alta, Dar Baja, Ver y Editar clientes. |
    | Flujo básico | Validarse -> Gestionar Cliente |
    | Pre-condiciones | Validarse |  
    | Post-condiciones |  |  
    | Requerimientos | |
    | Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

- ### Gestionar Empleado

    |  Caso de Uso CU | Gestionar Empleado  |
    |---|---|
    | Fuentes | [Este caso de uso se sustenta aqui](https://github.com/alexey1254/proyecto-ets/wiki)  |
    | Actor | Administrador |
    | Descripción | Este caso de uso sirve para que Administrador pueda Dar Alta, Dar Baja, Ver y Editar empleados. |
    | Flujo básico | Validarse -> Gestionar Empleado |
    | Pre-condiciones | Validarse |  
    | Post-condiciones |  |  
    | Requerimientos | Ser Administrador |
    | Notas | Al editar, también se puede borrar el empleado |
    | Autores  | Grace Stephanie Caraballo Pose y Alejandro Marrero Cabrera |
    | Fecha | 24/03/2022 |

### [Volver](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AA%F0%9F%87%B8-ES_Home)
