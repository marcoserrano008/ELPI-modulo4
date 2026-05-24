# FSD — FTGO (Food To Go)

**Producto:** FTGO (Food To Go)  
**Versión:** 1.0  
**Entrada:** [docs/PRD.md](PRD.md) v1.0  
**Fuentes:** Brief Anexo A §A.5 (US-01…US-03); Richardson, *Microservices Patterns* (caps. 2–3 según UC)

---

## 1. Introducción

Este documento de especificación funcional ligera (**FSD**) formaliza el comportamiento observable de FTGO para la arquitectura objetivo en migración. Deriva de las capacidades de negocio y NFRs del PRD, y extiende las tres user stories semilla del brief [Brief §A.5] en **cinco casos de uso (UC)** con escenarios **Given/When/Then** explícitos.

El alcance cubre los flujos críticos del marketplace (toma de pedido, cocina, entrega, cobro y tracking) necesarios para fundamentar ADRs y diagramas C4. No incluye diseño de APIs ni implementación. Cada UC es trazable al PRD, al brief o al libro; no se documentan funcionalidades fuera de esas fuentes [Brief §A.6].

---

## 2. Tabla de casos de uso

| ID | Título | Actor primario | Capacidad PRD | Origen |
|----|--------|----------------|---------------|--------|
| UC-01 | Tomar pedido | Consumidor | Order Taking (§3.3) | US-01 [Brief §A.5] |
| UC-02 | Aceptar o rechazar ticket de pedido | Restaurante | Order Fulfillment / Kitchen (§3.4) | US-02 [Brief §A.5] |
| UC-03 | Asignar pedido a courier | Courier | Delivery (§3.5) | US-03 [Brief §A.5] |
| UC-04 | Procesar pago del pedido | Consumidor | Billing & Accounting (§3.6) | US-01 (método de pago) [Brief §A.5]; NFR-04 [Brief §A.4]; PRD NFR-04 |
| UC-05 | Consultar tracking en tiempo real | Consumidor | Delivery (§3.5) | Stakeholder Consumidor [Brief §A.2]; NFR-03 tracking [Brief §A.4]; PRD §2, NFR-03 |

---

## 3. Detalle de casos de uso

### UC-01: Tomar pedido

| Campo | Valor |
|-------|-------|
| **Actor primario** | Consumidor |
| **Capacidad PRD** | Order Taking |
| **Origen** | US-01 [Brief §A.5]; PRD §3.3 |

**Precondiciones**

- El consumidor está autenticado en la app móvil o web.
- Existe un restaurante seleccionado con menú publicado y **disponible** en el horario actual (Restaurant Management).
- El consumidor tiene al menos una dirección de entrega registrada (Consumer Management).

**Flujo principal**

1. El consumidor consulta el menú del restaurante elegido.
2. Agrega o quita ítems del carrito; el sistema recalcula subtotal, impuestos y total.
3. El consumidor confirma dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock/disponibilidad de ítems.
5. El sistema crea el pedido con **número único** y estado inicial (p. ej. `PENDING_PAYMENT` o equivalente según integración con cobro).
6. El sistema envía confirmación al consumidor (Notifications) y registra **correlation ID** en la operación [PRD NFR-07].

**Flujos alternativos**

- **4a. Restaurante no disponible:** el sistema informa indisponibilidad y no crea pedido; el consumidor puede elegir otro restaurante.
- **4b. Ítem sin stock:** el sistema marca ítems no disponibles; el consumidor ajusta el carrito o cancela.
- **5a. Fallo transitorio en validación:** reintento acotado; si persiste, mensaje de error sin duplicar pedido [PRD NFR-06 — consistencia del agregado].

**Postcondiciones**

- **Éxito:** existe un pedido identificado de forma única, trazable end-to-end; el restaurante puede recibir ticket (entrada a UC-02).
- **Fallo:** no se persiste pedido inconsistente; el consumidor recibe motivo claro.

**Given/When/Then**

- **Given:** el Consumidor tiene un carrito con al menos un ítem, restaurante disponible y dirección de entrega válida.
- **When:** el Consumidor confirma el pedido con método de pago seleccionado.
- **Then:** el sistema crea el pedido con número único, aplica validaciones de US-01 y expone estado inicial para cobro y fulfillment.

---

### UC-02: Aceptar o rechazar ticket de pedido

| Campo | Valor |
|-------|-------|
| **Actor primario** | Restaurante |
| **Capacidad PRD** | Order Fulfillment / Kitchen |
| **Origen** | US-02 [Brief §A.5]; PRD §3.4 |

**Precondiciones**

- Existe un pedido en estado que requiere preparación en cocina (p. ej. pagado o confirmado según reglas de negocio FTGO).
- El restaurante tiene sesión activa en su dashboard.
- El canal de notificaciones está operativo o en cola de reintento [PRD §3.7].

**Flujo principal**

1. El restaurante recibe notificación de un **nuevo ticket** en el dashboard.
2. El restaurante revisa detalle del pedido (ítems, notas, hora).
3. El restaurante **acepta** el ticket e indica **tiempo estimado de preparación**.
4. El sistema actualiza el estado del pedido (p. ej. `ACCEPTED` / `PREPARING`).
5. El sistema notifica al consumidor la actualización de estado (Notifications).

**Flujos alternativos**

- **3a. Rechazo:** el restaurante rechaza con **motivo**; el sistema cancela el pedido, libera carga de cocina y notifica al consumidor [US-02 criterios de aceptación].
- **3b. Timeout sin respuesta:** según política FTGO, el ticket puede escalarse a back office (Empleado FTGO) — fuera del flujo feliz; no altera la definición del UC principal.

**Postcondiciones**

- **Aceptación:** pedido en preparación; elegible para asignación de courier cuando esté listo para retiro (UC-03).
- **Rechazo:** pedido cancelado; consumidor informado; sin ticket activo en cocina.

**Given/When/Then**

- **Given:** un ticket de pedido pendiente de respuesta está visible en el dashboard del Restaurante.
- **When:** el Restaurante acepta el ticket e ingresa tiempo estimado de preparación.
- **Then:** el estado del pedido refleja aceptación, el Consumidor recibe actualización y el pedido puede avanzar hacia fulfillment/entrega.

---

### UC-03: Asignar pedido a courier

| Campo | Valor |
|-------|-------|
| **Actor primario** | Courier |
| **Capacidad PRD** | Delivery |
| **Origen** | US-03 [Brief §A.5]; PRD §3.5 |

**Precondiciones**

- El pedido está **listo para retiro** en el restaurante (estado post-aceptación UC-02).
- Existe al menos un courier **disponible** que marcó disponibilidad en la app [US-03].
- El servicio de mapas está disponible o en modo degradado aceptable [Brief §A.4 — mapas].

**Flujo principal**

1. El courier marca **disponibilidad** en la app.
2. El sistema identifica couriers cercanos y ofrece pedidos listos para retiro **cerca de su ubicación** [US-03].
3. El courier **acepta** la asignación dentro del **timeout** (p. ej. 30 s, según brief).
4. El sistema confirma asignación y actualiza estado del pedido (p. ej. `ASSIGNED` / `PICKED_UP` según modelo FTGO).
5. El sistema muestra **ruta optimizada** al restaurante y al consumidor vía Google Maps [Brief §A.2 — Sistemas externos].
6. El consumidor puede seguir el estado vía tracking (UC-05).

**Flujos alternativos**

- **3a. Rechazo del courier:** dentro del timeout, el courier rechaza; el sistema ofrece el pedido a otro courier disponible [ejemplo válido Brief §A.5 — reasignación].
- **3b. Timeout sin respuesta:** la oferta expira y se reasigna automáticamente a otro courier.

**Postcondiciones**

- **Éxito:** pedido asignado a un courier; ruta disponible; estados consistentes en agregado de pedido [PRD NFR-06].
- **Sin courier:** pedido permanece en cola de asignación hasta que haya disponibilidad (sin inventar reglas de negocio adicionales).

**Given/When/Then**

- **Given:** un pedido listo para retiro y un Courier disponible con ubicación conocida.
- **When:** el Courier acepta la asignación dentro del timeout configurado.
- **Then:** el pedido queda asignado al Courier, se expone ruta optimizada y el Consumidor puede consultar progreso (UC-05).

---

### UC-04: Procesar pago del pedido

| Campo | Valor |
|-------|-------|
| **Actor primario** | Consumidor |
| **Capacidad PRD** | Billing & Accounting |
| **Origen** | US-01 (confirmar con método de pago) [Brief §A.5]; NFR-04 pago con retry [Brief §A.4]; PRD §3.6, NFR-04, NFR-10 |

**Precondiciones**

- Existe un pedido creado (UC-01) con total calculado y método de pago registrado (token/método delegado a **Stripe** — PCI-DSS) [Brief §A.2, §A.4].
- El pedido está en estado que admite cobro (p. ej. `PENDING_PAYMENT`).

**Flujo principal**

1. Tras la confirmación del pedido (UC-01), el sistema inicia el **cobro** contra la pasarela Stripe.
2. Stripe autoriza o captura el pago según el modelo acordado con FTGO.
3. El sistema actualiza el pedido a estado **pagado** y registra referencia de transacción.
4. El sistema emite confirmación/recibo al consumidor (Notifications).
5. Se propaga evento de pago confirmado hacia fulfillment (habilita ticket en cocina — UC-02).

**Flujos alternativos**

- **2a. Pasarela caída o timeout:** el pedido **permanece registrado**; el cobro se encola con **retry asíncrono** [Brief §A.4; PRD NFR-04]; el consumidor recibe confirmación de pedido con indicación de pago pendiente según política UX FTGO.
- **2b. Pago rechazado:** el pedido no avanza a cocina; el consumidor es notificado para actualizar método de pago (sin exponer datos PCI en FTGO).

**Postcondiciones**

- **Éxito:** pago confirmado; pedido elegible para UC-02; comisiones/payouts contabilizados en Billing (proceso batch fuera de este UC ligero).
- **Pendiente/async:** pedido existe; cola de retry activa; cumplimiento NFR-04 sin bloquear toma de pedido en pico.

**Given/When/Then**

- **Given:** un pedido en estado pendiente de pago con método de pago válido y total calculado.
- **When:** el sistema ejecuta el cobro vía Stripe tras la confirmación del pedido.
- **Then:** si Stripe responde OK, el pedido pasa a pagado y se habilita el flujo de ticket; si Stripe falla, el pedido se mantiene y el cobro queda en cola de retry asíncrono [PRD NFR-04].

---

### UC-05: Consultar tracking en tiempo real

| Campo | Valor |
|-------|-------|
| **Actor primario** | Consumidor |
| **Capacidad PRD** | Delivery |
| **Origen** | Necesidad Consumidor — tracking [Brief §A.2]; NFR-03 (99,5 % tracking) [Brief §A.4]; PRD §2, NFR-03 |

**Precondiciones**

- El consumidor tiene un pedido activo con identificador conocido (post UC-01).
- El pedido está en un estado que expone progreso (aceptado, en preparación, asignado, en ruta, etc.).
- Existe asignación de courier o al menos estado de entrega publicado (UC-03 cuando aplique).

**Flujo principal**

1. El consumidor abre el detalle del pedido en la app.
2. El sistema muestra **estado actual** y marcas de progreso alineadas al modelo de estados FTGO.
3. Si hay courier asignado, el sistema muestra ubicación estimada o ETA usando Google Maps (actualización periódica).
4. El consumidor recibe actualizaciones push/SMS en cambios relevantes (Notifications).
5. Todas las lecturas participan en la cadena de **correlation ID** [PRD NFR-07].

**Flujos alternativos**

- **3a. Mapas degradados:** se muestra último estado conocido sin mapa en vivo; cumple degradación aceptable [Brief §A.4 — mapas].
- **3b. Tracking temporalmente no disponible:** mensaje informativo; SLA de tracking puede operar a 99,5 % [PRD NFR-03] sin bloquear confirmación de pedido.

**Postcondiciones**

- El consumidor tiene visibilidad del progreso hasta entrega o cancelación.
- Los eventos de estado permanecen trazables para soporte (Empleado FTGO).

**Given/When/Then**

- **Given:** un pedido activo del Consumidor con al menos un cambio de estado registrado.
- **When:** el Consumidor consulta la vista de tracking en tiempo real.
- **Then:** el sistema muestra estado actualizado y, si aplica, posición/ETA del Courier; las actualizaciones posteriores se reflejan sin violar consistencia del agregado de pedido [PRD NFR-06].

---

## 4. Matriz de trazabilidad

| UC | User story / Brief | PRD | NFRs PRD relevantes |
|----|-------------------|-----|---------------------|
| UC-01 | US-01 §A.5 | §3.3 Order Taking | NFR-01, NFR-02, NFR-03, NFR-06, NFR-07 |
| UC-02 | US-02 §A.5 | §3.4 Order Fulfillment | NFR-03, NFR-07 |
| UC-03 | US-03 §A.5 | §3.5 Delivery | NFR-02, NFR-05, NFR-06 |
| UC-04 | US-01 (pago) §A.5; §A.4 NFR pago | §3.6 Billing | NFR-04, NFR-10 |
| UC-05 | §A.2 Consumidor; §A.4 tracking | §3.5 Delivery; §2 stakeholder | NFR-01, NFR-03, NFR-07 |

### Capacidades PRD no cubiertas por UC dedicado (alcance ligero)

| Capacidad PRD | Motivo |
|---------------|--------|
| Consumer Management (§3.1) | Precondición transversal (perfil/dirección); no US semilla obligatoria |
| Restaurant Management (§3.2) | Soporte a UC-01/02 (menú, disponibilidad); gestión de menús citada como ejemplo derivable, no requerida en mínimo de 5 UCs |
| Notifications (§3.7) | Capacidad transversal referenciada en flujos 01, 02, 04, 05 |

---

## 5. Relación con arquitectura (entrada a ADR/C4)

| UC | Servicios / contenedores candidatos (PRD) | Integraciones externas |
|----|-------------------------------------------|-------------------------|
| UC-01 | Order Service, Restaurant Service, Consumer Service | — |
| UC-02 | Order / Kitchen fulfillment, Notification Service | SendGrid / Twilio |
| UC-03 | Delivery Service | Google Maps |
| UC-04 | Billing Service | Stripe |
| UC-05 | Delivery Service, Notification Service | Google Maps |

---

*Trazabilidad: PRD v1.0 → ADRs → diagramas C4. Sin casos de uso fuera de brief, PRD o patrones FTGO documentados.*
