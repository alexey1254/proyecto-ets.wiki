<div align="justify">
<h1>Entity/Relationship  Diagram</h1>

Our database is based on the following __Entity/Relationship__ model:

<div align="center">
<a href="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/EntityRelationship%20ModelProject.drawio.png">
  <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/diagramas/EntityRelationship%20ModelProject.drawio.png" height="300px"  />
</a>
</div>

From which a total of 15 tables were obtained, of which we describe below their attributes, <u>primary</u> and __foreign__ keys:

__Employee__ (<u>employeeCode</u>, dni, name, surname, birthDate, position, __validateCode__)

__Administrator__ (<u>administratorCode</u>, dni, __validateCode__)

__Customer__ (<u>codigoCliente</u>, dni, name, surname, address, __validateCode__)

__Validate__ (<u>validateCode</u>, password)

__Schedule__ (<u>scheduleCode</u>, startTime, endTime, daysWeek)

__EmployeeSchedule__ (__<u>employeeCode</u>__, __<u>scheduleCode</u>__)

__Supplier__ (__<u>supplierCode</u>__, cif, name, address, phone)

__AdministratorSupplier__ (__<u>administratorCode</u>__, __<u>supplierCode</u>__)

__SupplierProduct__ (__<u>supplierCode</u>__, __<u>productCode</u>__)

Product (<u>productCode</u>, name, weight, price, stock)

Shipping (<u>shippingCode</u>, requestDate, shippingDate, estimatedDate, status, __administratorCode__)

Purchase (<u>purchaseCode</u>, orderNum, date, shippingCode, __customerCode__)

ProductPurchase (__<u>productCode</u>__, __<u>purchaseCode</u>__, quantity)

Book (__<u>customerCode</u>__, __<u>productCode</u>__, quantity, startDate, endDate)

</div>

### [Go back](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home)