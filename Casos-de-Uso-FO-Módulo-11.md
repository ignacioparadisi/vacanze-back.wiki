| **Caso de uso** | Compra o pago de reservaciones |
| --- | --- |
| **Código** | 001 |
| **Autores** | Marco Licini, Pedro Alvarez, Rafael Sánchez |
| **Precondiciones** |1. 1)El usuario debe estar registrado en la plataforma
|                    |2. 2)El usuario debe poseer una reservación de un servicio a pagar
| **Condición Final de Éxito** | Se confirma la reservación del servicio siendo confirmado el pago realizado por el usuario a través de la plataforma Vacanze 
| **Condición Final de Fallo** | El usuario recibe un mensaje de error acompañado de un identificador indicando que no se pudo completar el pago |
| **Actor Primario** | Usuario del Sistema |
| **Disparador** | Presiona desde los distintos módulos botón Pagar (CkeckOut) |
| **Escenario principal de Éxito** |1. 1)El usuario presiona el botón pagar
||2. 2)Le muestra un resumen de sus reservaciones con sus costos respectivos y los montos totales a pagar
||3. 3)El usuario selecciona su método de pago (Debito, Crédito, Transferencia, Efectivo)
||4. 4)El usuario completa su información para realizar su pago
||5. 5)Aparece un mensaje de la transacción realizada y se confirma la reservación
||6. 6)Imprime Comprobante de pago por pantalla
| **Extensiones** | 3.1) El usuario puede seleccionar varios métodos de pago hasta totalizar su compra
||4.1)  Se valida la información suministrada|
||2.1) El usuario presiona botón cancelar o atrás y el caso de uso termina 
||6.1) El usuario puede exportar el comprobante a diferentes formatos    |