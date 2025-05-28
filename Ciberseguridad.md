# 🔐 Plan de Seguridad

La aplicación **Libroteka** fue desarrollada con el objetivo de proteger la información del usuario y garantizar una navegación segura, eficiente y confiable. A continuación, se detallan las políticas de seguridad aplicadas tanto en la versión web como en la versión móvil, en sintonía con los principios de confidencialidad, integridad y disponibilidad que exige la norma ISO/IEC 27001.

## 1. Autenticación y Control de Acceso (JWT)
Se implementó autenticación basada en **JSON Web Tokens (JWT)** para garantizar que sólo los usuarios autorizados puedan acceder a áreas protegidas de la plataforma.

- Al iniciar sesión, el servidor genera un token JWT firmado, que es almacenado en el cliente de forma segura.
- Todas las rutas sensibles del frontend están protegidas y requieren un token válido para acceder.
- El backend valida los tokens en cada solicitud. Si el token expiró o fue manipulado, la sesión es rechazada automáticamente.
- La autenticación se gestiona sin almacenar sesiones en el servidor, favoreciendo escalabilidad y eficiencia.

## 2. Protección de Datos y Privacidad
- Se utiliza **HTTPS obligatorio** en todos los entornos.
- Los formularios de login y registro tienen **validaciones en cliente y servidor**.

## 3. Políticas de Contraseña
La política de contraseñas es un componente esencial para la seguridad de nuestra aplicación móvil, ya que protege el acceso no autorizado a la información sensible y mitiga riesgos de ataques comunes, como el phishing y los ataques con contraseñas. Algunas de las políticas establecidas incluyen:

Longitud mínima: Las contraseñas deben tener al menos 12 caracteres.
- Composición: Deben incluir letras mayúsculas, minúsculas, números y caracteres especiales.
- Autenticación con JWT: Requiere un token JWT válido para acceder a los recursos de la aplicación.
- Evitar Contraseñas Predecibles: Se prohíbe el uso de contraseñas comunes o fáciles de adivinar, como "123456", "password" o variaciones similares. Se recomienda el uso de contraseñas generadas aleatoriamente.
- No deben anotarse las credenciales en documentos ni en cualquier otro tipo de soporte.
- Renovación Periódica: Las contraseñas deben renovarse cada 90 días como máximo. Esta práctica minimiza el riesgo de acceso no autorizado prolongado en caso de compromiso de credenciales.

## 4. Gestión de Permisos y Roles
- **Administrador**: acceso total.
- **Usuario estándar**: acceso restringido.

## 5. Prevención de Vulnerabilidades Web
- Protección contra **XSS**, **CSRF**, **inyección SQL**.
- Uso de `HttpOnly`, `Secure` en cookies.
- Cabeceras de seguridad HTTP activas.

## 6. Manejo Seguro de Tokens en Android
- Uso de Secure Storage.
- Manejo centralizado de tokens en Retrofit.
- Mensajes de error detallados ante fallas de autenticación.

---

## Mantenimiento de la Seguridad

La seguridad se considera un proceso continuo. Las siguientes actividades se realizan de forma regular:

* Monitoreo y Detección: Seguimiento activo de logs, alertas e integridad.
* Respuesta a Incidentes: Plan documentado de acción ante incidentes de seguridad.
* Gestor de Vulnerabilidades: Ciclo de identificación, clasificación y remediación.
* Actualizaciones y Parches: Se aplican de forma programada y proactiva.
* Revisión del Plan: Evaluación semestral de este plan de seguridad.
* Capacitación Continua: Formación al equipo sobre buenas prácticas y amenazas emergentes.

