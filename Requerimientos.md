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

---

### **RF-03 - Monitoreo y reinicio automático del servidor**
| Campo                     | Descripción |
|---------------------------|-------------|
| **Identificación del requerimiento** | RF-03 |
| **Nombre del requerimiento** | Monitoreo y reinicio automático del servidor |
| **Descripción del requerimiento** | Un proceso automático debe monitorear el estado del servidor y, en caso de que se encuentre caído, intentar reiniciarlo. |
| **Entradas** | - Estado del servidor (activo/inactivo). |
| **Salidas** | - Notificación en logs sobre el estado del servidor. <br> - Intento de reinicio del servidor en caso de fallo. |
| **Transacciones** | 1. Un proceso programado verifica cada 10 segundos si el servidor está activo. <br> 2. Si el servidor está caído, se ejecuta un proceso para reiniciarlo automáticamente. <br> 3. Se genera un log con la acción realizada. |
| **Requerimiento NO funcional** | El proceso de verificación debe ejecutarse de manera eficiente para no afectar el rendimiento del sistema. |
| **Prioridad del requerimiento** | Alta |

---

### **RF-04 - Reintentos de conexión del cliente**
| Campo                     | Descripción |
|---------------------------|-------------|
| **Identificación del requerimiento** | RF-04 |
| **Nombre del requerimiento** | Reintentos de conexión del cliente |
| **Descripción del requerimiento** | Si el cliente no puede conectarse al servidor, debe intentar reconectarse un número limitado de veces antes de mostrar un mensaje de error. |
| **Entradas** | - Dirección y puerto del servidor. |
| **Salidas** | - Mensaje de éxito si la conexión es exitosa. <br> - Mensaje de error si se agotaron los intentos. |
| **Transacciones** | 1. El cliente intenta conectarse al servidor. <br> 2. Si la conexión falla, espera unos segundos y vuelve a intentarlo. <br> 3. Se repite hasta un máximo de 3 intentos. <br> 4. Si después de los intentos no se logra la conexión, se muestra un mensaje de error al usuario. |
| **Requerimiento NO funcional** | El tiempo de espera entre intentos debe ser de 5 segundos para no afectar la experiencia del usuario. |
| **Prioridad del requerimiento** | Alta |

---

### **RF-05 - Implementación de balanceador de carga**
| Campo                     | Descripción |
|---------------------------|-------------|
| **Identificación del requerimiento** | RF-03 |
| **Nombre del requerimiento** | Implementación de balanceador de carga |
| **Descripción del requerimiento** | Permite distribuir las solicitudes de los clientes entre múltiples servidores, asegurando disponibilidad y optimización del procesamiento. |
| **Entradas** | - Peticiones de consulta de movimientos, consulta de cupo, compra y pago. |
| **Salidas** | - Respuesta procesada del servidor que atendió la solicitud. |
| **Transacciones** | 1. El cliente envía una solicitud de servicio (movimientos, cupo, compra o pago). <br> 2. El balanceador de carga recibe la solicitud y determina qué servidor está disponible. <br> 3. Si un servidor está ocupado o caído, redirige la solicitud a otro servidor. <br> 4. El servidor seleccionado procesa la solicitud y envía la respuesta al balanceador. <br> 5. El balanceador reenvía la respuesta al cliente. |
| **Requerimiento NO funcional** | El balanceo de carga debe distribuir la carga equitativamente entre los servidores. |
| **Prioridad del requerimiento** | Alta |

