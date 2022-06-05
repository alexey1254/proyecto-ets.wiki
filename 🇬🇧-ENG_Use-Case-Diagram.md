# Use case specification

<div align="justify">
Starting from the project <a href="https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7">described above</a>, we obtain the following use case diagram
</div>

<div align="center">
<a href="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/UseCaseProjectCasoDeUsoProyecto-UseCase2.0.drawio.png">
  <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/UseCaseProjectCasoDeUsoProyecto-UseCase2.0.drawio.png" height="450px"  />
</a>
</div>

<div align="justify">
Where we see three actors, the Boss/Administrator, who is the one who will be able to carry out most of the tasks and the Employee, who will be able to access only some of them, and the Client, who will also be able to access only some of the tasks. In order to carry out any of it, each of the actors must previously identify themselves.
<div>

## __Actors__

- ### Customer

    | Actor | Customer |
    | --- | --- |
    | Description | It is the person who makes a search or purchase |
    | Features |  |
    | Relationship |  |
    | References | Make a Purchase, Search Product |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Administrator

    | Actor | Administrator |
    | --- | --- |
    | Description | Head of the company |
    | Features |  |
    | Relationship | Employee |
    | References | Make Shipment, Manage Stock, Manage Supplier, Manage Schedules, Manage Customer, Manage Employee |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Employee

    | Actor | Employee |
    | --- | --- |
    | Description | Any employee who works in the company  |
    | Features |  |
    | Relationship | Administrator |
    | References | Make Shipment, See-Manage Stock, See-Manage Supplier, See-Manage Schedules, Manage Client |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

## __Use Cases__

- ### Validate

    |  Caso de Uso CU | Validate |
    |---|---|
    | Fuentes  | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor  | Customer, Administrator, Employee |
    | Descripción | They must be identified in order to obtain the corresponding role in the application. |
    | Flujo básico | Validate |
    | Pre-condiciones |  |  
    | Post-condiciones  |  |  
    |  Requerimientos | Have been registered by the Administrator |
    |  Notas |  |
    | Autores  | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    |Fecha | 21/04/2022 |

- ### Search Product

    |  Use Case | Search Product |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor  | Customer |
    | Description | Search for any product published by the company. |
    | Basic Path | Validate -> Search Product |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements |  |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Make a Purchase

    |  Use Case | Make a purchase |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor  | Customer |
    | Description | The customer makes the purchase. |
    | Basic Path | Validate -> Search Product -> Make a purchase |
    | Pre-condition | The client must have one of the payment methods with which we work: Credit/debit card, cash, PayPal or Bizum. |  
    | Post-condition | Request Shipping, Pick Up, Return |  
    | Requirements | Be registered and have logged in (validate). |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Make Shipment

    |  Use Case | Make Shipment |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator, Employee |
    | Description | When the Client requests the Shipment, both Employee and Administrator will be able to Make Shipment.  |
    | Basic Path | Make a purchase -> Request Shipping -> Make Shipment |
    | Pre-condition | The Client must Request the Shipment. |  
    | Post-condition |  |  
    | Requirements | Purchase confirmation. |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Manage Stock

    |  Use Case | Manage Stock |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator, Employee |
    | Description | This use case is used so that the Administrator can To Register, Unsubscribe, See and Edit products in stock. While Employee will only be able to See the stock. |
    | Basic Path | Validate -> Manage Stock |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements | Be Administrator or Employee |
    | Notes | When editing a product it can be deleted |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Manage Supplier

    |  Use Case | Manage Supplier |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator, Employee |
    | Description | This use case is used so that the Administrator can To Register, Unsubscribe, See and Edit suppliers. While Employee will only be able to See the suppliers. |
    | Basic Path | Validate -> Manage Supplier |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements |  |
    | Notes | When editing a supplier it can be deleted |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Manage Schedules

    |  Use Case | Manage Schedules |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator, Employee |
    | Description | This use case is used so that the Administrator can See, Create and Edit schedules. While Employee will only be able to See the schedules. |
    | Basic Path | Validate -> Manage Schedules |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements |  |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Manage Customer

    |  Use Case | Manage Customer |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator, Employee |
    | Description | This use case is used so that the Administrator and Employee can To Register, Unsubscribe, See and Edit costumers. |
    | Basic Path | Validate -> Manage Customer |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements |  |
    | Notes |  |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |

- ### Manage Employee

    |  Use Case | Manage Employee |
    | --- | --- |
    | Application | [This use case is supported here](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home-%F0%9F%87%AC%F0%9F%87%A7) |
    | Actor | Administrator |
    | Description | This use case is used so that the Administrator can To Register, Unsubscribe, See and Edit employees. |
    | Basic Path | Validate -> Manage Employee |
    | Pre-condition | Validate |  
    | Post-condition |  |  
    | Requirements | Be Administrator |
    | Notes | When editing an employer it can be deleted |
    | Authors | Grace Stephanie Caraballo Pose and Alejandro Marrero Cabrera |
    | Date | 16/04/2022 |


### [Go back](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home)
