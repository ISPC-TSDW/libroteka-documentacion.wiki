# US01 -  Vista de Administrador para CRUD de Libros
**Como** administrador **quiero** poder cargar, editar y eliminar los libros disponibles **para** mantener actualizado el catálogo. 

## Criterios de aceptación:
* El administrador puede loguearse como tal en otra ruta de la web.
* El administrador puede visualizar la lista de libros cargados, y editarlos y/o eliminarlos.

Prioridad: ALTA

# US02 - Visualización de órdenes de compra (Móvil)
**Como** usuario de la aplicación móvil **quiero** acceder a mis órdenes de compra desde la app **para** hacer un seguimiento de forma más rápida.

## Criterios de aceptación:
* El botón “Mis Órdenes” debe estar visible en la vista de “Mi Perfil”.
* Al presionar el botón, el usuario debe ser dirigido a la vista de sus órdenes, donde puede visualizar los detalles.

Prioridad: ALTA

# US03 - Autenticación con JWT (Web)
**Como** usuario **quiero** poder autenticarme con JWT **para** acceder a mi cuenta de manera segura.

## Criterios de aceptación:
* El usuario recibe un JWT al loguearse, que agrega una capa extra de seguridad al navegar por el sitio.

Prioridad: ALTA

# US04 - Redirección desde la app móvil a la web para comprar libros
**Como** usuario de la aplicación móvil **quiero** acceder a un botón o enlace que me dirija o redireccione a la plataforma web, **para** poder completar la compra del o de los libros seleccionados desde el carrito de compras.

## Criterios de aceptación:
* El botón debe estar visible en la vista de detalle del libro.
* Al presionar el botón, el usuario debe ser dirigido a la página de compra en la web.
* El botón debe mostrar un texto claro, como "Comprar en la web", y tener un diseño acorde a la interfaz de la app.

Prioridad: ALTA

# US05 - Test funcional automatizado con Selenium para la versión web
**Como** miembro del equipo de QA, **quiero** ejecutar casos de prueba automatizados con Selenium en la versión web. **Para** validar el correcto funcionamiento de funcionalidades críticas como login, búsqueda y compras

## Criterios de aceptación:
* Los test deben automatizar escenarios clave como login, búsqueda de libros y proceso de compra.
* Las pruebas deben ejecutarse en distintos navegadores (Chrome, Firefox).
* Deben generar un reporte con los resultados de cada caso de prueba (pasó/falló).
* Las pruebas deben poder ejecutarse con un solo comando o script.
* El entorno de pruebas debe utilizar datos simulados sin afectar la base de datos real.

Prioridad: MEDIA

# US06 - Test funcional automatizado con Appium para la aplicación móvil
**Como** miembro del equipo de QA, **quiero** implementar pruebas funcionales con Appium en la app móvil, **para** asegurarse de que las pantallas y funcionalidades principales se comporten correctamente en dispositivos Android

## Criterios de aceptación:
* Las pruebas deben validar flujos como el login, navegación entre pantallas y redirección a la web.
* Las pruebas deben ejecutarse en emuladores y/o dispositivos reales con Android.
* Deben generarse logs detallados por cada test ejecutado.
* Las pruebas deben validar el correcto funcionamiento del botón "Comprar en la web".
* Se debe verificar que no haya errores de carga o de interacción en la interfaz.

Prioridad: MEDIA

# US07 - Mostrar y ocultar la contraseña en el formulario de login
**Como** usuario de la aplicación **quiero** poder mostrar u ocultar la contraseña que estoy escribiendo en el campo de login, **para** evitar errores al ingresar la contraseña y asegurarse de que es la correcta.

## Criterios de aceptación:
* El campo de contraseña debe incluir un icono o botón para alternar entre mostrar y ocultar la contraseña.
* Por defecto, la contraseña debe estar oculta.
* Al presionar el icono, la contraseña debe hacerse visible y luego volver a ocultarse si se vuelve a presionar.
* La funcionalidad debe estar disponible tanto en la versión web como en la app móvil.
* El cambio de visibilidad no debe afectar la seguridad ni alterar el valor ingresado.

Prioridad: BAJA
