# ADR-0002 — IPC, descomposición de datos y límites de servicio en FTGO

**Status:** Accepted  
**Fecha:** 2026-05-24  
**Deciders:** Equipo de arquitectura FTGO  
**Depende de:** [ADR-0001](0001-estilo-arquitectonico.md) (Strangler Fig + microservicios incrementales)  
**Entradas:** [docs/PRD.md](../PRD.md), [docs/FSD.md](../FSD.md), Brief Anexo A §A.3–A.4; Richardson, *Microservices Patterns* (Caps. 2–5: decomposition, IPC, sagas, transactional messaging)

---

## 1. Contexto

ADR-0001 estableció **Strangler Fig + extracción incremental** de capacidades hacia microservicios Java/Spring [ADR-0001]. Con el monolito WAR coexistiendo 18–24 meses [NFR-08], surge la decisión complementaria:

1. **IPC:** ¿Cómo se comunican servicios extraídos entre sí y con el legacy?
2. **Datos:** ¿Una BD por servicio o esquema compartido?
3. **Descomposición:** ¿Cuántos servicios y qué capacidades agrupa cada uno en el estado objetivo?

Los flujos del FSD imponen restricciones distintas:

| UC | Necesidad de comunicación | NFRs críticos |
|----|---------------------------|---------------|
| UC-01 Tomar pedido | Validación síncrona menú/disponibilidad; creación de agregado | NFR-01, NFR-06, NFR-03 |
| UC-02 Tickets cocina | Notificación + cambio de estado | NFR-03, NFR-07 |
| UC-03 Asignación courier | Oferta cercana, aceptación en timeout | NFR-02, NFR-05 |
| UC-04 Pago | Cobro Stripe; **retry async** si caída | NFR-04, NFR-10 |
| UC-05 Tracking | Lecturas frecuentes, mapas degradables | NFR-01, NFR-03 (99,5 % tracking) |

El brief acepta **eventual consistency** entre servicios y **consistencia fuerte dentro del agregado pedido** [Brief §A.4; PRD NFR-06]. Durante Strangler, el monolito puede seguir siendo **system of record** temporal del pedido hasta completar Fase 2 [ADR-0001].

**Problema a decidir:** Seleccionar el **patrón de IPC predominante**, la **estrategia de persistencia** y la **granularidad de descomposición** coherente con la migración gradual, sin shared database ni distributed monolith.

---

## 2. Opciones consideradas

### Opción 1: REST síncrono exclusivo entre todos los servicios

**Descripción**  
Toda integración service-to-service vía **HTTP/JSON REST** (Spring WebClient/Feign). Los cambios de estado se propagan con llamadas en cadena (p. ej. Order → Notification → Billing → Delivery) en el mismo request o en hilos síncronos encadenados.

**Pros**

- Modelo simple para equipos Java/Spring [NFR-09 ✓].
- Depuración lineal con correlation ID en headers [NFR-07 △].
- Lecturas fuertes inmediatas si cada servicio expone su recurso.

**Contras**

- Cadenas largas degradan **p95** en UC-01 [NFR-01 ✗].
- Acoplamiento temporal: fallo en Notification bloquea confirmación de pedido [NFR-03 ✗, NFR-04 ✗].
- **Distributed monolith** si cada paso del FSD es una llamada REST obligatoria.
- Escala mal en pico 5× si hay fan-out síncrono [NFR-02 △].

**Impacto en NFRs**

- NFR-01 ✗
- NFR-03 ✗
- NFR-04 ✗
- NFR-05 △
- NFR-08 ✓ (compatible con Strangler vía gateway)
- NFR-06 △ (riesgo de transacciones distribuidas ad hoc)

---

### Opción 2: Mensajería asíncrona exclusiva (Kafka, coreografía pura)

**Descripción**  
No hay APIs síncronas entre dominios: solo **publicación/consumo de eventos** en Apache Kafka. El consumidor móvil consulta proyecciones eventualmente actualizadas.

**Pros**

- Desacopla Billing y Notifications del path de pedido [NFR-04 ✓].
- Escala consumidores independientemente [NFR-05 ✓, NFR-02 ✓].
- Alineado con Domain events / Event-driven architecture [Richardson].

**Contras**

- UC-01 requiere respuesta inmediata con número de pedido [FSD UC-01] → necesita **comando síncrono** de todas formas [NFR-01 ✗, NFR-03 ✗ si solo async].
- Complejidad operativa Kafka desde Fase 0 para todo el equipo.
- Consistencia del agregado pedido difícil sin **outbox** o diseño cuidadoso [NFR-06 ✗].
- Strangler con legacy: doble publicación monolito+servicio sin ACL es frágil [NFR-08 △].

**Impacto en NFRs**

- NFR-04 ✓
- NFR-05 ✓
- NFR-01 ✗ (sin complemento síncrono)
- NFR-06 ✗
- NFR-03 ✗ (confirmación de pedido)

---

### Opción 3: Base de datos compartida (shared database)

**Descripción**  
Varios microservicios (o servicios + monolito) leen/escriben el **mismo esquema PostgreSQL** del legacy, separando solo el código en despliegues distintos.

**Pros**

- Migración aparentemente rápida: sin replicar datos ni sagas entre BDs.
- Consistencia inmediata cross-módulo [NFR-06 ✓ a nivel técnico].
- Menor esfuerzo inicial bajo Strangler [NFR-08 △].

**Contras**

- **Anti-patrón** explícito del laboratorio y del libro: acoplamiento por datos, imposible escalar esquema por servicio [NFR-05 ✗].
- Cambios de esquema bloquean todos los equipos; viola database-per-service.
- No aísla fallos ni cumple límites PCI/GDPR por servicio [NFR-10 ✗].
- Impide apagar módulos del monolito sin riesgo de regresiones cruzadas.

**Impacto en NFRs**

- NFR-05 ✗
- NFR-10 ✗
- NFR-08 ✗ (falso Strangler: solo “microservicios” en nombre)
- NFR-06 △ (fuerte en BD pero frágil organizacionalmente)

---

### Opción 4: Orquestación centralizada (orchestrator / saga orchestrator único)

**Descripción**  
Un componente **Orchestrator** (o BPMN) coordina UC-01…05 con llamadas ordenadas REST/Kafka y compensaciones explícitas. Los servicios son “workers” sin iniciativa.

**Pros**

- Flujos complejos (pago retry, reasignación courier) visibles en un solo lugar [UC-03 alternativos, UC-04].
- Facilita auditoría y NFR-07 si el orchestrator propaga correlation ID [NFR-07 ✓].
- Útil durante fase híbrida para enrutar legacy vs nuevo [NFR-08 △].

**Contras**

- Orchestrator como **cuello de botella** y SPOF [NFR-03 ✗].
- Contradice coreografía ligera recomendada para dominios bien acotados [Richardson].
- Escala el orchestrator, no dominios [NFR-05 ✗].
- Mantenimiento centralizado se convierte en monolito de procesos.

**Impacto en NFRs**

- NFR-03 ✗
- NFR-05 ✗
- NFR-02 ✗
- NFR-04 △
- NFR-01 ✗ (latencia acumulada)

---

### Opción 5: gRPC síncrono como IPC estándar

**Descripción**  
Contratos **Protobuf/gRPC** entre todos los servicios internos; REST solo en el borde (API gateway → apps).

**Pros**

- Menor overhead y tipado fuerte vs JSON REST [NFR-01 △ mejor que REST puro].
- Buen rendimiento en picos internos [NFR-02 △].

**Contras**

- Curva de aprendizaje y tooling distinto al stack actual del monolito [NFR-09 △].
- Sigue siendo **síncrono** → mismos problemas de cadenas y fallos que Opción 1 [NFR-04 ✗, NFR-03 ✗].
- Strangler con legacy WAR: doble stack (REST legacy + gRPC nuevo) aumenta complejidad [NFR-08 △].
- Browser/mobile no usan gRPC directamente; no sustituye necesidad de eventos async.

**Impacto en NFRs**

- NFR-01 △
- NFR-09 △
- NFR-04 ✗
- NFR-05 ✓
- NFR-08 △

---

### Opción 6: Siete microservicios 1:1 con REST + una BD por capability desde cada extracción

**Descripción**  
Cada capacidad del PRD [§3.1–3.7] es un servicio con **REST** entre ellos y **database-per-service** estricto desde el día de extracción de esa capability.

**Pros**

- Límites máximos de despliegue [NFR-05 ✓].
- Trazabilidad clara capability → servicio → BD.
- Alineación literal con Cap. 2 del libro.

**Contras**

- Order Taking + Kitchen separados desde el inicio rompe agregado pedido [NFR-06 ✗] salvo sagas complejas en UC-01/02.
- Chatty REST entre 7 partes en un solo “crear pedido” [NFR-01 ✗].
- Coste operativo alto en fase temprana del Strangler [NFR-08 △].
- Riesgo de **distributed monolith** por contratos REST circulares.

**Impacto en NFRs**

- NFR-05 ✓
- NFR-06 ✗ (sin agrupar Order+Kitchen inicialmente)
- NFR-01 ✗
- NFR-08 △

---

### Opción 7: Modelo híbrido — REST en path crítico + eventos Kafka + database-per-service + descomposición coarse-grained

**Descripción**

**IPC**

- **Síncrono (REST/JSON HTTPS):** path interactivo del consumidor y consultas de baja latencia:
  - API Gateway → **Order Service** (UC-01, estado de pedido).
  - Order → **Restaurant Service** (validar menú/disponibilidad) y → **Consumer Service** (dirección/perfil) cuando estén extraídos.
  - **Delivery Service** expone lecturas de tracking (UC-05); integración **Google Maps** desde Delivery [Brief §A.2].
- **Asíncrono (Apache Kafka):** propagación de dominio y side effects:
  - `OrderCreated`, `OrderAccepted`, `OrderRejected`, `PaymentCompleted`, `PaymentFailed`, `DeliveryAssigned`, etc.
  - **Billing Service** consume y ejecuta cobro Stripe con **retry** y cola [UC-04, NFR-04].
  - **Notification Service** consume y envía email/SMS/push [PRD §3.7].
- **Transactional outbox** en Order (y Billing) para publicación fiable de eventos [Richardson — Transactional outbox].
- **Strangler:** gateway enruta rutas ya extraídas; el monolito publica o consume eventos vía **ACL** hasta apagarse el módulo [ADR-0001, NFR-08].

**Datos**

- **Database-per-service** (PostgreSQL por servicio); sin joins cross-service.
- **Order Service** es dueño del **agregado pedido** (Order Taking + Order Fulfillment/Kitchen en la misma BD hasta una fase posterior opcional de split) [NFR-06, FSD UC-01/02].
- Réplicas de lectura / proyecciones en Delivery para tracking eventual [NFR-06 aceptado entre servicios].

**Descomposición objetivo (6 servicios + legacy temporal)**

| Servicio | Capacidades PRD | Fase Strangler sugerida |
|----------|-----------------|------------------------|
| **Order Service** | Order Taking + Order Fulfillment/Kitchen | Fase 2–3 |
| **Consumer Service** | Consumer Management | Fase 5 |
| **Restaurant Service** | Restaurant Management | Fase 5 (menú puede leerse antes vía API desde Order) |
| **Delivery Service** | Delivery | Fase 4 |
| **Billing Service** | Billing & Accounting | Fase 1 |
| **Notification Service** | Notifications | Fase 1 |
| **Monolito legacy** | Residual no extraído | Decreciente |

No se adoptan siete microservicios desde el inicio; Kitchen permanece con Order hasta madurez operativa [ADR-0001].

**Pros**

- Cumple **latencia** en confirmación de pedido (REST local al agregado Order) [NFR-01 ✓].
- **Pago y notificaciones** no bloquean UC-01 [NFR-04 ✓].
- Escala Billing, Notification, Delivery en pico [NFR-02 ✓, NFR-05 ✓].
- **Database-per-service** sin anti-patrón shared DB [NFR-10 ✓, NFR-06 ✓ en agregado].
- Kafka + outbox soportan **trazabilidad** y consumo idempotente [NFR-07 ✓].
- Compatible con **Strangler** por fases y ACL [NFR-08 ✓].

**Contras**

- **Dos modelos mentales** (REST + eventos): requiere gobernanza de esquemas de eventos y versionado.
- Infraestructura Kafka + outbox desde Fase 1 (coste inicial).
- **Consistencia eventual** entre Order y Delivery/Billing: UX debe tolerar retrasos de segundos [NFR-06 △ entre límites].
- Pruebas de integración más costosas (contract tests + message fixtures).
- Durante híbrido, **doble escritura** o sincronización monolito↔Order debe vigilarse.

**Impacto en NFRs**

- NFR-01 ✓
- NFR-02 ✓
- NFR-03 ✓
- NFR-04 ✓
- NFR-05 ✓
- NFR-06 ✓ (agregado Order); △ entre servicios
- NFR-07 ✓
- NFR-08 ✓
- NFR-09 ✓
- NFR-10 ✓

---

## 3. Decisión

Se adopta la **Opción 7: modelo híbrido (REST en path crítico + Kafka para side effects + database-per-service + descomposición coarse-grained en seis servicios)**.

### IPC — reglas obligatorias

| Tipo de interacción | Patrón | Ejemplo FTGO |
|---------------------|--------|--------------|
| Comando/consulta UX crítica | REST JSON/HTTPS | UC-01 crear pedido, UC-05 consultar estado |
| Side effect / integración lenta | Evento Kafka | UC-04 cobro, UC-02 notificar consumidor |
| Integración externa | REST HTTPS al proveedor | Stripe, Google Maps, SendGrid/Twilio |
| Publicación fiable | Transactional outbox | Order → `OrderCreated` → Billing |
| Legacy en migración | REST + ACL + eventos bridge | Strangler Fase 0–2 |

### Datos — reglas obligatorias

- **Prohibido** shared database entre microservicios [anti-patrón laboratorio].
- **Order DB** aloja agregado pedido + tickets cocina hasta decisión futura de split.
- Cada otro servicio posee su BD; datos de otros contextos vía API o eventos, nunca SQL cruzado.

### Descomposición — estado objetivo

Seis microservicios alineados al PRD/FSD (no siete): Order (incluye Kitchen), Consumer, Restaurant, Delivery, Billing, Notification. La séptima capability (Notifications) ya está cubierta; Kitchen no se separa inicialmente para proteger NFR-06.

### Trade-offs aceptados

| Se acepta | Se rechaza |
|-----------|------------|
| Eventual consistency Delivery/Billing vs Order | Shared DB (Opción 3) |
| Complejidad Kafka+outbox | REST puro en todo (Opción 1) |
| Order+Kitchen unificados al inicio | 7 servicios REST día 1 (Opción 6) |
| Coreografía por eventos en side effects | Orchestrator central (Opción 4) |
| REST en borde y dominio crítico | Solo async (Opción 2) |

**Coherencia con ADR-0001:** Las fases 1→5 de ADR-0001 se implementan con esta IPC (Billing/Notification async primero; Order REST; luego Delivery eventos de asignación).

---

## 4. Consecuencias

### Positivas

- UC-01 y UC-04 cumplen **latencia y retry de pago** sin acoplar Stripe al thread HTTP principal [NFR-01, NFR-04].
- Billing y Notification escalan en pico de almuerzo/cena sin tocar Order [NFR-02, NFR-05].
- **Database-per-service** habilita despliegues independientes y cumplimiento PCI/GDPR por límites [NFR-10].
- Kafka permite integrar **monolito y servicios** durante Strangler publicando/consumiendo los mismos contratos de evento [NFR-08].
- Diagrama C4 nivel 2 puede mostrar **Kafka**, BDs separadas y protocolos en cada `Rel` [entrada a `c4_container.mmd`].
- Alineación con patrones FTGO del libro (domain events, sagas ligeras, outbox) [Richardson].

### Negativas

- **Complejidad operativa:** clusters Kafka, monitoreo de lag, esquemas Avro/JSON versionados.
- Riesgo de **mensajes duplicados** → consumidores deben ser idempotentes (diseño y pruebas extra).
- Equipos deben documentar **cuándo usar REST vs evento**; sin guía, reaparece distributed monolith por REST redundante.
- Split futuro Order/Kitchen exigirá **saga o eventos** y migración de datos [deuda planificada].
- Periodo híbrido: **inconsistencias temporales** entre BD monolito y Order Service si ACL falla [NFR-06 △].
- Costo de red y broker en picos 5× debe dimensionarse [NFR-02 — riesgo de subdimensionar Kafka].

### Follow-ups

| Acción | Prioridad |
|--------|-----------|
| Definir catálogo de eventos v1 (`OrderCreated`, `PaymentCompleted`, …) y política de versionado | Alta |
| POC outbox + Kafka en Billing Fase 1 (ADR-0001) | Alta |
| Contract tests REST (Order–Restaurant) y consumer-driven tests Kafka | Media |
| Estándar correlation ID en REST headers y Kafka headers | Alta |
| Actualizar diagramas C4 con Rel(..., "Kafka") y DBs por servicio | Alta |
| Evaluar split Order/Kitchen solo tras métricas de carga cocina | Baja |

---

## 5. Trazabilidad

| Elemento | Referencia |
|----------|------------|
| Estilo migración | ADR-0001; NFR-08 PRD |
| Agregado pedido | PRD NFR-06; FSD UC-01, UC-02 |
| Pago async | Brief §A.4; PRD NFR-04; FSD UC-04 |
| Capabilities → servicios | PRD §3; Brief §A.3 |
| Anti-patrón shared DB | MASTER PROMPT; Richardson |
| IPC patterns | Richardson (message passing, outbox) |
| Casos de uso | FSD UC-01…UC-05 |

---

## 6. Resumen para implementación (C4 / equipos)

```txt
[Mobile/Web] --REST--> [API Gateway] --REST--> [Order Service] --> [Order DB]
                              |                    |
                              |                    +--REST--> [Restaurant Service] (sync, validación)
                              |                    +--REST--> [Consumer Service] (sync, perfil)
                              |
                              +--REST--> [Delivery Service] (tracking UC-05)

[Order Service] --outbox/Kafka--> [Billing Service] --> Stripe
              --outbox/Kafka--> [Notification Service] --> SendGrid/Twilio
              --outbox/Kafka--> [Delivery Service] (asignación UC-03)

[Monolito Legacy] <--ACL/Strangler--> [Gateway + Kafka bridge]
```

---

*Relacionado: ADR-0001. Entrada para `docs/diagrams/c4_container.mmd`.*
