=='''Modulo 8: Módulo para la gestión de cruceros por ciudad.'''==

==='''VA_CU_BO_08_01: Consultar barcos'''===
{| 
!Caso de uso
|Consultar barcos
|- 
!Código
|VA_CU_BO_08_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario debe estar registrado en el sistema con rol de administrador.
*2. El usuario debe ingresar un correo y una contraseña válidos.
*3. El usuario debe seleccionar la opción para gestionar cruceros.
|-
!Condición Final del Éxito
|El usuario  puede ver la información de los barcos.
|-
!Condición Final de Fallo
|El usuario no pudo ver la información de los barcos.
|-
!Actor Primario
|Administrador del sistema.
|-
!Disparador
|Seleccionar la opción para gestionar cruceros del landing page.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario selecciona la opción para gestionar cruceros.
*2. El sistema le muestra al usuario la tabla con los datos de los barcos.
*3. El Caso de Uso finaliza.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
N/A

|-
|-

|}

==='''VA_CU_BO_08_02: Agregar barco'''===
{| 
!Caso de uso
|Agregar barco
|- 
!Código
|VA_CU_BO_08_02
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario debe estar registrado en el sistema con rol de administrador.
*2. El usuario debe ingresar un correo y una contraseña válidos.
*3. El usuario debe seleccionar la opción para gestionar cruceros.
|-
!Condición Final del Éxito
|El usuario logra agregar un barco al sistema.
|-
!Condición Final de Fallo
|El usuario no logra agregar un barco al sistema.
|-
!Actor Primario
|Administrador del sistema.
|-
!Disparador
|Usuario presiona el botón de "Agregar Cruceros".
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. Usuario presiona el botón de "Agregar Cruceros".
*2. El sistema muestra la ventana con el formulario para agregar barcos.
*3. El usuario llena los datos requeridos en el formulario.
*4. El sistema valida que la información introducida sea coherente.
*5. El usuario presiona el botón de agregar.
*6. El sistema guarda el nuevo barco.
*7. El caso de uso finaliza.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.1. El usuario no introduce información coherente. El sistema notifica los errores al usuario. 
*3.1.1 El usuario corrige los datos.
*3.1.2 El sistema habilita el botón de agregar. El caso de uso finaliza.
*5.1 El usuario presiona el botón regresar.
*5.1.1 El sistema devuelve al usuario a la vista con la tabla de barcos. El caso de uso finaliza.

|-
|-

|}

==='''VA_CU_BO_08_03: Inhabilitar barco'''===
{| 
!Caso de uso
|Inhabilitar barco
|- 
!Código
|VA_CU_BO_08_03
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario debe estar registrado en el sistema con rol de administrador.
*2. El usuario debe ingresar un correo y una contraseña válidos.
*3. El usuario debe seleccionar la opción para gestionar cruceros.
|-
!Condición Final del Éxito
|El usuario logra inhabilitar un barco.
|-
!Condición Final de Fallo
|El usuario no logra inhabilitar un barco.
|-
!Actor Primario
|Administrador del sistema.
|-
!Disparador
|Usuario presiona el checkbox de status.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. Usuario presiona el checkbox de status.
*2. El sistema muestra una ventana de confirmación.
*3. El usuario presiona el botón confirmar.
*4. El sistema cambia el status del barco a inactivo o activo según sea el caso.
*5. El sistema muestra al usuario la tabla de barcos con la información actualizada.
*6. El caso de uso finaliza.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.1. El usuario presiona el botón de cancelar. 
*3.1.1 El sistema muestra al usuario la tabla sin realizar ningún cambio. El caso de uso finaliza.

|-
|-

|}


