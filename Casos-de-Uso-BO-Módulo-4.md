=='''Modulo 4: Módulo para la venta de boletos y ejecución de check-in, incluyendo el equipaje.'''==

==='''VA_CU_BO_04_01: Venta de Boletos'''===
{| 
!Caso de uso
|Venta de Boletos
|- 
!Código
|VA_CU_BO_04_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario debe tener seleccionado un avión y una ruta comercial.
*2. La fecha debe ser posterior a la actual del sistema.
|-
!Condición Final del Éxito
|El usuario recibe un mensaje diciendo “boleto comprado” con el id de la transacción y la fecha.
|-
!Condición Final de Fallo
|El usuario recibe un mensaje diciendo “Transacción fallida”
Con un código de error dependiendo del error.
|-
!Actor Primario
|Usuario del sistema.
|-
!Disparador
|El usuario presiona Botón Comprar Boletos.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario presiona el botón de Comprar boletos.
*2. El sistema solicita los siguientes datos: 
* Tipo de vuelo (ida y vuelta, solo ida)
* Origen
* Destino
* Fechas
* Pasajeros
* Ofertas
* Tipo de pago
* Datos de tarjeta
* Correo del usuario
*3. El sistema valida los datos obtenidos.
*4. Se confirma la transacción y se genera un token de la transacción.
*5. Se devuelve la respuesta.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*1.1. El usuario presionó botón "Atrás". El caso de uso termina.
*2.1. El sistema determina si los datos obtenidos son válidos o incorrectos. El sistema
revierte la acción y notifica al usuario.

|-
|-

|}

==='''VA_CU_BO_04_02: Registro Check-In'''===
{| 
!Caso de uso
|Registro Check-In
|- 
!Código
|VA_CU_BO_04_02
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El hotel, avión o crucero debe tener los datos de la reservación o compra
del boleto.
*2. La fecha de la reservación debe corresponder a la que aparece en la
reservación o boleto.
|-
!Condición Final del Éxito
|El Hotel, Crucero o Avión recibe un mensaje diciendo “
Check-in exitoso” con el id de la transacción y la fecha del
check-in.
|-
!Condición Final de Fallo
|El usuario recibe un mensaje diciendo “Check-in fallido
Vuelva a intentar”. Con un código de error dependiendo
del error.
|-
!Actor Primario
|Usuario(Hotel, Avión, Crucero) del Sistema.
|-
!Disparador
|El usuario presiona Botón Registrar Check-in.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario presiona el botón de Registrar Check-in
*2 El sistema solicita los siguientes datos de la reserva:
* Datos del usuario que reservo:
* Pasaporte
* Numero tarjeta
* Id de transacción de la reservación(opcional)
* Id de compra de boleto(opcional)
* Nombre y Apellido
* correo
*3. El sistema valida los datos obtenidos.
*4. Se confirma la transacción y se genera un token de la transacción
*5. Se devuelve la respuesta
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*2.1. El sistema determina si los datos obtenidos son válidos o incorrectos. El sistema
revierte la acción y notifica al usuario.
|-
|-

|}

==='''VA_CU_BO_04_03: Registro de Equipajes'''===
{| 
!Caso de uso
|Registro de Equipajes
|- 
!Código
|VA_CU_BO_04_03
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El hotel, avión o crucero deben haber validado el check-in del usuario.
*2. La fecha de la reservación debe corresponder a la que aparece en la reservación o boleto.
|-
!Condición Final del Éxito
|El Hotel, Crucero o Avión recibe un mensaje diciendo
“Registro exitoso de Equipaje” con el id de la transacción y
la fecha del Registro.
|-
!Condición Final de Fallo
|El usuario recibe un mensaje diciendo “Registro de
Equipaje fallido Vuelva a intentar”. Con un código de error
dependiendo del error.
|-
!Actor Primario
|Usuario(Hotel, Avión, Crucero) del Sistema.
|-
!Disparador
|El usuario presiona Botón Registrar Equipaje.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario llena un formulario con los siguientes datos:
* Cantidad de equipajes
* Pasaporte
* Nombre de Dueño
* Nombre de registrante
* Fecha de registro
*2. El Sistema valida los datos ingresados
*3. Se confirma la transacción y se genera un token de la transacción
*4. Se devuelve la respuesta
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*2.1. El sistema determina si los datos Registrados son válidos o incorrectos. El
sistema revierte la acción y notifica al usuario.
