# SPRINT 0

## Scrum Planning - Inicio 11/04/2025 - Cierre 22/04/2025 🗓️
Requerimientos del Sprint 0: Se reorganizó el grupo y se definieron las mejoras a implementar en los proyectos Web y Móvil. Además, se creó el Product Backlog con las User Stories correspondientes y un nuevo repositorio destinado a la documentación general del proyecto.


## Daily 11/04 📝
* Se realizó una reunión para repasar el estado de ambos proyectos (Web y Móvil) y debatir sobre las posibles mejoras a implementar.


## Daily 14/04 📝
* Se creó un nuevo repositorio destinado a la documentación del proyecto Web y Móvil.
* Se discutieron las posibles Historias de Usuario a definir como issues en el repositorio.

## Daily 17/04 📝
* Se crean las distintas páginas en la wiki y se carga la respectiva información.
* Comienzo del Formulario IEEE830.

## Daily 19/04 📝
* Rediseño y actualización de la pagina web.
* Modificación del Formulario IEEE830.

## Daily 20/04 📝
* Instalación de Docker para Back.
* Agregación de Información en el Formulario IEEE830.
* Se cargaron las tareas en el tablero del proyecto.

## Review
* No realizamos review ya que no hubo desarrollo.

## [Retrospective](https://miro.com/welcomeonboard/TitFSXRmZXhrWEw5UE9FdDBjaEdha0w2S3VxNE8rejhMNXB5b1p2Y3VkcFdTaUNOUzI3a3duTzZ3NDF3bUs3YkRuQWdoNSt2TGxyamVzOUxsOFQySHdsVTJxWjNjK3VKdXlEWUE4eDFnZHNVbVIxT21TaExoVndkcmh3WGRiZC9Bd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=216777143202)


# SPRINT 1

## Scrum Planning - Inicio 23/04/2025 - Cierre 14/05/2025 🗓️
Requerimientos del Sprint 1: Durante este sprint nos enfocamos en el desarrollo de la aplicación web SPA de Libroteka, atendiendo a las consignas planteadas en el módulo de Programador Web, y priorizando la implementación de mejoras clave tanto en frontend como en backend. Se trabajó sobre las siguientes funcionalidades y requerimientos:

## Frontend
* Construcción de SPA (Single Page Application): Se produjo una aplicación web basada en la maqueta planteada en el módulo FullStack.
* Sistema de Rutas: Se implementó navegación por rutas utilizando Angular Router, incluyendo rutas protegidas para usuarios autenticados.
* Formularios Reactivos: Login y registro con validaciones personalizadas (inputs de tipo adecuado, mensajes de error, uso de min/max length).
* Data Binding y Servicios: Se estableció la vinculación de datos entre los archivos .component.ts y .component.html. Además, se crearon servicios para el consumo de datos desde el backend, tanto para usuarios como productos y carrito.
* Carrito de Compras: Se integró funcionalidad en el dashboard del usuario autenticado para agregar productos al carrito.

## Backend
* Modelo de Datos Actualizado: Se actualizó el DER, modelo relacional y script de la base de datos.
* Creación de API REST: Endpoints para login y registro de usuarios con autenticación mediante JWT, endpoints para la gestión del carrito de compras y para manipular productos: alta, baja, modificación, lectura y listado.

## Daily 25/4 📝:
* Se debatió sobre las mejoras o actualizaciones del website, nuevo formato mockup.
* Se debatió sobre nuevas funcionalidades del website

## Daily 27/4 📝:
* Se dialogó como realizar los testeos del website

## Daily 30/4 📝:
* Se terminó de instalar y configurar Docker en las CPU faltantes de los integrantes del equipo.

## Daily 04/5 📝:
* Se habló de ir armando el APK android.
* Se actualiza la url de api en front.

## Daily 07/5 📝:
* Se comienza con los test funcionales en la web.

## Daily 09/5 📝:
* Se vieron los puntos faltantes.
* Se subieron test de login y registro.

## Daily 11/5 📝:
* Se arma el APK android.
* Se suben los test restantes.

## Daily 13/5 📝:
* Se agregan los siguientes diagramas a la wiki: Diagrama Caso de Uso, Diagrama de Clases, Diagrama Entidad Relación, Diagrama ER y Script de la BBDD

## Review

## [Retrospective](https://miro.com/welcomeonboard/Z0w3dzN2SlpQN1ovTE5rTVAycFBQUjNTdFpUWmpRT3pRckxIcWxnQjF1MEk1dnhRcWU4aW45QVhwQ1B3UjNuL1daZHBCTkx5dkNHa3lnRjkybGNQT3dsVTJxWjNjK3VKdXlEWUE4eDFnZHQrejkrTU9hdkJpMHV4clZ1NlJpSmdNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=964355798100)

# SPRINT 2

## Scrum Planning - Inicio 15/05/2025 - Cierre 04/06/2025 🗓️
Requerimientos del Sprint 2: Durante este sprint, el enfoque principal se centró en avanzar con la aplicación móvil del proyecto Libroteka, según los requerimientos establecidos en el módulo de Programador de Aplicaciones Móviles. Se priorizaron mejoras clave relacionadas con la funcionalidad, seguridad, testing y experiencia de usuario.
* Pantalla de Activity inicial: presentación con login, y navegabilidad entre todas las activitys.
* CRUD funcional con persistencia de datos.
* Revisar enunciado del Módulo de Programador de Aplicaciones Móviles.
* Agregar un botón para que lo redireccione a la aplicación web/Web institucional.
* Realizar al menos tres casos de Testing para la aplicación Web y otros 3 para la App Móvil.
* Especificar en la sección de la Wiki, en algún punto la seguridad aplicada tanto en la aplicación Web como en la App Móvil.

## Daily 19/5 📝:
* El equipo se reúne para ver los requerimientos planteados para este Sprint.
* Se asignaron las tareas a los integrantes del equipo.

## Daily 22/5 📝:
* Se solucionaron problemas para levantar la app local.
* Se comenzó con la redacción de los casos de prueba funcionales para App Móvil con Appium.
* Se acordó el diseño del botón que redirige a la versión web.

## Daily 28/05 📝:
* Se integraron los primeros test funcionales con Appium en la App Móvil.
* Se avanzó con la documentación de seguridad para ambas versiones (Web y Móvil).

## Daily 30/05 📝:
* Se revisaron las funcionalidades terminadas en la app móvil.
* Se verificó la navegabilidad completa entre Activities.
* Se termina de redactar el plan de seguridad.

## Daily 01/06 📝:
* Se implementó SandBox Mercado Pago en la Web.
* Se subieron a la Wiki los casos de testing desarrollados.
* Se termina con la documentación del proyecto.

## Daily 02/06 📝:
* Se realizo actualizaciones en las ordenes de compras (Historial de compras)
* Se realizo actualizaciones en las activitys




## Review

## [Retrospective](https://miro.com/app/board/uXjVIw7KN0Q=/?utm_source=notification&utm_medium=email&utm_campaign=daily-updates&utm_content=view-board-cta&lid=9lbsesqjsr5i)

