# Requerimientos del Sistema

### **RF-01 - Consulta de movimientos**
| Campo                     | Descripción |
|---------------------------|-------------|
| **Identificación del requerimiento** | RF-01 |
| **Nombre del requerimiento** | Consulta de movimientos |
| **Descripción del requerimiento** | Permite a un cliente consultar las compras realizadas con su(s) tarjeta(s) de crédito. |
| **Entradas** | - Número de tarjeta de crédito. <br> - Identificación del cliente. <br> - Fecha desde (opcional). <br> - Fecha hasta (opcional). |
| **Salidas** | Lista de compras realizadas: <br> - Fecha y hora de la transacción <br> - Valor <br> - Clase de movimiento <br> - Establecimiento <br> - Terminal |
| **Transacciones** | 1. El cliente envía una solicitud al servidor con su identificación y número de tarjeta. <br> 2. El servidor consulta la base de datos y devuelve los movimientos asociados a la tarjeta. |
| **Requerimiento NO funcional** | La consulta debe realizarse en menos de 2 segundos. |
| **Prioridad del requerimiento** | Alta |

---

### **RF-02 - Consulta de cupo disponible**
| Campo                     | Descripción |
|---------------------------|-------------|
| **Identificación del requerimiento** | RF-02 |
| **Nombre del requerimiento** | Consulta de cupo disponible |
| **Descripción del requerimiento** | Permite al cliente consultar el cupo disponible de su(s) tarjeta(s) de crédito. |
| **Entradas** | - Número de tarjeta de crédito. <br> - Identificación del cliente. |
| **Salidas** | - Cupo disponible a la fecha actual. |
| **Transacciones** | 1. El cliente envía una solicitud al servidor con su identificación y número de tarjeta. <br> 2. El servidor consulta la base de datos y devuelve el cupo disponible asociado a la tarjeta. |
| **Requerimiento NO funcional** | La consulta debe realizarse en menos de 2 segundos. |
| **Prioridad del requerimiento** | Media |
