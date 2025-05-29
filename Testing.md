# 🧪 Casos de Prueba (Test Cases)
En esta sección se documentan los casos de prueba funcionales desarrollados para validar el correcto funcionamiento de la aplicación Libroteka, tanto en su versión web como móvil.

Con el objetivo de garantizar una experiencia fluida y libre de errores para los usuarios, se están implementando pruebas automatizadas utilizando las siguientes herramientas:

🖥️ Selenium: para realizar pruebas funcionales en la versión web, validando interacciones como registro, login y búsqueda de libros.



## ✅ Test Case: Login Exitoso

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-001                                                                |
| **Módulo**         | Autenticación                                                               |
| **Título**         | Verificar que el usuario puede iniciar sesión correctamente                 |
| **Precondiciones** | El usuario debe estar registrado en el sistema                              |
| **Pasos**          | 1. Navegar a la página de login<br>2. Ingresar email y contraseña válidos<br>3. Hacer clic en "ACCEDER"     |
| **Datos de entrada** | `email: admin1@admin.com`<br>`contraseña: Superusuario12!`               |
| **Resultado esperado** | El sistema redirige al usuario al dashboard con sesión iniciada         |
| **Resultado real** | ✅ Como se esperaba (última ejecución: 07/05/2025)                         |
| **Automatizado**   | Sí (Selenium)                                                               |
| **Notas**          | -                                                                           |


### 🖼️ Evidencias


https://github.com/user-attachments/assets/4cb46876-c218-4ce0-9d5c-de33f53c9f40


---


## ❌ Test Case: Registro de Usuario Fallido

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-002                                                                |
| **Módulo**         | Registro de Usuario Fallido                                                 |
| **Título**         | Verificar que un nuevo usuario puede registrarse correctamente              |
| **Precondiciones** | No estar logueado. No usar un correo ya registrado                          |
| **Pasos**          | 1. Navegar a la página de registro<br>2. Completar el formulario con datos válidos<br>3. Hacer clic en "Registrarse"     |
| **Datos de entrada** | `nombre: Ana`, `apellido: Torres`, `email: ana@gmail.com`, `contraseña: Anatorres26!`               |
| **Resultado esperado** | Mensaje de error para que el usuario revise los datos ingresados.        |
| **Resultado real** | ✅ Como se esperaba (última ejecución: 07/05/2025)                          |
| **Automatizado**   | Sí (Selenium)                                                               |
| **Notas**          | -                                                                           |


### 🖼️ Evidencias


https://github.com/user-attachments/assets/63e78675-6d27-4127-bb2b-3c0dbe62af0b



---


## ✅ Test Case: Envío Exitoso Formulario de Contacto

| Campo              | Descripción                                                                  |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-003                                                                 |
| **Módulo**         | Formulario de Contacto                                                       |
| **Título**         | Verificar que el formulario de contacto puede enviarse con datos válidos     |
| **Precondiciones** | Estar en la sección "Contacto"                                               |
| **Pasos**          | 1. Completar el formulario con nombre, correo y mensaje<br>2. Enviar<br>3. Confirmar mensaje de éxito |
| **Datos de entrada** | `nombre: Juan`, `email: juan@gmail.com`, `mensaje: Consulta por libros de ciencia` |
| **Resultado esperado** | Aparece mensaje: "Tu consulta fue enviada con éxito"                     |
| **Resultado real** | ✅ Mensaje de confirmación mostrado (07/05/2025)                             |
| **Automatizado**   | Sí (Selenium)                                                                |
| **Notas**          | Se valida mensaje de respuesta positiva tras el submit                       |


### 🖼️ Evidencias


https://github.com/user-attachments/assets/5a4c7c73-995b-4e94-abae-4eb9e2d9d29b


---


## ✅ Test Case: Búsqueda de Libros

| Campo              | Descripción                                                                  |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-004                                                                 |
| **Módulo**         | Buscador de Libros                                                           |
| **Título**         | Verificar que se pueden buscar libros por título o autor                     |
| **Precondiciones** | Estar en la página principal o en la barra de búsqueda                       |
| **Pasos**          | 1. Escribir "Cien años de soledad" en la barra de búsqueda<br>2. Hacer clic en buscar o presionar Enter |
| **Datos de entrada** | `texto de búsqueda: Cien años de soledad`                                  |
| **Resultado esperado** | Se muestra el libro buscado                                              |
| **Resultado real** | ✅ Resultados relevantes mostrados (08/05/2025)                              |
| **Automatizado**   | Sí (Selenium)                                                                |
| **Notas**          | Asegurarse de validar casos sin resultados también                           |


### 🖼️ Evidencias


https://github.com/user-attachments/assets/57ced92d-3e86-4525-b82f-563e032d9876


---


## ❌ Test Case: Búsqueda sin Resultados

| Campo              | Descripción                                                                  |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-005                                                                 |
| **Módulo**         | Buscador de Libros                                                           |
| **Título**         | Verificar comportamiento cuando no hay libros que coincidan                  |
| **Precondiciones** | Usuario en la página principal                                               |
| **Pasos**          | 1. Ingresar un libro inventado<br>2. Presionar buscar                        |
| **Datos de entrada** | `texto: LibroInexistente1234`                                              |
| **Resultado esperado** | Mensaje "No se encontraron resultados"                                   |
| **Resultado real** | ✅ Mensaje correctamente mostrado (09/05/2025)                               |
| **Automatizado**   | Sí (Selenium)                                                                |
| **Notas**          | -              |


### 🖼️ Evidencias


Acá va foto o video.


---


## ✅ Test Case: Agregar Libro al Carrito

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-006                                                                 |
| **Módulo**         | Carrito de Compras                                                           |
| **Título**         | Verificar que se puede agregar un libro al carrito desde el catálogo         |
| **Precondiciones** | Estar logueado y navegando el catálogo                                       |
| **Pasos**          | 1. Buscar un libro<br>2. Hacer clic en "Agregar al carrito"<br>3. Verificar actualización del ícono o lista del carrito |
| **Datos de entrada** | `libro: El Hobbit`                                              |
| **Resultado esperado** | El carrito muestra el libro agregado correctamente                       |
| **Resultado real** | ✅ Libro agregado y visible en el carrito (30/05/2025)                       |
| **Automatizado**   | Sí (Selenium)                                                                |
| **Notas**          | Se validó que el contador del carrito se incrementa                          |


### 🖼️ Evidencias

Acá va foto o video.


https://docs.google.com/spreadsheets/d/1E4G3OJ_RB6PVW6svrJ6zW0_-0nRF44vCstItStSlack/edit?gid=304325#gid=304325
---

## Test Cases para App Móvil

📱 Appium: para automatizar pruebas en la aplicación móvil, incluyendo registro, login, navegación entre pantallas, redirección hacia la versión web y validar el correcto funcionamiento del botón "Comprar en la web".


## ✅ Test Case: Registro de Usuario App Móvil

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-007                                                                 |
| **Módulo**         | Registro                                                                     |
| **Título**         | Verificar que un nuevo usuario pueda registrarse correctamente.              |
| **Precondiciones** | La app debe estar instalada y en la pantalla de inicio.                      |
| **Pasos**          | 1. Abrir la aplicación.<br>2. Tocar el botón "Registrarse".<br>3. Ingresar nombre, apellido, dni, email y contraseña.<br>4. Confirmar el registro.<br>5. Verificar redirección a la pantalla principal.                         |
| **Datos de entrada** | Nombre: Juan<br>Apellido: Pérez<br>Dni: 32587498<br>Email: juanperez@gmail.com<br>Contraseña: Juanperez12*                                             |
| **Resultado esperado** | El usuario debe registrarse correctamente.                               |
| **Resultado real** | ✅ Registro exitoso - 2025-05-29                                             |
| **Automatizado**   | Sí (Appium)                                                                   |
| **Notas**          | Tiempo de respuesta aceptable. Validación de campos correcta.                 |


### 🖼️ Evidencia

Acá va foto o video.


---


## ✅ Test Case: Inicio de Sesión App Móvil

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-008                                                                 |
| **Módulo**         | Login                                                                        |
| **Título**         | Validar que un usuario existente pueda iniciar sesión correctamente.         |
| **Precondiciones** | El usuario debe estar registrado previamente.                                |
| **Pasos**          | 1. Abrir la aplicación.<br>2. Ingresar email y contraseña válidos.<br>3. Tocar el botón "Iniciar sesión".                                                           |
| **Datos de entrada** | Email: juanperez@gmail.com<br>Contraseña: Juanperez12*                  |
| **Resultado esperado** | El usuario accede correctamente a su cuenta.                             |
| **Resultado real** | ✅ Inicio de sesión exitoso - 2025-05-29                                     |
| **Automatizado**   | Sí (Appium)                                                                  |
| **Notas**          | Tiempo de carga óptimo. Interfaz clara.                                      |


### 🖼️ Evidencia

Acá va foto o video.

---


## ✅ Test Case: Edición de Perfil

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-009                                                                 |
| **Módulo**         | Perfil de Usuario                                                            |
| **Título**         | Verificar que el usuario pueda editar correctamente su información de contacto. |
| **Precondiciones** | El usuario debe haber iniciado sesión.                                       |
| **Pasos**          | 1. Ir a la sección de perfil.<br>2. Modificar el número de teléfono.<br>3. Guardar cambios.  |
| **Datos de entrada** | Ubicación: Rosario<br>Contacto: +5493411234567                             |
| **Resultado esperado** | Los cambios deben guardarse correctamente y mantenerse al volver a abrir el perfil.      |
| **Resultado real** | ✅ Edición guardada y persistente - 2025-05-30                               |
| **Automatizado**   | Sí (Appium)                                                                  |
| **Notas**          | Los datos se mantienen después de cerrar y reabrir sesión.                   |


### 🖼️ Evidencia

Acá va foto o video.

---


## ✅ Test Case: Navegación entre pantallas

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-010                                                                 |
| **Módulo**         | Interfaz de usuario                                                          |
| **Título**         | Validar que la navegación entre pantallas funciona correctamente.            |
| **Precondiciones** | El usuario debe haber iniciado sesión.                                       |
| **Pasos**          | 1. Iniciar sesión.<br>2. Navegar por Inicio, Catálogo, Perfil.<br>3. Regresar a pantalla principal.                                                           |
| **Datos de entrada** | No aplica                                                                   |
| **Resultado esperado** | Todas las pantallas deben abrirse correctamente y mostrar su contenido.   |
| **Resultado real** | ✅ Navegación fluida - 2025-05-30                                             |
| **Automatizado**   | Sí (Appium)                                                                   |
| **Notas**          | Sin errores ni cierres inesperados. Buen tiempo de carga.                     |


### 🖼️ Evidencia

Acá va foto o video.

---


## ✅ Test Case: Redirección a la web

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-011                                                                                      |
| **Módulo**         | Funcionalidad externa                                                                             |
| **Título**         | Validar que el botón 'Comprar en la web' abre correctamente el navegador.                         |
| **Precondiciones** | El usuario debe haber iniciado sesión.                                                               |
| **Pasos**          | 1. Ir a la sección con el botón.<br>2. Tocar 'Comprar en la web'.<br>3. Verificar apertura del navegador.                                                           |
| **Datos de entrada** | No aplica                                                                                       |
| **Resultado esperado** | El navegador se abre con la URL correcta.                                                     |
| **Resultado real** | ✅ Navegador redirige correctamente - 2025-05-31                                                  |
| **Automatizado**   | Sí (Appium)                                                                                       |
| **Notas**          | Redirección a https://libroteka-frontend-prod.onrender.com/ funcionando correctamente.            |


### 🖼️ Evidencia

Acá va foto o video.

---


