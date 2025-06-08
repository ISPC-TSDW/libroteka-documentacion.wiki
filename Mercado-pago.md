---

# 📄 Documentación: Integración Mercado Pago Checkout Pro

## Descripción

Esta aplicación integra Mercado Pago Checkout Pro para procesar pagos de manera segura, utilizando Angular 17 en el frontend y Django en el backend. El flujo asegura la creación, actualización y visualización de órdenes de compra, con manejo automático de estados mediante webhooks.

---

## Flujo General

1. **El usuario selecciona productos y procede al pago.**
2. **El frontend solicita al backend la creación de una preferencia de pago de Mercado Pago.**
3. **El backend crea la preferencia y responde con el `preference_id`.**
4. **El frontend abre el checkout de Mercado Pago usando el `preference_id`.**
5. **El usuario realiza el pago en Mercado Pago.**
6. **Mercado Pago redirige al usuario a la URL de éxito, pendiente o fallo.**
7. **Mercado Pago notifica al backend mediante un webhook sobre el estado del pago.**
8. **El backend actualiza el estado de la orden según la notificación.**
9. **El usuario puede ver el estado actualizado de su orden en el dashboard.**

---

## Detalle de Implementación

### **Frontend (Angular 17)**

- Solicita la creación de la preferencia de pago al backend (`/api/mercadopago/preference/`).
- Recibe el `preference_id` y abre el checkout de Mercado Pago.
- Limpia el carrito tras el pago exitoso.
- Redirige al usuario a `/success`, `/failure` o `/pending` según corresponda.
- Muestra el estado actualizado de la orden en el dashboard.

### **Backend (Django)**

- Expone el endpoint `/api/mercadopago/preference/` para crear la preferencia de pago usando el SDK de Mercado Pago.
- Crea la orden en estado "Pendiente" y guarda el `preference_id`.
- Expone el endpoint `/api/mercadopago/webhook/` para recibir notificaciones de Mercado Pago.
- Actualiza el estado de la orden a "Pagada" o "Cancelada" según la notificación recibida.
- Permite consultar las órdenes y sus estados desde el frontend.

### **Mercado Pago**

- Recibe la solicitud de pago y procesa la transacción.
- Redirige al usuario a la URL configurada (`back_urls`).
- Envía notificaciones (webhooks) al backend sobre el estado del pago.

---

## Diagrama de Flujo (texto)

![Diagrama en blanco](https://github.com/user-attachments/assets/3d1bd295-e17a-4ce4-817e-5e8f6c54c18c)

---

## Consideraciones Técnicas

- **Las URLs de `back_urls` y webhook deben ser públicas** (ngrok o dominio real).
- **El frontend nunca marca la orden como pagada**; solo el backend lo hace tras recibir el webhook.
- **El carrito se limpia tras el pago exitoso.**
- **El dashboard muestra el estado actualizado de la orden. (recargando la pagina no automaticamente)**
- **La app muestra el estado actualizado de la orden. (con el botón actualizar)**



---

## Recursos útiles

- [Documentación oficial Mercado Pago Checkout Pro](https://www.mercadopago.com.ar/developers/es/docs/checkout-pro/introduction)
- [Tarjetas de prueba Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs/checkout-api/integration-test/test-cards)

---

## Ejemplo de endpoints relevantes

- **Crear preferencia:** `POST /api/mercadopago/preference/`
- **Webhook:** `POST /api/mercadopago/webhook/`
- **Consultar órdenes:** `GET /api/orders/`
- **Podes pagar tambien comun con órdenes:** `POST /api/orders/`. Para este caso se deben completar todos los datos de la segunda pagina con tarjeta y otros datos para que te habilite el boton. Te crea la orden en Pendiente y por api o futuramente en dashboard podes  cambiarle el estado.



---


