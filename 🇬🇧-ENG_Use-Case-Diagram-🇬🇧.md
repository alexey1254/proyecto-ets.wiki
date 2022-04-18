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

## __Actores__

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
    | References | Make Shipment, Make Shipment, Manage Supplier, Manage Schedules, Manage Customer, Manage Employee |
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

## __Casos de uso__