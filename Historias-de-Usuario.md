# US01 - Integración con Mercado Pago u otro medio de pago electrónico (Sandbox)
**Como** usuario registrado **quiero** realizar pagos mediante Mercado Pago u otro medio de pago electrónico, en entorno sandbox. **Para** simular y verificar el proceso de compra de libros. 

## Criterios de aceptación:
* El sistema debe integrarse con la API de Mercado Pago utilizando credenciales de prueba (sandbox).
* El botón de pago debe redirigir correctamente al flujo de pago de Mercado Pago.
* Al finalizar el pago, debe mostrarse un mensaje indicando si la transacción fue aprobada, pendiente o rechazada.

La información de la transacción debe ser registrada para fines de prueba (por ejemplo, ID de operación, estado del pago).
Prioridad: ALTA

# US02 - Redirección desde la app móvil a la web para comprar libros
**Como** usuario de la aplicación móvil **quiero** acceder a un botón o enlace que me dirija o redireccione a la plataforma web, **para** poder completar la compra del o de los libros seleccionados desde el carrito de compras.

## Criterios de aceptación:
* El botón debe estar visible en la vista de detalle del libro.
* Al presionar el botón, el usuario debe ser dirigido a la página de compra en la web.

El botón debe mostrar un texto claro, como "Comprar en la web", y tener un diseño acorde a la interfaz de la app.
Prioridad: ALTA

# US03 - Test funcional automatizado con Selenium para la versión web
**Como** miembro del equipo de QA, **quiero** ejecutar casos de prueba automatizados con Selenium en la versión web. **Para** validar el correcto funcionamiento de funcionalidades críticas como login, búsqueda y compras

## Criterios de aceptación:
* Los test deben automatizar escenarios clave como login, búsqueda de libros y proceso de compra.
* Las pruebas deben ejecutarse en distintos navegadores (Chrome, Firefox).
* Deben generar un reporte con los resultados de cada caso de prueba (pasó/falló).
* Las pruebas deben poder ejecutarse con un solo comando o script.


El entorno de pruebas debe utilizar datos simulados sin afectar la base de datos real.
Prioridad: ALTA

# US04 - Test funcional automatizado con Appium para la aplicación móvil
**Como** miembro del equipo de QA, **quiero** implementar pruebas funcionales con Appium en la app móvil, **para** asegurarse de que las pantallas y funcionalidades principales se comporten correctamente en dispositivos Android

## Criterios de aceptación:
* Las pruebas deben validar flujos como el login, navegación entre pantallas y redirección a la web.
* Las pruebas deben ejecutarse en emuladores y/o dispositivos reales con Android.
* Deben generarse logs detallados por cada test ejecutado.
* Las pruebas deben validar el correcto funcionamiento del botón "Comprar en la web".


Se debe verificar que no haya errores de carga o de interacción en la interfaz.
Prioridad: ALTA

# US05 - Mostrar y ocultar la contraseña en el formulario de login
**Como** usuario de la aplicación **quiero** poder mostrar u ocultar la contraseña que estoy escribiendo en el campo de login, **para** evitar errores al ingresar la contraseña y asegurarse de que es la correcta.

## Criterios de aceptación:
* El campo de contraseña debe incluir un icono o botón para alternar entre mostrar y ocultar la contraseña.
* Por defecto, la contraseña debe estar oculta.
* Al presionar el icono, la contraseña debe hacerse visible y luego volver a ocultarse si se vuelve a presionar.
* La funcionalidad debe estar disponible tanto en la versión web como en la app móvil.


El cambio de visibilidad no debe afectar la seguridad ni alterar el valor ingresado.
Prioridad: ALTA
