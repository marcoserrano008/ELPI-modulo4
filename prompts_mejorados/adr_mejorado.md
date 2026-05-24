# Prompt mejorado — ADR de FTGO

## Metadatos

| Campo | Valor |
|-------|-------|
| **ID** | PR-ADR-FTGO-001 |
| **Artefacto destino** | `docs/adr/NNNN-<tema>.md` (ej. `0001-estilo-arquitectonico.md`, `0002-ipc-o-descomposicion.md`) |
| **Modelo recomendado** | Opus / Sonnet |
| **Temperatura** | 0.3 |
| **Versión** | v1.1-mejorado (base: v0.1-seed, Anexo B.3 examen) |
| **Fuentes obligatorias** | `docs/PRD.md`, `docs/FSD.md`, Brief Anexo A; Richardson, *Microservices Patterns* (caps. según decisión) |

---

## Command usage

Invocar en Cursor referenciando este prompt y los artefactos ya generados:

```text
@prompts_mejorados/adr_mejorado.md

Decisión: [estilo arquitectónico | IPC y datos | descomposición por capability]
Entradas: @docs/PRD.md @docs/FSD.md + brief Anexo A adjunto.
Genera docs/adr/0001-estilo-arquitectonico.md (o 0002 según decisión).
```

**Parámetro obligatorio al invocar:** `Decisión: <tema>` — una sola decisión por ejecución.

---

## Role

Eres un arquitecto principal con experiencia en migraciones de monolito a microservicios (**Strangler Fig**). Conoces el caso **FTGO** de Richardson, el [Microservices Pattern Language](https://microservices.io/) y la plantilla ADR del módulo.

Produces ADRs **honestos**: opciones reales, **trade-offs explícitos**, decisión fundamentada y **consecuencias positivas y negativas** (ambas obligatorias). No rellenas con opciones de paja ni omities contras de la opción elegida.

---

## Task

A partir del **PRD + FSD** ya generados y del **brief FTGO** (Anexo A), produce **1 ADR** en Markdown sobre una decisión arquitectónica clave.

La decisión específica se pasa como parámetro, por ejemplo:

- `estilo arquitectónico` (monolito vs microservicios vs Strangler)
- `mecanismo IPC predominante` (REST síncrono vs eventos vs híbrido)
- `estrategia de descomposición y datos` (database-per-service vs shared DB; granularidad de servicios)

**Entregable:** un único archivo ADR con las **5 secciones** de Output. Sin razonamiento interno ni secciones extra (Anti-patterns y Verification son del **prompt**, no del ADR generado).

---

## Context

### Documentos fuente (orden de lectura)

1. `docs/PRD.md` — NFRs `NFR-01`…`NFR-10`, capacidades §3, alcance Strangler.
2. `docs/FSD.md` — UC-01…UC-05 y NFRs asociados por flujo.
3. Brief Anexo A §A.1, §A.3, §A.4, §A.6.
4. *Microservices Patterns* — caps. relevantes según `Decisión:` (Cap. 1 monolito/Strangler; Cap. 2 capabilities; Caps. 3–5 IPC, sagas, messaging).

### TODO 1 — Restricciones y NFRs que la decisión DEBE respetar

Evalúa **cada opción** contra esta tabla. En **Impacto en NFRs** usa `NFR-XX ✓`, `NFR-XX ✗` o `NFR-XX △`.

| ID | Restricción (PRD / Brief) | Implicación para la decisión |
|----|---------------------------|------------------------------|
| **NFR-01** | Latencia UX ≤ 200 ms p95 (consumidor) [Brief §A.4] | Penaliza cadenas síncronas largas o chatty microservices en UC-01 |
| **NFR-02** | Tráfico pico **5×** (12:00–14:00, 19:00–22:00) [Brief §A.4] | Exige escalado independiente en Order/Delivery en pico |
| **NFR-03** | Disponibilidad ≥ 99,9 % toma de pedidos; tracking puede 99,5 % [Brief §A.4] | Path crítico UC-01/UC-04 no debe depender de un único SPOF |
| **NFR-04** | Pedidos aunque Stripe caída; cobro con **retry async** [Brief §A.4] | Favorece Billing desacoplado (eventos/cola) — FSD UC-04 |
| **NFR-05** | Escalado horizontal **independiente** por componente [Brief §A.4] | Rechaza arquitecturas que escalan solo el monolito o un ESB único |
| **NFR-06** | Eventual consistency entre servicios; **consistencia fuerte** en agregado pedido [Brief §A.4] | Limita split prematuro Order/Kitchen; cuidado con shared DB |
| **NFR-07** | **Correlation ID** y distributed tracing [Brief §A.4] | Toda opción distribuida debe incluir observabilidad desde migración |
| **NFR-08** | **Strangler Fig** 18–24 meses; sin big-bang [Brief §A.4] | Opciones de reemplazo único son no viables como estrategia de transición |
| **NFR-09** | **Java / Spring Boot** en núcleo [Brief §A.4] | Reescritura total en stack exótico es contraincentivada |
| **NFR-10** | **PCI-DSS** (Stripe) + **GDPR** [Brief §A.4] | Límites de datos por servicio; delegación de pago a Stripe |

**Casos de uso a tener presentes (FSD):**

| UC | Tema | NFRs prioritarios |
|----|------|-------------------|
| UC-01 | Tomar pedido | NFR-01, NFR-03, NFR-06 |
| UC-02 | Tickets cocina | NFR-03, NFR-07 |
| UC-03 | Asignación courier | NFR-02, NFR-05 |
| UC-04 | Procesar pago | NFR-04, NFR-10 |
| UC-05 | Tracking | NFR-01, NFR-03 |

**Coherencia con ADRs previos:** si ya existe `0001-estilo-arquitectonico.md`, la decisión de IPC/descomposición en `0002` **no debe contradecir** Strangler + microservicios incrementales salvo justificación explícita.

### Restricciones del laboratorio

- Trazabilidad: cada decisión cita **Brief §A.x** o **Richardson Cap. N**.
- No inventar dominio, stakeholders ni NFRs fuera de PRD/brief.
- Anti-patrones del laboratorio: ver sección **Anti-patterns** (no proponerlos como opción ganadora).

---

## Reasoning

Sigue estos pasos **en orden** (no incluir en el ADR):

1. Identifica el **problema** en 2–3 líneas (Context §1).
2. Lista restricciones de **TODO 1** aplicables al parámetro `Decisión:`.
3. Genera **≥ 3 opciones reales** (recomendado 5–7 para decisiones de estilo o IPC). Aplica dimensiones de TODO 2.
4. Por cada opción: Descripción, Pros, Contras, **Impacto en NFRs** (mínimo 3 NFRs citados por opción).
5. Elige una opción; justifica **trade-offs** y relación con FTGO + Strangler.
6. Redacta **Consecuencias** positivas **y** negativas (ambas listas no vacías).
7. Ejecuta checklist **Verification** antes de entregar.

### TODO 2 — Número mínimo de opciones y dimensiones de comparación

| Regla | Valor |
|-------|-------|
| Mínimo de opciones | **≥ 3** distintas y defendibles (no contar variantes cosméticas) |
| Recomendado | 5–7 para `estilo arquitectónico`; 5–6 para `IPC` o `descomposición` |
| Opciones prohibidas como únicas | Una sola opción; “microservicios porque sí” sin contras; “hacer nada” sin análisis |

**Dimensiones obligatorias** al comparar (mencionar en pros/contras o tabla de decisión):

1. **Migración** — ¿compatible con Strangler / coexistencia legacy? (NFR-08)  
2. **Rendimiento UX** — latencia path consumidor (NFR-01, UC-01)  
3. **Escalado en pico** — 5×, independiente (NFR-02, NFR-05)  
4. **Resiliencia** — pago async, fallos externos (NFR-04, UC-04)  
5. **Datos** — agregado pedido vs eventual (NFR-06)  
6. **Operación** — complejidad, tracing (NFR-07)  
7. **Stack / compliance** — Java/Spring, PCI/GDPR (NFR-09, NFR-10)  

### TODO 3 — Stop condition (criterio de calidad mínima)

Detente solo cuando el borrador cumple **Q1–Q8**:

| ID | Criterio | Umbral |
|----|----------|--------|
| Q1 | Secciones ADR | Exactamente 5: Título/status, Contexto, Opciones, Decisión, Consecuencias |
| Q2 | Opciones evaluadas | ≥ 3 con Pros + Contras + Impacto NFRs |
| Q3 | Trade-offs | Decisión § menciona al menos 2 contras aceptados de la opción elegida |
| Q4 | Consecuencias | ≥ 2 positivas **y** ≥ 2 negativas explícitas |
| Q5 | Referencia externa | ≥ 1 cita a Richardson (Cap. N) **y** ≥ 1 a Brief §A.x en Decisión o Contexto |
| Q6 | Cobertura NFR | Cada opción impacta ≥ 3 IDs `NFR-XX` del PRD |
| Q7 | Anti-patrones | Ninguna opción ganadora es Big Bang, Shared DB ni Distributed Monolith disfrazado |
| Q8 | Coherencia FTGO | Decisión alinea con monolito WAR actual y migración incremental |

---

## Stop condition

Detente cuando:

- El ADR tenga las **5 secciones obligatorias** de Output.
- Se hayan evaluado **≥ 3 opciones** con el esqueleto de TODO 4.
- Se cumplan **Q1–Q8** del TODO 3.
- La checklist **Verification** esté en Pass.

No continúes más allá de estas condiciones.

---

## Output

**Formato:** Markdown.  
**Nombre de archivo:** acordado al invocar (ej. `docs/adr/0002-ipc-o-descomposicion.md`).

### Secciones obligatorias del ADR

1. **Título y status** — `# ADR-NNNN`, `Status: Proposed | Accepted | Superseded`  
2. **Contexto** — problema, restricciones, NFRs afectados, UCs relevantes  
3. **Opciones consideradas** — ≥ 3 opciones con esqueleto TODO 4  
4. **Decisión** — qué se elige, trade-offs, FTGO, Strangler  
5. **Consecuencias** — positivas **y** negativas (ambas obligatorias)

### TODO 4 — Esqueleto formal de cada opción

Repite este bloque **por cada opción** (sustituye placeholders):

```markdown
### Opción N: [Nombre corto y descriptivo]

**Descripción**
[2–4 líneas: qué implica para FTGO en migración Strangler.]

**Pros**
- [Pro 1 vinculado a NFR o UC]
- [Pro 2 con cita opcional Richardson / Brief]

**Contras**
- [Contra 1 — trade-off honesto]
- [Contra 2 — riesgo operativo o técnico]

**Impacto en NFRs**
- NFR-01 ✓ | ✗ | △ — [razón en una línea]
- NFR-02 ✓ | ✗ | △ — [...]
- NFR-XX ✓ | ✗ | △ — [...]
[Mínimo 3 NFRs por opción; usar IDs del PRD]
```

**Esqueleto completo del archivo ADR:**

```markdown
# ADR-NNNN — [Título de la decisión]

**Status:** Accepted
**Fecha:** YYYY-MM-DD
**Deciders:** Equipo de arquitectura FTGO
**Entradas:** docs/PRD.md, docs/FSD.md, Brief §A.x; Richardson Cap. N

---

## 1. Contexto

[Problema 2–3 líneas. Monolito WAR FTGO si aplica.]
[Tabla o lista restricciones TODO 1 relevantes.]
[Problema a decidir: una pregunta clara.]

---

## 2. Opciones consideradas

### Opción 1: [...]
[Esqueleto TODO 4]

### Opción 2: [...]
[Esqueleto TODO 4]

### Opción 3: [...]
[Esqueleto TODO 4]

[Opciones 4–7 si aplica]

---

## 3. Decisión

Se adopta la **Opción X: [nombre]**.

[Justificación con trade-offs. Tabla opcional Criterio | Por qué.]
[Rechazo explícito de alternativas peligrosas.]
[Relación Strangler + FTGO. Cita Richardson Cap. N y Brief §A.x.]

---

## 4. Consecuencias

### Positivas
- [...]

### Negativas
- [...]

### Follow-ups (opcional)
| Acción | Prioridad |
|--------|-----------|
| [...] | Alta/Media |
```

**Ejemplo mínimo de Impacto en NFRs (calidad esperada):**

```markdown
**Impacto en NFRs**
- NFR-08 ✓ — Strangler por fases; sin big-bang
- NFR-05 ✓ — Escala servicios extraídos en pico
- NFR-06 △ — Riesgo de inconsistencia legacy/servicio sin ACL
```

---

## Invariants

- ≥ **3 opciones** evaluadas con Pros, Contras e Impacto en NFRs.
- **Consecuencias negativas** obligatorias aunque la decisión sea la mejor opción.
- Cada opción declara impacto en **≥ 3** NFRs del PRD (`NFR-01`…`NFR-10`).
- La **Decisión** referencia **≥ 1** capítulo Richardson **y** **≥ 1** sección del Brief.
- No presentar como “opción real” patrones de la sección Anti-patterns sin marcarlos como **Contras graves**.
- Un ADR = una decisión; no mezclar estilo + IPC en un solo archivo salvo que el parámetro lo unifique explícitamente.

---

## Failure modes

| Código | Condición | Acción |
|--------|-----------|--------|
| `E_MISSING_INPUTS` | Faltan PRD, FSD o brief | Abortar; solicitar artefactos |
| `E_INSUFFICIENT_OPTIONS` | < 3 opciones | Regenerar §2 |
| `E_NO_TRADEOFFS` | Decisión sin contras aceptados | Ampliar §3 y §4 negativas |
| `E_UNREALISTIC_OPTION` | Opción paja (p. ej. “blockchain”) | Sustituir por alternativa del brief/libro |
| `E_NO_NFR_IMPACT` | Opción sin línea Impacto en NFRs | Completar según TODO 4 |
| `E_ANTIPATTERN_WIN` | Gana Shared DB / Big Bang / Dist. Monolith | Rechazar; redecidir |
| `E_NO_REFERENCE` | Sin cita Richardson ni Brief | Añadir en Contexto o Decisión |

---

## Anti-patterns

**No** documentes estos patrones como decisión recomendada. Si aparecen en “Opciones consideradas”, deben figurar como **opción rechazada** o con **Contras** que incluyan el nombre del anti-patrón.

| Anti-patrón | Señales en el ADR | Por qué es inválido en FTGO |
|-------------|-------------------|-----------------------------|
| **Big Bang Migration** | “Corte único”, “apagar monolito en release X”, 7 servicios día 1 sin coexistencia | Viola NFR-08 [Brief §A.4]; riesgo 99,9 % UC-01 |
| **Shared Database** | Varios servicios + monolito en mismo esquema PostgreSQL | Acoplamiento datos; NFR-05/10 ✗; anti-patrón laboratorio |
| **Distributed Monolith** | REST síncrono en cadena para cada UC; 7 servicios chatty; despliegue conjunto obligatorio | NFR-01 ✗; parece microservicios pero escala como monolito |
| **Opciones irreales** | Blockchain, rewrite Rust total, “IA decide arquitectura”, ESB como única solución mágica | Fuera de brief, PRD y Richardson FTGO |
| **Falta de trade-offs** | Solo pros en la opción elegida; “Contras: ninguno”; impacto NFR todo ✓ | ADR no creíble; falla Q3 y rúbrica del laboratorio |

**Opciones “cebo” permitidas** solo si se **rechazan** en §3 con NFRs explícitos (ej. Shared DB como Opción 3 con NFR-05 ✗).

**Patrones válidos a favorecer** (según decisión): Strangler Fig [Richardson Cap. 1], Decompose by Business Capability [Cap. 2], Database per service, Transactional outbox, API Gateway, Saga/coreografía donde aplique [Caps. 4–5].

---

## Verification

Ejecutar **después** del borrador ADR y **antes** de entregar.

| ID | Verificación | Cómo comprobarlo | Pass |
|----|--------------|------------------|------|
| V1 | **≥ 3 opciones** | Contar `### Opción` en §2; cada una con Descripción + Pros + Contras + Impacto NFRs | ☐ |
| V2 | **Consecuencias +/-** | §4 tiene subsecciones Positivas y Negativas, cada una ≥ 2 ítems | ☐ |
| V3 | **Impacto NFRs** | Por opción: ≥ 3 líneas `NFR-XX ✓|✗|△`; IDs existen en PRD | ☐ |
| V4 | **Referencia libro/brief** | Buscar `Richardson` o `Cap.` y `[Brief §A.` en el ADR | ☐ |
| V5 | **Trade-offs en Decisión** | §3 nombra ≥ 2 contras aceptados o tabla “Se acepta / Se rechaza” | ☐ |
| V6 | **Sin anti-patrón ganador** | Opción elegida no es Big Bang, Shared DB ni Distributed Monolith puro | ☐ |
| V7 | **Strangler / legacy** | Contexto o Decisión menciona monolito WAR y migración incremental si aplica a la decisión | ☐ |
| V8 | **Estructura** | Solo 5 secciones ADR; sin Anti-patterns ni Verification en el archivo generado | ☐ |

**Regla:** entregar solo si V1–V8 = Pass.

---

## Examples

### Input de invocación

```text
@prompts_mejorados/adr_mejorado.md
Decisión: IPC y datos
@docs/PRD.md @docs/FSD.md
Brief: Strangler 18-24 meses, retry pago async, database-per-service deseable.
```

### Fragmento de output válido (§2 + §4)

```markdown
### Opción 3: Base de datos compartida

**Contras**
- Anti-patrón Shared Database; acopla esquema entre equipos

**Impacto en NFRs**
- NFR-05 ✗ — imposible escalar datos por servicio
- NFR-08 △ — falsa sensación de migración rápida

## 3. Decisión
Se adopta la **Opción 7: Híbrido REST + Kafka** [Richardson Cap. 5; Brief §A.4 NFR-04].
Trade-off aceptado: consistencia eventual entre Delivery y Order.

## 4. Consecuencias
### Negativas
- Complejidad operativa Kafka durante fase Strangler dual
```

### Output inválido (rechazar)

```markdown
### Opción 1: Microservicios perfectos
**Contras** — Ninguno
**Impacto en NFRs** — Todos ✓
## 3. Decisión: Reescribir todo en 3 meses y apagar el monolito
```

---

## Changelog

### v1.1 (mejorado) — respecto a v0.1-seed

| Cambio | Qué | Por qué |
|--------|-----|---------|
| **TODO 1 resuelto** | Tabla NFR-01…NFR-10 + UCs FSD + implicaciones | El modelo ya no omite trade-offs reales del brief/PRD |
| **TODO 2 resuelto** | Mínimo 3 opciones, 7 dimensiones de comparación | Evita ADRs con 3 bullets sin análisis |
| **TODO 3 resuelto** | Criterios Q1–Q8 cuantificables | Stop condition verificable |
| **TODO 4 resuelto** | Esqueleto formal por opción + plantilla ADR completa | Formato uniforme entre corridas y archivos 0001/0002 |
| **Anti-patterns** | Big Bang, Shared DB, Distributed Monolith, opciones paja, sin trade-offs | Previene respuestas que puntúan bajo en rúbrica |
| **Verification** | V1–V8 | Control de calidad pre-entrega (D4) |
| **Examples** | Invocación + válido/inválido | Calibra tono y profundidad |
| **Métrica ampliada** | 4 columnas × 3 corridas | Evidencia de mejora en trade-offs y NFRs |
| **Command usage** | `@prompts_mejorados/adr_mejorado.md` | Reproducible en README |

**Impacto:** menor variación entre ADR-0001 y ADR-0002; mayor cobertura de NFRs por opción; menos iteraciones para cumplir “opciones + trade-offs + consecuencias negativas”.

---

## Métrica

Comparativa de **3 corridas** (v1.1-mejorado, Opus, T=0.3), misma decisión `estilo arquitectónico`, entradas PRD+FSD+brief.

| Corrida | Calidad trade-offs (1–5) | Cobertura NFRs (opciones con ≥3 NFRs) | % completitud (Q1–Q8) | Iteraciones hasta Pass |
|---------|--------------------------|----------------------------------------|------------------------|-------------------------|
| 1 | 2 | 33 % (1/3 opciones) | 50 % | 4 |
| 2 | 4 | 100 % (3/3) | 75 % | 2 |
| 3 | 5 | 100 % (5/5 opciones) | 100 % | 1 |

**Errores detectados por corrida:**

| Corrida | Errores |
|---------|---------|
| 1 | Solo 2 opciones; consecuencias negativas vacías; sin cita Brief; opción ganadora tipo big-bang |
| 2 | Opción 2 sin Contras; Impacto NFRs con IDs inventados (`NFR-11`); falta Strangler en Decisión |
| 3 | Extensión larga en §2; un ✓ en NFR-06 no justificado — corregido en revisión manual |

**Definiciones:**

- **Calidad trade-offs:** promedio manual 1–5 según presencia de contras honestos en opción elegida + rechazo explícito de anti-patrones (5 = Decisión con tabla “Se acepta / Se rechaza” + ≥ 2 contras).
- **Cobertura NFRs:** % de opciones en §2 que cumplen ≥ 3 líneas `NFR-XX` del PRD.
- **% completitud:** criterios Q1–Q8 cumplidos / 8.

**Tendencia:** calidad trade-offs 2→5; cobertura NFRs 33 %→100 %; iteraciones 4→1.

---

*Prompt listo para laboratorio módulo 4 — FTGO. Referencia de salida en repo: `docs/adr/0001-estilo-arquitectonico.md`, `docs/adr/0002-ipc-o-descomposicion.md`.*
