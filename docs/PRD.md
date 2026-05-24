# PRD — FTGO (Food To Go)

**Producto:** FTGO (Food To Go)  
**Versión:** 1.0 — Arquitectura objetivo (migración)  
**Fuente canónica:** Richardson, *Microservices Patterns* (Manning, 2019); Brief Anexo A §A.1–A.4  
**Repositorio de referencia:** [ftgo-application](https://github.com/microservices-patterns/ftgo-application)

---

## 1. Contexto y objetivos

FTGO es una plataforma marketplace de delivery de comida que conecta consumidores con restaurantes para entrega a domicilio. El negocio opera desde hace varios años sobre una **aplicación monolítica Java empaquetada como WAR**, con los síntomas descritos en el Capítulo 1 del libro de Richardson: builds lentos, escalado conflictivo entre módulos, falta de aislamiento de fallos, lock-in tecnológico y equipos bloqueados por el tamaño del código base.

La dirección de FTGO decidió migrar hacia una **arquitectura basada en microservicios** para sostener el crecimiento del negocio. Este PRD documenta la **arquitectura objetivo** y el alcance de la migración **incremental** mediante el patrón **Strangler Fig** [Brief §A.1, §A.4; Richardson Cap. 1], de modo que el monolito legacy siga operando mientras se extraen capacidades de negocio de forma gradual (horizonte 18–24 meses). No se diseña un sistema nuevo desde cero: se define la visión que alimentará el FSD, los ADRs y los diagramas C4 del laboratorio.

**Objetivos de este documento:**

- Establecer stakeholders, capacidades de negocio y NFRs trazables al brief oficial.
- Delimitar el alcance de la documentación arquitectónica (PRD → FSD → ADR → C4).
- Servir como entrada única para decisiones de descomposición y migración, sin asumir relación uno-a-uno entre capacidades y microservicios [Brief §A.3].

---

## 2. Stakeholders

| Stakeholder | Necesidad principal |
|-------------|---------------------|
| **Consumidor** | UX rápida, transparencia del estado del pedido y tracking en tiempo real [Brief §A.2] |
| **Restaurante** | Gestión de tickets, control de carga de cocina y dashboard de pedidos [Brief §A.2] |
| **Courier** | Asignaciones cercanas, rutas optimizadas y pago confiable [Brief §A.2] |
| **Empleado FTGO (back office)** | Visibilidad operativa, reportes y resolución de incidentes (customer support, finanzas, operaciones) [Brief §A.2] |
| **Equipo de arquitectura** | Calidad arquitectónica, trazabilidad de decisiones y mantenibilidad durante la migración [Brief §A.2] |
| **Sistemas externos** | Integración estable y SLAs predecibles con pasarela de pago (Stripe), mapas (Google Maps) y notificaciones (SendGrid, Twilio) [Brief §A.2] |

---

## 3. Capacidades de negocio

Las siguientes siete capacidades corresponden al Capítulo 2 del libro de Richardson y constituyen candidatos a descomposición en servicios; **no implican automáticamente un microservicio por capacidad** — el grado de descomposición se decide en ADRs y diagramas C4 [Brief §A.3].

### 3.1 Consumer Management

**Responsabilidad:** Registro de consumidores, perfiles, direcciones de entrega y preferencias.

Relación con microservicios: candidata a un **Consumer Service** (o módulo extraído del monolito en fases tempranas del Strangler Fig) con datos de identidad y preferencias aislados del flujo transaccional de pedidos, alineado con límites de agregado y cumplimiento GDPR [Brief §A.3, §A.4].

### 3.2 Restaurant Management

**Responsabilidad:** Alta y gestión de restaurantes asociados, menús, horarios y disponibilidad operativa.

Relación con microservicios: candidata a un **Restaurant Service** que exponga catálogo y disponibilidad al flujo de toma de pedidos sin acoplar la lógica de cocina; facilita escalado independiente en horarios pico de consulta de menús [Brief §A.3].

### 3.3 Order Taking

**Responsabilidad:** Toma de pedidos — validación, cálculo de totales y confirmación — incluyendo integración con disponibilidad del restaurante y método de pago (US-01) [Brief §A.5].

Relación con microservicios: núcleo del **Order Service**; requiere consistencia fuerte dentro del agregado de pedido según restricciones del brief [Brief §A.4].

### 3.4 Order Fulfillment / Kitchen

**Responsabilidad:** Entrega de tickets al restaurante, aceptación/rechazo y seguimiento del estado de preparación (US-02) [Brief §A.5].

Relación con microservicios: puede coexistir con Order Taking en una primera fase o separarse cuando el Strangler extraiga el flujo de cocina; se comunica con notificaciones y order state vía eventos o APIs según ADR de IPC [Brief §A.3].

### 3.5 Delivery

**Responsabilidad:** Asignación de couriers, rutas, tracking en tiempo real y aceptación/rechazo de asignaciones (US-03) [Brief §A.5].

Relación con microservicios: candidata a **Delivery Service**, integrada con Google Maps para geocoding y rutas; escalable de forma independiente en ventanas de almuerzo y cena [Brief §A.2, §A.4].

### 3.6 Billing & Accounting

**Responsabilidad:** Cobros a consumidores, comisiones, payouts a restaurantes y couriers; delegación de datos sensibles de pago a Stripe (PCI-DSS) [Brief §A.2, §A.4].

Relación con microservicios: **Billing Service** desacoplado del path síncrono de UX cuando la pasarela esté caída (cola de retry) [Brief §A.4].

### 3.7 Notifications

**Responsabilidad:** Emails, SMS y push — confirmaciones, alertas de estado y recibos — vía SendGrid y Twilio [Brief §A.2].

Relación con microservicios: **Notification Service** orientado a eventos asíncronos para no degradar latencia del consumidor en acciones críticas [Brief §A.3, §A.4].

---

## 4. Requisitos no funcionales

Cada NFR es trazable a la sección A.4 del brief. Los identificadores se reutilizan en FSD, ADRs y diagramas C4.

### NFR-01: Latencia UX

- **Métrica:** ≤ 200 ms p95 en acciones del consumidor en la app móvil/web.
- **Origen:** [Brief §A.4]
- **Justificación:** La experiencia percibida en horarios pico (almuerzo y cena) determina conversión y retención; el path de toma de pedido debe minimizar round-trips síncronos innecesarios.

### NFR-02: Carga en horarios pico

- **Métrica:** Soportar tráfico **5×** el baseline durante 12:00–14:00 y 19:00–22:00 (hora local).
- **Origen:** [Brief §A.4]
- **Justificación:** Picos predecibles exigen escalado horizontal independiente por componente (Scale Cube, eje X/Y) sin escalar el monolito completo.

### NFR-03: Disponibilidad del flujo de pedidos

- **Métrica:** ≥ **99,9 %** mensual en toma de pedidos; tracking en tiempo real puede degradar a **99,5 %**.
- **Origen:** [Brief §A.4]
- **Justificación:** El ingreso core depende de confirmar pedidos; el tracking es importante pero tolera degradación controlada frente a la confirmación.

### NFR-04: Tolerancia a fallos de sistemas externos

- **Métrica:** El sistema debe **tomar pedidos** aunque la pasarela de pago (Stripe) esté caída, encolando cobro con **retry asíncrono**; mapas pueden degradarse temporalmente.
- **Origen:** [Brief §A.4]
- **Justificación:** Aislar fallos de terceros evita perder pedidos en pico; alinea con patrones de cola y procesamiento diferido (Richardson, integración resiliente).

### NFR-05: Escalabilidad horizontal independiente

- **Métrica:** Cada componente desplegable debe escalar de forma **independiente** sin arrastrar el resto del sistema.
- **Origen:** [Brief §A.4]
- **Justificación:** Resuelve el escalado conflictivo del monolito y habilita asignar capacidad solo a Order Taking o Delivery en pico.

### NFR-06: Consistencia de datos

- **Métrica:** **Eventual consistency** entre servicios para reporting y vistas agregadas; **consistencia fuerte** dentro del agregado de un pedido.
- **Origen:** [Brief §A.4]
- **Justificación:** Microservicios con base de datos por servicio implican consistencia eventual entre límites; el estado del pedido no debe fragmentarse inconsistentemente en el núcleo transaccional.

### NFR-07: Trazabilidad end-to-end

- **Métrica:** Toda acción relevante del consumidor rastreable con **correlation ID** y distributed tracing en la cadena de llamadas/eventos.
- **Origen:** [Brief §A.4]
- **Justificación:** Operación y soporte (Empleado FTGO) requieren diagnosticar incidentes en arquitectura distribuida post-Strangler.

### NFR-08: Migración incremental (Strangler Fig)

- **Métrica:** Migración del monolito en **18–24 meses** sin reemplazo big-bang; coexistencia controlada legacy + servicios nuevos.
- **Origen:** [Brief §A.4]
- **Justificación:** Reduce riesgo operativo y permite validar cada extracción con tráfico real antes de apagar módulos del WAR.

### NFR-09: Stack tecnológico core

- **Métrica:** **Java / Spring Boot** preferido en el núcleo transaccional; libertad tecnológica en servicios satélite (p. ej. notificaciones, mapas).
- **Origen:** [Brief §A.4]
- **Justificación:** Reutiliza conocimiento del equipo y acelera extracción desde el monolito Java existente.

### NFR-10: Cumplimiento normativo

- **Métrica:** **PCI-DSS** para datos de pago (delegados a Stripe); **GDPR** y normativa local para datos de consumidores.
- **Origen:** [Brief §A.4]
- **Justificación:** Límites de datos por servicio y minimización de PII en logs/trazas son requisitos de diseño, no opcionales.

---

## 5. Alcance

### 5.1 Dentro del alcance

| Elemento | Descripción |
|----------|-------------|
| Documentación arquitectónica | PRD, FSD (≥ 5 casos de uso), 2 ADRs, diagramas C4 nivel 1 y 2 |
| Arquitectura objetivo | Visión de microservicios y patrones de migración Strangler Fig sobre FTGO |
| Capacidades y NFRs | Las 7 capacidades del Cap. 2 y restricciones §A.4 del brief |
| User stories semilla | US-01 (toma de pedido), US-02 (tickets restaurante), US-03 (asignación courier) como base del FSD |
| Coexistencia con legacy | El monolito WAR sigue en producción durante la migración; rutas y datos se estrangulan por fases |

### 5.2 Fuera del alcance

| Elemento | Descripción |
|----------|-------------|
| Implementación de código | No incluye desarrollo, despliegue ni pipelines CI/CD del nuevo código |
| Diseño detallado de APIs | Contratos OpenAPI, esquemas de eventos y modelos de datos persistentes (derivados en FSD/ADRs de forma ligera) |
| Infraestructura y costos | Dimensionamiento de clusters, SLAs de cloud y TCO |
| Dominio inventado | Nuevos stakeholders, capacidades, NFRs o funcionalidades no presentes en el brief o el libro |
| Big Bang | Reemplazo total del monolito en un único release |

### 5.3 Supuestos y dependencias

- El brief Anexo A y *Microservices Patterns* (caps. 1–2 como mínimo) son la única fuente de dominio y restricciones.
- La descomposición final (número de servicios, IPC síncrono vs asíncrono, bases de datos) se documentará en ADRs y reflejará en C4, manteniendo coherencia con este PRD.
- Sistemas externos oficiales: **Stripe**, **Google Maps**, **SendGrid / Twilio** [Brief §A.2].

---

## Trazabilidad

| Sección PRD | Origen |
|-------------|--------|
| §1 Contexto | [Brief §A.1]; Richardson Cap. 1 |
| §2 Stakeholders | [Brief §A.2] |
| §3 Capacidades | [Brief §A.3]; Richardson Cap. 2 |
| §4 NFRs | [Brief §A.4] |
| §5 Alcance | [Brief §A.6]; objetivos del laboratorio |
| User stories (entrada FSD) | [Brief §A.5] US-01, US-02, US-03 |

---

*Documento ligero — arquitectura objetivo para migración FTGO. Entrada para `docs/FSD.md` y ADRs.*
