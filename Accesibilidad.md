## Accesibilidad Móvil
La accesibilidad digital es un pilar fundamental en el desarrollo de aplicaciones inclusivas, permitiendo que personas con distintas capacidades puedan interactuar con la tecnología de forma autónoma y efectiva. En Libroteka, nos comprometimos desde el inicio del desarrollo móvil a garantizar una experiencia accesible para todos los usuarios.

Con ese objetivo, se realizó una evaluación utilizando la herramienta Accessibility Scanner de Google, la cual permite identificar automáticamente aspectos de la interfaz que pueden representar barreras de accesibilidad. Esta herramienta analizó nuestras pantallas y reportó recomendaciones en aspectos como:

- Contraste de colores insuficiente en ciertos elementos visuales.

- Tamaños de texto reducidos, que dificultaban la lectura en algunos dispositivos.

- Tamaño y espacio de los botones, que podían dificultar su uso para personas con movilidad reducida.

- Falta de etiquetas de contenido (contentDescription) en elementos visuales relevantes, necesarios para tecnologías de asistencia como lectores de pantalla.

A partir de este informe, se ajustaron los contrastes de texto y fondo para cumplir con los estándares WCAG (Web Content Accessibility Guidelines), se aumentaron los tamaños mínimos de fuentes, se habilitó el escalado dinámico y demás mejoras en cuanto a la accesibilidad.

Estas acciones permiten que la aplicación Libroteka no solo cumpla con criterios técnicos de accesibilidad, sino que ofrezca una experiencia más equitativa e inclusiva, alineada con los principios del diseño universal y la accesibilidad digital.

### Link reporte Accesibilidad Móvil: 
[Documentacion.Accesibilidad.-.Libroteka.pdf](https://github.com/user-attachments/files/20490191/Documentacion.Accesibilidad.-.Libroteka.pdf)

---

## Accesibilidad Web
La accesibilidad web es un aspecto esencial para garantizar que todas las personas, incluidas aquellas con discapacidades visuales, motrices o cognitivas, puedan navegar e interactuar con los contenidos digitales de forma autónoma, segura y eficiente. En el desarrollo de la versión web de Libroteka, se aplicaron principios del diseño universal y buenas prácticas de accesibilidad siguiendo las pautas WCAG 2.1 (Web Content Accessibility Guidelines).

Durante la construcción de la SPA (Single Page Application) con Angular, se prestó especial atención a los siguientes aspectos clave:

- Contrastes adecuados entre texto y fondo para asegurar la legibilidad.

- Textos alternativos (alt) en imágenes para describir el contenido visual a usuarios que no pueden verlo.

- Mensajes de validación accesibles, brindando retroalimentación clara y comprensible en los formularios de registro, login y carga de productos.

- Uso semántico del HTML, utilizando correctamente encabezados (h1 a h6), listas y elementos de formulario.

Además, se realizaron tests de accesibilidad automatizados utilizando herramientas como Lighthouse, que permitieron detectar y corregir errores comunes, como estructuras HTML incorrectas, elementos sin etiquetas descriptivas, y problemas de foco.

Estas acciones buscan promover la inclusión digital, garantizando que la experiencia de navegación de Libroteka sea coherente y accesible para todos los usuarios, sin importar sus capacidades o el dispositivo que utilicen.

### Link reporte Accesibilidad Web:
[Accesibilidad Web Libroteka.pdf](https://github.com/user-attachments/files/20551910/Accesibilidad.Web.Libroteka.pdf)


