| Identificador | HU002 |
|---------------|--------|
| Nombre | Comprar boletas |
| Descripción | Como usuario quiero comprar boletas para un evento ingresando nombre del evento, identificación de la zona y número de boletas, y seleccionar el método de pago (tarjeta de crédito, débito o PSE), para asegurar mis entradas. Durante el registro de la compra debo ingresar mi nombre y número de identificación (cédula). Puedo comprar boletas de diferentes zonas, pero máximo 10 boletas en total por compra. Las boletas deben mantenerse reservadas por 24 horas; si pasa ese tiempo y no se confirma el pago, deben quedar nuevamente disponibles. |
| Criterios de aceptación | * El campo Nombre del evento no debe estar vacío |
|  | * El usuario debe poder seleccionar una o varias zonas disponibles |
|  | * El número de boletas no debe estar vacío ni ser menor o igual a cero |
|  | * El usuario puede comprar boletas de diferentes zonas |
|  | * El máximo de boletas permitidas por compra es 10 |
|  | * El usuario debe seleccionar un método de pago (tarjeta crédito, débito o PSE) |
|  | * El campo Nombre del comprador no debe estar vacío |
|  | * El campo Identificación no debe estar vacío |
|  | * Si la cantidad solicitada supera la disponibilidad, el sistema debe mostrar un mensaje de error |
|  | * Las boletas deben quedar reservadas por 24 horas |
|  | * Si después de 24 horas no se confirma el pago, las boletas deben liberarse automáticamente |
|  | * El tiempo de reserva debe configurarse mediante un archivo de propiedades |
|  | * En caso de error en la compra, se debe notificar al usuario |
| Mockups | <img width="528" height="522" alt="image" src="https://github.com/user-attachments/assets/42b700f0-c51b-4f4f-b5d6-db0fe7ba7b1f" /> |
| Autor | @LauraMontaña |

### Revisión 
| Criterio     | Comentario        | Realizado por | Solucionado |
|--------------|------------------|--------------|-------------|
| Completo     | << Comentario >> | @usuario     | << Sí/No >> |
| Consistente  | << Comentario >> | @usuario     | << Sí/No >> |
| Negociable   | << Comentario >> | @usuario     | << Sí/No >> |
| Valiosa      | << Comentario >> | @usuario     | << Sí/No >> |
| Estimable    | << Comentario >> | @usuario     | << Sí/No >> |
| Pequeña      | << Comentario >> | @usuario     | << Sí/No >> |
| Comprobable  | << Comentario >> | @usuario     | << Sí/No >> |