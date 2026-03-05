| Identificador | HU002 |
|---------------|--------|
| Nombre | Reportar Pago |
| Descripción | Como usuario quiero reportar el pago de las boletas reservadas ingresando mi número de identificación y si existe en el sistema permitirme registrar el número de comprobante.|
| Criterios de aceptación | * El sistema debe mostrar las reservas pendientes asociadas a esa identificacion |
|  | * El campo Identificación no debe estar vacío |
|  | * Se permitirá estrictamente un solo registro con el valor exacto |
|  | * En caso de error al confirmar el pago, se debe notificar al usuario |
|  | * En caso de no encontrar una reserva con esa identificacion, se debe notificar al usuario |
|  | * En caso de que el valor sea incorrecto el sistema no debe permitir realizar el pago |
|  | * Si el usuario intenta registrar otro comprobante para la misma compra, el sistema debe bloquear el registro e indicarle al usuario que el pago ya fue registrado |
|  | * Cuando el sistema confirme el pago, Las boletas deben quedar registradas al nombre del comprador |
|  | * El sistema al encontrar la reserva debe de mostrar la informacion de la reserva nombre del evento, fecha del evento, zona, asiento, cantidad de boletas y valor total |
|  | * El campo numero de comprobante no debe estar vacio |
|  | * Si el numero de comprobante es valido el sistema debe registrar el pago, cambiar el estado de la reserva a pagada y asociar las boletas al comprador |
| Mockups | <img width="811" height="837" alt="image" src="https://github.com/user-attachments/assets/6006bab4-fc1e-4cd8-80ce-3039ae511e46" /> |
| Autor | @JuanArenas |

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