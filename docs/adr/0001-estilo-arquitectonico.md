# ADR-0001 — Estilo arquitectónico objetivo para FTGO

**Status:** Accepted  
**Fecha:** 2026-05-24  
**Deciders:** Equipo de arquitectura FTGO  
**Entradas:** [docs/PRD.md](../PRD.md), [docs/FSD.md](../FSD.md), Brief Anexo A §A.1, §A.4; Richardson, *Microservices Patterns* Cap. 1 (Monolith hell, Strangler Fig)

---

## 1. Contexto

FTGO opera como **monolito Java WAR** con síntomas de *monolith hell* [Brief §A.1; Richardson Cap. 1]: builds lentos, escalado conflictivo, acoplamiento de fallos y equipos bloqueados. La dirección exige una **arquitectura objetivo** que soporte crecimiento sin detener el negocio.

Los cinco casos de uso del FSD (toma de pedido, tickets cocina, asignación courier, pago con retry, tracking) atraviesan **siete capacidades de negocio** [PRD §3] con picos de **5×** tráfico [NFR-02], latencia **≤ 200 ms p95** en UX consumidor [NFR-01] y disponibilidad **99,9 %** en toma de pedidos [NFR-03]. La migración debe ser **incremental (Strangler Fig, 18–24 meses)** [NFR-08; Brief §A.4], sin big-bang, reutilizando **Java/Spring Boot** en el núcleo [NFR-09] y cumpliendo **PCI-DSS/GDPR** vía delegación y límites de datos [NFR-10].

**Problema a decidir:** ¿Cuál es el **estilo arquitectónico objetivo** (mantener monolito, modularizar, microservicios de golpe o migración gradual) que mejor equilibra NFRs, riesgo operativo y el estado actual de FTGO?

**Restricciones que la decisión debe respetar:**

| ID | Restricción | Implicación |
|----|-------------|-------------|
| NFR-08 | Strangler Fig, no reemplazo único | Descarta big-bang como estrategia de transición |
| NFR-02, NFR-05 | Pico 5×, escalado independiente | Requiere componentes desacoplables en runtime |
| NFR-01, NFR-03 | Latencia y disponibilidad del pedido | El path UC-01/UC-04 no puede depender de una red frágil sin diseño |
| NFR-04 | Pago con retry async | Favorece desacoplar Billing del path síncrono crítico |
| NFR-06 | Consistencia fuerte en agregado pedido | Limita fragmentación prematura del dominio Order |
| NFR-07 | Correlation ID / tracing | Exige observabilidad cross-component desde fase 1 de extracción |
| NFR-09 | Java/Spring en core | Penaliza reescritura total en otro stack |

---

## 2. Opciones consideradas

### Opción 1: Mantener monolito legacy sin cambio estructural

**Descripción**  
Continuar evolucionando el WAR único: parches, escalado vertical del cluster y optimizaciones locales. No hay arquitectura objetivo de microservicios; solo mantenimiento.

**Pros**

- Cero costo de migración a corto plazo; un solo despliegue y una BD compartida.
- Consistencia transaccional trivial dentro del monolito [NFR-06 ✓ en un solo proceso].
- Equipo no aprende operación distribuida de inmediato.

**Contras**

- No resuelve escalado conflictivo en pico 5× [NFR-02 ✗, NFR-05 ✗].
- Builds y releases siguen lentos; aislamiento de fallos nulo [Richardson Cap. 1].
- Incumple la decisión de negocio de migrar [Brief §A.1].

**Impacto en NFRs**

- NFR-01 ✗ (degradación bajo carga en módulos acoplados)
- NFR-02 ✗
- NFR-05 ✗
- NFR-08 ✗ (no hay plan de Strangler)
- NFR-07 △ (tracing posible pero en un solo artefacto sin límites claros)

---

### Opción 2: Reescritura Big Bang a microservicios

**Descripción**  
Detener features en el monolito, diseñar el landscape completo (p. ej. siete microservicios por capability) y cortar tráfico al nuevo sistema en un release mayor.

**Pros**

- Arquitectura “limpia” desde día cero; sin deuda de coexistencia legacy/nuevo.
- Escalado independiente por servicio una vez terminado [NFR-05 ✓].
- Alineación directa con Cap. 2 (business capabilities) [Richardson Cap. 2].

**Contras**

- Alto riesgo: 18–24 meses sin entregar valor incremental; ventana de fallo masiva.
- Violación explícita de NFR-08 y anti-patrón del laboratorio [Brief §A.4].
- Doble costo (mantener monolito + construir paralelo) hasta el corte.
- Retraso en UC críticos (pedido, pago) expone ingresos [NFR-03 ✗ durante transición].

**Impacto en NFRs**

- NFR-08 ✗
- NFR-03 ✗ (riesgo en cutover)
- NFR-01 △ (posible al final, no durante migración)
- NFR-09 △ (reescritura puede abandonar Spring en algunos equipos)

---

### Opción 3: Monolito modular (refactor interno sin distribución)

**Descripción**  
Reorganizar el WAR en módulos Maven/Gradle con límites por capability (Consumer, Order, Delivery, etc.), APIs internas y datos aún en esquema compartido, **sin** procesos separados ni redes entre módulos.

**Pros**

- Mejora mantenibilidad y prepara extracción futura [Richardson — modular monolith].
- Un despliegue: latencia y consistencia favorables [NFR-01 ✓, NFR-06 ✓].
- Compatible con Java/Spring existente [NFR-09 ✓].
- Bajo riesgo operativo vs microservicios distribuidos.

**Contras**

- **No** cumple escalado horizontal independiente por capability [NFR-05 ✗]: sigue un solo runtime escalado en bloque.
- Fallos en un módulo pueden tumbar todo el WAR [NFR-03 △].
- No satisface el mandato de microservicios de la dirección [Brief §A.1].
- Strangler hacia “servicios” requiere un segundo salto costoso.

**Impacto en NFRs**

- NFR-05 ✗
- NFR-02 ✗
- NFR-08 △ (mejora código, no migración runtime)
- NFR-01 ✓
- NFR-06 ✓

---

### Opción 4: Microservicios finos — una capability = un servicio (7 desde fase inicial)

**Descripción**  
Definir desde el inicio siete microservicios alineados a las siete capacidades del PRD [PRD §3], cada uno con BD propia, comunicación REST/eventos entre todos.

**Pros**

- Máximo aislamiento de despliegue y escalado por capability [NFR-05 ✓, NFR-02 ✓].
- Límites claros para GDPR/PCI por servicio [NFR-10 ✓].
- Mapeo directo a diagramas C4 y al Cap. 2 del libro.

**Contras**

- **Distributed monolith** si se extraen todos a la vez sin madurez operativa (chatty REST, sagas everywhere).
- Operación compleja (7 pipelines, 7 BDs) antes de validar valor [NFR-08 ✗ si se interpreta como “día 1”].
- Latencia en UC-01: orquestación síncrona multi-servicio puede violar NFR-01 [NFR-01 ✗ sin diseño cuidadoso].
- Consistencia del pedido fragmentada entre servicios [NFR-06 ✗ sin agregado bien definido].

**Impacto en NFRs**

- NFR-05 ✓
- NFR-02 ✓
- NFR-01 ✗ (riesgo alto en path síncrono)
- NFR-06 ✗ (sin diseño de agregado)
- NFR-08 ✗ (contradice extracción gradual si se despliegan los 7 juntos)

---

### Opción 5: Arquitectura orientada a servicios (SOA) con ESB central

**Descripción**  
Introducir un **Enterprise Service Bus** (p. ej. integración vía cola + transformaciones centralizadas) que medie todas las capacidades; el monolito se descompone en “servicios” expuestos al bus.

**Pros**

- Desacoplamiento de integraciones con Stripe, mapas y notificaciones [NFR-04 △].
- Patrón familiar en empresas Java legacy.
- Punto único de observabilidad [NFR-07 △].

**Contras**

- ESB como **cuello de botella** y single point of failure [NFR-03 ✗].
- Contradice escalado independiente [NFR-05 ✗]: escala el bus, no cada dominio.
- Acoplamiento al contrato del bus → anti-patrón “smart pipes, dumb endpoints”.
- No coincide con el estilo recomendado en *Microservices Patterns* para FTGO.

**Impacto en NFRs**

- NFR-05 ✗
- NFR-03 ✗
- NFR-01 ✗ (latencia adicional en ESB)
- NFR-08 △ (puede coexistir con legacy pero centraliza riesgo)

---

### Opción 6: Microservicios coarse-grained (3–4 dominios) sin plan de migración explícito

**Descripción**  
Partir el sistema en pocos servicios grandes (p. ej. **Order+Kitchen**, **Delivery**, **Billing**, **Consumer/Restaurant**) y reemplazar el monolito por fases grandes sin patrón Strangler formal en el perímetro.

**Pros**

- Menos servicios que la opción 4 → menor overhead operativo inicial.
- Mejor chance de consistencia en agregado Order+Kitchen [NFR-06 ✓].
- Escalado parcial [NFR-05 ✓] en Delivery y Order.

**Contras**

- Sin **Strangler** en el edge (API gateway / routing por ruta), el cutover por dominio sigue siendo “mini big-bang” por bloque.
- Servicios gruesos pueden recrear monolito distribuido [anti-patrón].
- Riesgo de arrastrar módulos legacy enteros a cada “servicio” [NFR-08 △].

**Impacto en NFRs**

- NFR-05 ✓
- NFR-06 ✓ (si Order+Kitchen comparten agregado)
- NFR-08 △ (depende de enrutamiento gradual)
- NFR-07 ✓
- NFR-01 △

---

### Opción 7: Strangler Fig + microservicios incrementales (extracción por capability priorizada)

**Descripción**  
Mantener el **monolito WAR en producción** y extraer capacidades a microservicios **Java/Spring Boot** de forma incremental: proxy/API gateway enruta tráfico nuevo o por ruta hacia servicios extraídos; el legacy se “estrangula” módulo a módulo en 18–24 meses [Richardson — Strangler Fig application; Brief §A.4].

Fases típicas alineadas al FSD/PRD:

1. **Fase 0:** observabilidad (correlation ID), gateway, CI por servicio.
2. **Fase 1:** Notification + Billing (async, NFR-04) — bajo acoplamiento al path UC-01.
3. **Fase 2:** Order Taking (+ agregado pedido fuerte) — UC-01, UC-04.
4. **Fase 3:** Order Fulfillment / Kitchen — UC-02.
5. **Fase 4:** Delivery + tracking — UC-03, UC-05.
6. **Fase 5:** Consumer y Restaurant — catálogo y perfiles.

No se despliegan siete servicios el día 1; el **número final** de servicios se afina en ADR-0002 (IPC/descomposición).

**Pros**

- Cumple mandato de migración y NFR-08 [NFR-08 ✓].
- Valor entregado por fase; rollback por ruta en gateway.
- Escala solo lo extraído (p. ej. Delivery en pico) [NFR-02 ✓, NFR-05 ✓].
- Permite cola de retry de pago sin bloquear UC-01 [NFR-04 ✓].
- Reutiliza Spring y conocimiento del equipo [NFR-09 ✓].

**Contras**

- **Complejidad dual** legacy + microservicios durante años (dos modelos de despliegue, datos duplicados temporalmente).
- Riesgo de **datos inconsistentes** entre monolito y servicio si no hay anti-corruption layer [NFR-06 △].
- Inversión en gateway, tracing distribuido y pruebas de contrato [NFR-07 — requiere disciplina].
- Equipo debe operar producción híbrida (curva de aprendizaje).

**Impacto en NFRs**

- NFR-08 ✓
- NFR-02 ✓
- NFR-05 ✓ (progresivo)
- NFR-04 ✓
- NFR-09 ✓
- NFR-01 ✓ (si Order se extrae con API síncrona optimizada y el resto async)
- NFR-03 ✓ (pedido sigue en monolito hasta Fase 2 con fallback)
- NFR-06 △ (requiere ACL y sincronización de agregado pedido)
- NFR-07 ✓ (con estándar desde Fase 0)
- NFR-10 ✓ (Billing/Consumer aislados en fases tempranas)

---

## 3. Decisión

Se adopta la **Opción 7: Strangler Fig + microservicios incrementales** como estilo arquitectónico **objetivo** de FTGO.

**Justificación (trade-offs principales)**

| Criterio | Por qué Opción 7 |
|----------|------------------|
| Negocio / brief | La dirección ya decidió migrar con Strangler [Brief §A.1, §A.4]; Opciones 1 y 3 no cumplen el objetivo; Opción 2 es inaceptable en riesgo. |
| NFR-08 | Única opción que hace de la migración incremental un **requisito de arquitectura**, no un apéndice. |
| NFR-02, NFR-05 | Permite escalar Delivery y Order sin escalar el WAR completo, a diferencia de 1 y 3. |
| NFR-01, NFR-06 | Evita el “día 1 con siete servicios” (Opción 4) que penaliza latencia y consistencia del pedido; el agregado Order se extrae en fase dedicada con diseño explícito. |
| FSD | Los UC-01…05 se pueden enrutar gradualmente (p. ej. UC-04 Billing async en Fase 1 sin reescribir todo el monolito). |
| Richardson | Patrón documentado para evolucionar monolitos (Cap. 1); alineado con FTGO case study [repositorio ftgo-application]. |

**Qué se rechaza explícitamente**

- **Big Bang (Opción 2)** — viola NFR-08 y anti-patrón del laboratorio.
- **Monolito puro (Opción 1)** — no alcanza arquitectura objetivo.
- **Siete microservicios día 1 (Opción 4)** — riesgo de distributed monolith y NFR-01/06.
- **ESB central (Opción 5)** — no escala con NFR-05 ni con el estilo del libro para FTGO.

La **Opción 6** se considera subconjunto válido de la 7 si cada dominio coarse-grained se extrae **con enrutamiento Strangler**; sin Strangler formal, no se adopta.

**Relación con FTGO y ADR-0002**  
Este ADR fija el **estilo y la estrategia de transición**. ADR-0002 definirá **IPC** (REST vs eventos/Kafka), **database-per-service** y granularidad final de servicios, coherente con las fases anteriores.

---

## 4. Consecuencias

### Positivas

- Migración **acotada en riesgo**: tráfico conmutable por rutas; el negocio sigue operando si una extracción falla.
- Alineación con **PRD, FSD y brief** sin inventar dominio nuevo.
- Habilita cumplir **NFR-02, NFR-04, NFR-05, NFR-08, NFR-09** de forma progresiva.
- Equipos pueden especializarse por capability a medida que se extrae (Order, Delivery, Billing).
- Base para diagramas C4: contenedor **Sistema Legacy** + **FTGO Platform** en coexistencia [entrada a `c4_context.mmd` / `c4_container.mmd`].

### Negativas

- **Período híbrido prolongado** (18–24 meses): coste operativo dual, debugging más difícil entre WAR y servicios.
- Necesidad de **anti-corruption layers**, sincronización de datos y pruebas de regresión en cada fase — sin ello, NFR-06 se degrada.
- Riesgo de **deuda si se posterga** el apagado de módulos legacy (“Strangler eterno”).
- Requiere inversión temprana en **API gateway, observabilidad (NFR-07)** y cultura DevOps antes de que el primer microservicio aporte ROI.
- Documentación y contratos deben versionarse para no romper consumidores móviles durante el enrutamiento.

### Follow-ups

| Acción | Responsable | ADR / artefacto |
|--------|-------------|-----------------|
| Definir IPC y descomposición por servicio | Arquitectura | ADR-0002 |
| Priorizar Fase 1 (Notification + Billing) con POC de cola retry | Equipo Order/Billing | — |
| Establecer estándar correlation ID en gateway y monolito | Plataforma | NFR-07 |
| Actualizar diagramas C4 con legacy + servicios extraídos | Arquitectura | `docs/diagrams/` |

---

## 5. Trazabilidad

| Elemento | Referencia |
|----------|------------|
| Problema monolito | [Brief §A.1]; Richardson Cap. 1 |
| Strangler Fig | [Brief §A.4]; Richardson Cap. 1; NFR-08 PRD |
| Capabilities | PRD §3; Richardson Cap. 2 |
| Casos de uso | FSD UC-01…UC-05 |
| NFRs evaluados | PRD NFR-01…NFR-10 |

---

*Supersede: ninguno. Relacionado: ADR-0002 (IPC / descomposición).*
