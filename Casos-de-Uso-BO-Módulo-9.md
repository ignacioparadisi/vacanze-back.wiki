=='''Modulo 9: Módulo para la gestión de Reclamos de perdidas de equipaje.'''==
{| 
!Caso de uso
|Agregar un reclamo
|- 
!Código
|Va_CU_BO_09_01
|- 

|INFORMACION CARACTERISTICA| 
|recondiciones: el usuario debe tener un equipaje extraviado| 
|Condición final de éxito: Hacer el reclamo de su equipaje extraviado| 
|Condición final de fallo: No reclama su equipaje perdido |
|Actor primario: Cliente |
|Disparador: se selecciona crear reclamo |
--------------------------------------------------- 
ESCENARIO DE PRINCIPAL DE EXITO 
1: El usuario consulta su equipaje perdido por su documento de identidad o por el serial del equipaje
2: Introduce el serial del equipaje, título y descripción del reclamo
3: El sistema valida los datos y le responde con error si tiene un campo mal
4: El sistema le envía al servicio web los datos
5:El sistema procesara la respuesta del servicio web y mostrara un mensaje al usuario
------------------------------------------ 
EXTENSIONES 
1: el equipaje no existe
1.2 el caso de uso termina


































Caso de uso: Va_CU_BO_09_02-Eliminar Reclamo 
---------------------------------------------------- 
INFORMACION CARACTERISTICA 
Precondiciones: el usuario tiene un reclamo 
Condición final de éxito: Eliminar el reclamo
Condición final de fallo: No reclama su equipaje perdido 
Actor primario: Cliente, Reclamo y Administrador 
Disparador: se selecciona el reclamo y se marca eliminar
--------------------------------------------------- 
ESCENARIO DE PRINCIPAL DE EXITO 
1: El usuario selecciona un reclamo
2: El usuario selecciona eliminar reclamo
3: El usuario Confirma la eliminación del reclamo
4: El sistema le envía al servicio web los datos
5:El sistema procesara la respuesta del servicio web y mostrara un mensaje al usuario

------------------------------------------ 
EXTENSIONES 
1: El usuario cancela la eliminación del reclamo
1.1	el caso de uso termina
2: El usuario no envía los datos
2.2 El caso de uso termina
a

