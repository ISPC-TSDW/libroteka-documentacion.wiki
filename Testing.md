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


https://github.com/user-attachments/assets/3e17bd94-21c7-419f-9007-3040eb815be8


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


## ✅ Test Case: Búsqueda de Libros

| Campo              | Descripción                                                                  |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-003                                                                 |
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


## ✅ Test Case: Agregar Libro al Carrito

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-004                                                                 |
| **Módulo**         | Carrito de Compras                                                           |
| **Título**         | Verificar que se puede agregar un libro al carrito                           |
| **Precondiciones** | Estar logueado y navegando el catálogo                                       |
| **Pasos**          | 1. Buscar un libro<br>2. Hacer clic en "Agregar al carrito"<br>3. Verificar actualización del ícono o lista del carrito |
| **Datos de entrada** | `libro: Cien años de soledad`                                                         |
| **Resultado esperado** | El carrito muestra el libro agregado correctamente                       |
| **Resultado real** | ✅ Libro agregado y visible en el carrito (30/05/2025)                       |
| **Automatizado**   | Sí (Selenium)                                                                |
| **Notas**          | Se validó que el contador del carrito se incrementa                          |


### 🖼️ Evidencias


https://github.com/user-attachments/assets/f6956982-d8ae-43be-bba7-747e803c1be0


### Plantilla Test
https://docs.google.com/spreadsheets/d/1E4G3OJ_RB6PVW6svrJ6zW0_-0nRF44vCstItStSlack/edit?gid=304325#gid=304325

---

## Test Cases para App Móvil

📱 Appium: para automatizar pruebas en la aplicación móvil, incluyendo registro, login, navegación entre pantallas y redirección hacia la versión web.


## ✅ Test Case: Registro de Usuario App Móvil

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-005                                                                 |
| **Módulo**         | Registro                                                                     |
| **Título**         | Verificar que un nuevo usuario pueda registrarse correctamente.              |
| **Precondiciones** | La app debe estar instalada.                      |
| **Pasos**          | 1. Abrir la aplicación.<br>2. Tocar el botón "Registrarse".<br>3. Ingresar nombre, apellido, dni, email y contraseña.<br>4. Confirmar el registro.<br>5. Verificar redirección a la pantalla principal.                         |
| **Datos de entrada** | Nombre: Juan<br>Apellido: Pérez<br>Dni: 32587498<br>Email: juanperez@gmail.com<br>Contraseña: Juanperez12*                                             |
| **Resultado esperado** | El usuario debe registrarse correctamente.                               |
| **Resultado real** | ✅ Registro exitoso - 2025-05-29                                             |
| **Automatizado**   | Sí (Appium)                                                                   |
| **Notas**          | Tiempo de respuesta aceptable. Validación de campos correcta.                 |


### 🖼️ Evidencia


https://drive.google.com/file/d/1TRofUsyF3qkcrzwqs9u9rbZ-PJumi1mr/view?usp=sharing


---


## ✅ Test Case: Inicio de Sesión App Móvil

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-006                                                                 |
| **Módulo**         | Login                                                                        |
| **Título**         | Validar que un usuario existente pueda iniciar sesión correctamente.         |
| **Precondiciones** | El usuario debe estar registrado previamente.                                |
| **Pasos**          | 1. Abrir la aplicación.<br>2. Ingresar email y contraseña válidos.<br>3. Tocar el botón "Iniciar sesión".                                                           |
| **Datos de entrada** | Email: juanperez@gmail.com<br>Contraseña: Juanperez12*                     |
| **Resultado esperado** | El usuario accede correctamente a su cuenta.                             |
| **Resultado real** | ✅ Inicio de sesión exitoso - 2025-05-29                                     |
| **Automatizado**   | Sí (Appium)                                                                  |
| **Notas**          | Tiempo de carga óptimo. Interfaz clara.                                      |


### 🖼️ Evidencia


https://github.com/user-attachments/assets/6e7d61a2-ab66-4f5c-8e6c-bf39f607d15e


--- 


## ✅ Test Case: Navegación entre pantallas

| Campo              | Descripción                                                                 |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-007                                                                 |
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


https://drive.google.com/file/d/1ZqVCVTNL-oX2zfzN0k7kP4B_k3IIo_UV/view?usp=sharing


---


## ✅ Test Case: Redirección a la web

| Campo              | Descripción                                                                  |
|--------------------|------------------------------------------------------------------------------|
| **ID**             | TC-FRONT-008                                                                 |
| **Módulo**         | Funcionalidad externa                                                        |
| **Título**         | Validar que el botón 'Comprar en la web' abre correctamente el navegador.    |
| **Precondiciones** | El usuario debe haber iniciado sesión.                                       |
| **Pasos**          | 1. Ir a la sección con el botón.<br>2. Tocar 'Comprar en la web'.<br>3. Verificar apertura del navegador.                                                           |
| **Datos de entrada** | No aplica                                                                  |
| **Resultado esperado** | El navegador se abre con la URL correcta.                                |
| **Resultado real** | ✅ Navegador redirige correctamente - 2025-05-31                             |
| **Automatizado**   | Sí (Appium)                                                                  |
| **Notas**          | Redirección a https://libroteka-frontend-prod.onrender.com/ funcionando correctamente. |


### 🖼️ Evidencia

Acá va foto o video.

---


### Plantilla Test
https://docs.google.com/spreadsheets/d/1pCihOjuuj-CeD9F9Iq77gSBAsr20_oAm79wgkbieTzA/edit?gid=1938825122#gid=1938825122