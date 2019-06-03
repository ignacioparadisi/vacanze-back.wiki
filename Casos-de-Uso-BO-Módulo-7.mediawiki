==='''Módulo 7: Módulo para la gestión de restaurantes por ciudad.'''===

==='''VA_CU_BO_07_01: Registrar Restaurante'''===
{|
!Caso de Uso
|Registrar Restaurante
|-
!Código
|VA_CU_BO_07_01 
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador.
#Se tienen los datos de un nuevo restaurante que se quiere registrar en el sistema.
|-
!Condición Final del Éxito
|Se almacena la información del restaurante en la base de datos y el administrador de restaurantes recibe un mensaje diciendo “Restaurante registrado” incluyendo el código y el nombre del mismo.
|-
!Condición Final de Fallo
|El administrador recibe un mensaje diciendo “Error al registrar restaurante” incluyendo cada error.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona el símbolo de “+”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona el símbolo “+”.
#El sistema presenta un formulario para introducir los datos del restaurante, con dos opciones “Cuardar” y “Cancelar”.
#El administrador llena los campos del formulario.
#El administrador selecciona la opción “Guardar”.
#El sistema valida los datos recibidos y los almacena.
#El sistema presenta un mensaje de "Restaurante Registrado".
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1. El usuario selecciona la opción “Cancelar”.Se termina el caso de uso.<br/>
6.1. Si hay errores el sistema presenta un mensaje por cada error indicando la razón de cada uno.<br/>
6.2. El administrador modifica los campos incorrectos.<br/>
6.3. El sistema se vuelve al paso 5.
|-
|}


==='''VA_CU_BO_07_02: Modificar Restaurante'''===
{|
!Caso de Uso
|Modificar Restaurante
|-
!Código
|VA_CU_BO_07_02 
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador.
#El restaurante cuya información se quiere modificar debe estar registrado en el sistema.
#El administrador debe haber buscado previamente el restaurante en el sistema y estar ubicado en la pantalla del restaurante.
|-
!Condición Final del Éxito
|Se almacenan los cambios en la base de datos y el administrador de restaurante recibe un mensaje diciendo “Restaurante actualizado”.
|-
!Condición Final de Fallo
|El administrador recibe un mensaje diciendo “Error al actualizar restaurante” indicando los campos donde se produjo el error.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona el símbolo "✏️".
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona selecciona el símbolo "✏️".
#El sistema presenta el formulario de modificación con la información almacenada del restaurante con la posibilidad de modificar cada campo y dos opciones “Guardar” y “Cancelar” en forma de botón.
#El administrador presiona el botón “Guardar”.
#El sistema valida los datos obtenidos y los almacena.
#El sistema presenta el mensaje “Restaurante actualizado”.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
3.1 El administrador puede seleccionar la opción “Cancelar”.Se termina el caso de uso.<br/>
5.1 Si hay errores el sistema presenta un mensaje por cada error indicando la razón de cada uno.<br/>
5.2 El administrador modifica los campos incorrectos.<br/>
5.3 El administrador presiona el botón “Guardar”.<br/>
5.3 El sistema se devuelve al paso 4.<br/>
|-
|}


==='''VA_CU_BO_07_06: Consultar Restaurantes'''===
{|
!Caso de Uso
|Consultar Restaurantes
|-
!Código
|VA_CU_BO_07_06 
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador de restaurantes. 
#El restaurante que se desea buscar debe estar registrado en el sistema.
|-
!Condición Final del Éxito
|Se muestra una pantalla con todos los restaurantes registrados en el sistema.
|-
!Condición Final de Fallo
|No se encuentra ningún restaurante en el sistema.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona la opción de “Mostrar”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona la opción “Mostrar”.
#El sistema empieza a mostrar los restaurantes registrados en el sistema.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
|-
|}


==='''VA_CU_BO_07_07: Consultar Restaurantes por País y por Ciudad'''===
{|
!Caso de Uso
|Consultar Restaurantes por País y por Ciudad
|-
!Código
|VA_CU_BO_07_07 
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador de restaurantes. 
#El restaurante que se desea buscar debe estar registrado en el sistema.
|-
!Condición Final del Éxito
|Se muestra una pantalla con todos los restaurantes buscados en el sistema.
|-
!Condición Final de Fallo
|No se encuentra ningún restaurante en el sistema.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona la opción de “Buscar”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona la opción “Buscar”.
#El administrador de restaurantes debe ingresar el nombre del país y de la ciudad.
#El sistema empieza a mostrar los restaurantes que coincidan con el país y la ciudad ingresada.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
|-
|}


==='''VA_CU_BO_07_08: Eliminar Restaurante'''===
{|
!Caso de Uso
|Eliminar Restaurante
|-
!Código
|VA_CU_BO_07_08 
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador.
#Se debe tener al menos un restaurante registrado en el sistema para ser eliminado.
#El restaurante a ser eliminado no puede tener reservaciones.
|-
!Condición Final del Éxito
|Se elimina la información del restaurante en la base de datos y el administrador recibe un mensaje diciendo “Restaurante eliminado”.
|-
!Condición Final de Fallo
|El administrador recibe un mensaje diciendo “Error al eliminar restaurante”, y el restaurante no es eliminado.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona el símbolo “🗑️”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona el símbolo “🗑️”.
#El sistema pide al administrador confirmar la acción.
#El administrador selecciona la opción “Confirmar”.
#El sistema presenta un mensaje de "Restaurante eliminado".
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
2.1. El administrador selecciona la opción “Cancelar”.Se termina el caso de uso.<br/>
3.1. Si ocurre un error eliminando, el sistema presenta un mensaje "Error al eliminar restaurante".<br/>
|-
|}


==='''VA_CU_BO_07_09: Activar Restaurante'''===
{|
!Caso de Uso
|Activar Restaurante
|-
!Código
|VA_CU_BO_07_09
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador.
#Se debe tener al menos un restaurante registrado en el sistema para ser Activado.
|-
!Condición Final del Éxito
|Se modifica la información del restaurante en la base de datos cambiando su estatus a “activo”.
|-
!Condición Final de Fallo
|El administrador recibe un mensaje diciendo “Error al cambiar el estatus del restaurante”, y el hotel no es activado.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona el checkbox para activar el restaurante.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona el checkbox para activar el restaurante.
#El sistema pide al administrador confirmar la acción.
#El administrador selecciona la opción “Confirmar”.
#El sistema presenta un mensaje de cambio de estatus completado.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
2.1. El administrador selecciona la opción “Cancelar”. Se termina el caso de uso.<br/>
3.1. Si ocurre un error eliminando, el sistema presenta un mensaje.<br/>
|-
|}


==='''VA_CU_BO_07_10: Desactivar Restaurante'''===
{|
!Caso de Uso
|Desactivar Restaurante
|-
!Código
|VA_CU_BO_07_10
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#Se debe haber iniciado sesión como administrador.
#Se debe tener al menos un restaurante registrado en el sistema para ser Desactivado.
|-
!Condición Final del Éxito
|Se modifica la información del restaurante en la base de datos cambiando su estatus a “Inactivo”.
|-
!Condición Final de Fallo
|El administrador recibe un mensaje diciendo “Error al cambiar el estatus del restaurante”, y el restaurante no es desactivado.
|-
!Actor Primario
|Administrador.
|-
!Disparador
|El administrador selecciona el checkbox para desactivar el restaurante.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El administrador de restaurantes selecciona el checkbox para desactivar el restaurante.
#El sistema pide al administrador confirmar la acción.
#El administrador selecciona la opción “Confirmar”.
#El sistema presenta un mensaje de cambio de estatus completado.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
2.1. El administrador selecciona la opción “Cancelar”. Se termina el caso de uso.<br/>
3.1. Si ocurre un error eliminando, el sistema presenta un mensaje.<br/>
|-
|}