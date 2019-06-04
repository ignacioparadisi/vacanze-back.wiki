A continuación se presentan los requerimientos funcionales divididos por módulos
## BackOffice
### Módulo 1 : Ingreso al sistema, seguridad, cambio de clave y landing page.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_01_01 | El Sistema Deberá Permitir el Inicio de Sesión tanto del Usuario Cliente como el Usuario Administrador y otros roles. | Alta |
| VA_RF_BO_01_02 | El Sistema Deberá Permitir Recuperar la Contraseña del Usuario a través de una Nueva contraseña generada luego de haberla solicitado y será enviada a su correo. | Alta |
| VA_RF_BO_01_03 | El Usuario podrá tener acceso a las funcionalidades, según sea su rol, por medio de los enlaces establecidos en la Landing Page.| Media |

### Módulo 2 : Gestión de roles y usuarios.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_02_01 | El Sistema Deberá Permitir el Registro de un Usuario Cliente. | Alta |
| VA_RF_BO_02_02 | El Sistema Deberá Permitir Revisar el Perfil de Usuario. | Media |
| VA_RF_BO_02_03 | El Sistema Deberá Permitir Modificar el Perfil de Usuario. | Baja |
| VA_RF_BO_02_04 | El Sistema Deberá Permitir la Creación de Usuarios Empleados. | Alta |
| VA_RF_BO_02_05 | El Sistema Deberá Permitir Revisar el Listado de Usuarios Empleados. | Alta |
| VA_RF_BO_02_06 | El Sistema Deberá Permitir Modificar los Datos del Usuario Empleado. | Media |
| VA_RF_BO_02_07 | El Sistema Deberá Permitir Eliminar un Usuario Empleado. | Media |


### Módulo 5 : Gestión de automóviles por ciudad.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_05_01 | El Sistema Deberá Permitir la Consulta de los Automóviles| Alta |
| VA_RF_BO_05_02 | El Sistema Deberá Permitir Crear un Automovil| Alta |
| VA_RF_BO_05_03 | El Sistema Deberá Permitir Modificar un Automovil| Alta |
| VA_RF_BO_05_04 | El Sistema Deberá Permitir Eliminar un Automovil| Media |


### Módulo 6 : Gestión de hoteles por ciudad.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_06_01 | El Sistema Deberá Permitir el Ver los Hoteles | Alta |
| VA_RF_BO_06_02 | El Sistema Deberá Permitir Crear un Hotel | Alta |
| VA_RF_BO_06_03 | El Sistema Deberá Permitir Modificar un Hotel | Alta |
| VA_RF_BO_06_04 | El Sistema Deberá Permitir Eliminar un Hotel | Media |


### Módulo 7 : Gestión de restaurantes por ciudad.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_07_01 | El Sistema Deberá Permitir Consultar los Restaurantes | Alta |
| VA_RF_BO_07_02 | El Sistema Deberá Permitir Crear un Restaurante | Alta |
| VA_RF_BO_07_03 | El Sistema Deberá Permitir Modificar un Restaurante | Alta |
| VA_RF_BO_07_04 | El Sistema Deberá Permitir Eliminar un Restaurante | Media |


### Módulo 8 : Gestión de cruceros por ciudad.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_08_01 | El Sistema Deberá Permitir el Ver los Barcos| Alta |
| VA_RF_BO_08_02 | El Sistema Deberá Permitir Crear un Barco| Alta |
| VA_RF_BO_08_03 | El Sistema Deberá Permitir Modificar un Barco| Alta |
| VA_RF_BO_08_04 | El Sistema Deberá Permitir Eliminar un Barco| Media |
| VA_RF_BO_08_05 | El Sistema Deberá Permitir el Ver las rutas de un Barco| Alta |
| VA_RF_BO_08_06 | El Sistema Deberá Permitir Crear una o más rutas para un Barco| Alta |
| VA_RF_BO_08_07 | El Sistema Deberá Permitir Eliminar una ruta de un Barco| Media |
| VA_RF_BO_08_08 | El Sistema Deberá Permitir Inhabilitar un Barco | Media |


### Módulo 9 : Gestión de perdida de equipaje.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_BO_09_01 | El Sistema Deberá Permitir Atender algún reclamo de equipaje perdido.| Alta |
| VA_RF_BO_09_02 | El Sistema Deberá Permitir Consultar lista de equipajes perdidos.| Alta |
| VA_RF_BO_09_03 | El Sistema Deberá Permitir Cambiar estatus del caso a “CERRADO” o "ABIERTO"| Alta |
| VA_RF_BO_09_04 | El Sistema Deberá Permitir Cambiar el titulo y la descripción del caso| Media |
| VA_RF_BO_09_05 | El Sistema Deberá Permitir Consultar casos con estado "CERRADO"| Media |
| VA_RF_BO_09_06 | El Sistema Deberá Permitir Consultar casos con estado "ABIERTO"| Media |
| VA_RF_BO_09_07 | El Sistema Deberá Permitir Consultar lista de equipajes perdidos con estado "RECLAMADO", "EXTRAVIADO" y "ENCONTRADO" | Alta |
| VA_RF_BO_09_08 | El Sistema Deberá Permitir Consultar lista de equipajes con el serial del Equipaje | Alta |
| VA_RF_BO_09_09 | El Sistema Deberá Permitir Consultar lista de equipajes con un documento de identidad | Alta |
| VA_RF_BO_09_10 | El Sistema Deberá Permitir Registrar casos de equipajes perdidos solo a los usuarios con el rol "Cliente" | Alta|
| VA_RF_BO_09_11 | El Sistema Deberá Permitir Consultar reclamos hechos por el usuario autenticado | Alta|
| VA_RF_BO_09_12 | El Sistema Deberá Permitir Eliminar algún reclamo | Alta|


## FrontOffice

### Módulo 4 : Gestión de reserva de vuelos.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_FO_04_01 | El Sistema Deberá Permitir buscar vuelos por país, ciudad y fecha | Alta |
| VA_RF_FO_04_02 | El Sistema Deberá Permitir realizar la reserva de un vuelo| Alta |
| VA_RF_FO_04_03 | El Sistema Deberá Permitir consultar las reservas de vuelos realizadas| Alta |
| VA_RF_FO_04_04 | El Sistema Deberá Permitir eliminar las reservas de vuelos realizadas| Alta |

### Módulo 5 : Gestión de reserva de automóviles.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_FO_05_01 | El Sistema Deberá Permitir buscar automóviles por país, ciudad y fecha | Alta |
| VA_RF_FO_05_02 | El Sistema Deberá Permitir realizar la reserva de un automóvil| Alta |
| VA_RF_FO_05_03 | El Sistema Deberá Permitir visualizar las reservas realizadas| Alta |
| VA_RF_FO_05_04 | El Sistema Deberá Permitir editar o eliminar las reservas realizadas| Alta |

### Módulo 6 : Gestión de reserva de habitación de hotel.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_FO_06_01 | El Sistema Deberá Permitir buscar Habitaciones por país, ciudad y fecha | Alta |
| VA_RF_FO_06_02 | El Sistema Deberá Permitir realizar la reserva de una habitación| Alta |
| VA_RF_FO_06_03 | El Sistema Deberá Permitir visualizar las reservas realizadas| Alta |
| VA_RF_FO_06_04 | El Sistema Deberá Permitir editar o eliminar las reservas realizadas| Alta |

### Módulo 7 : Gestión de reserva de restaurantes.
| Identificador | Requerimiento | Prioridad |
| --- | --- | --- |
| VA_RF_FO_07_01 | El Sistema Deberá Permitir buscar restaurantes por país, ciudad y fecha | Alta |
| VA_RF_FO_07_02 | El Sistema Deberá Permitir realizar la reserva de un restaurantes| Alta |
| VA_RF_FO_07_03 | El Sistema Deberá Permitir visualizar las reservas de restaurantes realizadas| Alta |
| VA_RF_FO_07_04 | El Sistema Deberá Permitir editar o eliminar las reservas de restaurantes realizadas| Alta |.
