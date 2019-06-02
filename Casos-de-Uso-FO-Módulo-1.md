### Caso de Uso: Ingresar al Sistema
#### Código: CU_M1_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**
* > 1.1.1. Usuario se encuentra registrado en el sistema.
* > 1.1.2 Nombre de usuario y Contraseña son correctas.

**1.2. Condición final de éxito:**
> El usuario ingresó al sistema.
  
**1.3. Condición final de fallo:**
> El usuario no pudo ingresar al sistema.

**1.4. Actor primario:**
> Usuario del sistema.

**1.5. Disparador:**
> Entrar a la página Vacanze.

#### 2. Escenario principal de éxito
* > 2.2. El sistema muestra la ventana que contiene el formulario de inicio de sesión.
* > 2.3. El usuario coloca su nombre de usuario o correo y su contraseña de acceso al sistema, luego presiona botón "Iniciar sesión".
* > 2.4. El sistema valida que la información suministrada por el usuario sea correcta. y lo envía a la landing page del sistema.
* > El Caso de Uso finaliza.
#### 3. Extensiones
* > 2.3.1. El usuario presionó botón "Atrás". El caso de uso termina.
* > 2.4.1. El usuario introducido no existe.
* > 2.4.1.1 Se muestra mensaje de error y se retorna al paso 2.3.
* > 2.4.2. La contraseña introducida no es correcta.
* > 2.4.2.1 Se muestra mensaje de error y se retorna al paso 2.3
#### 4. Sub-variaciones
#### 5. Planificación
***
### Caso de Uso: Recuperar Contraseña
#### Código: CU_M1_02
#### 1. Información Característica

**1.1. Pre-condiciones:**
* > 1.1.1. Usuario registrado en el sistema

**1.2. Condición final de éxito:**
> El usuario cambia la contraseña y recupera la cuenta.
  
**1.3. Condición final de fallo:**
* > El usuario no pudo cambiar la contraseña.

**1.4. Actor primario:**
* > Usuario del sistema.

**1.5. Disparador:**
* > Usuario presiona el enlace Olvidó su contraseña

#### 2. Escenario principal de éxito
* > 2.1. Usuario presiona el enlace Olvidó su contraseña.
* > 2.2. El sistema muestra la ventana para recuperar contraseña..
* > 2.3. El usuario introduce el correo electrónico con el cual se registró y al que se le va a enviar el correo de recuperación de contraseña y presiona la opción Aceptar.
* > 2.4. El sistema valida que la información introducida sea la correcta.
* > 2.5. El usuario presiona en el enlace Recuperar Contraseña que se encuentra dentro del correo electrónico.
* > 2.6. El sistema muestra la ventana de Reinicio de Contraseña.
* > 2.7. El usuario ingresa la nueva contraseña y presiona aceptar.
* > 2.8. El sistema guarda la nueva contraseña
El caso de uso finaliza.
#### 3. Extensiones
* > 2.3.1. El usuario presiona el botón Cancelar. El caso de uso finaliza.
* > 2.4.1. La sintaxis del correo es incorrecta. Se muestra un mensaje de error y regresa al 2.3.
* > 2.4.1.1 Se muestra mensaje de error y se retorna al paso 2.3.
* > 2.4.2. El correo ingresado no existe en la base de datos.
* > 2.4.2.1. Se muestra un mensaje de error y regresa al paso 2.3.
* > 2.7.1. El usuario presiona el botón Cancelar. El caso de uso termina.
#### 4. Sub-variaciones
#### 5. Planificación
***