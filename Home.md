# Yummi App

## 1) Success Criteria (Criterios de Éxito)

**Objetivo:** La app debe facilitar el proceso de pedido y seguimiento de comida de manera eficiente y sin demoras.

- **Criterios:**  
  - **SC-001**: El tiempo de respuesta del chatbot (IA) debe ser ≤ 2 segundos en el 95% de las interacciones.
  - **SC-002**: El seguimiento del pedido en tiempo real debe actualizarse cada 30 segundos.
  - **SC-003**: La tasa de pedidos completados sin error debe ser ≥ 95%.

**Ejemplo:** "El cliente puede seleccionar el plato deseado y recibir la confirmación en menos de 2 segundos, 95% de las veces."

---

## 2) User Stories (Historias de Usuario)

- **Historia 1 (Cliente):**  
  Como cliente, quiero poder seleccionar los platos de un menú interactivo y ver su contenido calórico para tomar decisiones informadas sobre mi comida.
  
- **Historia 2 (Cliente):**  
  Como cliente, quiero recibir notificaciones en tiempo real sobre el estado de mi pedido, para saber cuándo está listo para ser servido.

- **Historia 3 (Mesero):**  
  Como mesero, quiero recibir la calificación y feedback de los clientes, para mejorar mi servicio.

---

## 3) Requirements (Requisitos)

#### Funcionales:
- La app debe permitir la selección de platos y sus opciones con imágenes y descripciones.
- La app debe mostrar el contenido calórico de los platos seleccionados.
- La app debe integrar un chatbot IA para dar recomendaciones y responder dudas sobre el menú.
- El sistema debe permitir hacer el seguimiento del pedido en tiempo real, mostrando el progreso en las diferentes etapas de preparación.

#### No funcionales:
- La app debe ser compatible con dispositivos **iOS** y **Android**.
- La app debe garantizar tiempos de carga ≤ 3 segundos en condiciones de red promedio.

---

## 4) Risks (Riesgos)

- **Riesgo 1:** Los datos de usuario pueden ser vulnerables si no se implementan buenas prácticas de seguridad.
  - **Mitigación:** Cifrado de comunicaciones, almacenamiento seguro y autenticación de dos factores (2FA).
  
- **Riesgo 2:** Errores en el seguimiento del pedido en tiempo real podrían generar una mala experiencia de usuario.
  - **Mitigación:** Realizar pruebas rigurosas de la función de seguimiento, especialmente en redes de baja velocidad.

---

## 5) Constraints (Restricciones)

- La app debe estar lista para su lanzamiento en 6 meses.
- El presupuesto está limitado, por lo que las funcionalidades más avanzadas (como el historial de pedidos y estadísticas de clientes) podrían ser implementadas en fases posteriores.

---

## 6) Client–Server Model (Modelo Cliente-Servidor)

La app **Yummi** se comunica con un servidor central para gestionar los pedidos en tiempo real y ofrecer las funciones de IA del chatbot.

**Flujo de trabajo:**
1. **Cliente (app móvil):** El usuario selecciona su comida, ve el contenido calórico y envía el pedido.
2. **Servidor:** Procesa el pedido, actualiza el estado en tiempo real y genera las recomendaciones del chatbot.
3. **Cliente (app móvil):** Muestra la información del seguimiento en tiempo real, y las recomendaciones de la IA, también notifica el estado del pedido.
