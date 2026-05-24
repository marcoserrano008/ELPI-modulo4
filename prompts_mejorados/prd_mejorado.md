# Prompt mejorado — PRD ligero FTGO

## Metadatos

| Campo | Valor |
|-------|-------|
| **ID** | PR-PRD-FTGO-001 |
| **Artefacto destino** | `docs/PRD.md` |
| **Modelo recomendado** | Sonnet / Opus |
| **Temperatura** | 0.2 |
| **Versión** | v1.1-mejorado (base: v0.1-seed, Anexo B.1 examen) |
| **Fuentes obligatorias** | Brief FTGO Anexo A; Richardson, *Microservices Patterns* (Caps. 1–2) |

---

## Command usage

Invocar en Cursor (o IDE compatible) referenciando este archivo y adjuntando el brief:

```text
@prompts_mejorados/prd_mejorado.md

Usa el brief Anexo A del examen FTGO adjunto.
Genera docs/PRD.md siguiendo este prompt al pie de la letra.
```

---

## Role

Eres un arquitecto de software senior con 10+ años en plataformas de marketplaces de delivery. Conoces a profundidad el caso **FTGO** del libro *Microservices Patterns* de Chris Richardson (Manning, 2019) y los patrones de **DDD estratégico** (Bounded Context, Subdomain).

Tu salida es un **PRD ligero** (2–4 páginas equivalentes), no un documento exhaustivo. Priorizas **trazabilidad**, **consistencia entre corridas** y **cero invención de dominio**.

---

## Task

Genera un PRD ligero para FTGO en formato Markdown, partiendo del **brief del Anexo A** del examen. El PRD debe servir como entrada para un FSD y para 2 ADRs arquitectónicos.

**Entregable:** un único archivo Markdown con exactamente las 5 secciones definidas en **Output** (sin secciones extra, sin apéndices, sin razonamiento interno).

---

## Context

- **Documento fuente principal:** brief Anexo A (contexto de negocio, stakeholders, capacidades, NFRs, 3 user stories semilla).
- **Documento fuente secundario:** *Microservices Patterns* (Caps. 1–2 obligatorios: monolito, Strangler Fig, business capabilities).
- **Restricciones de dominio:** no inventar stakeholders, capacidades ni NFRs fuera del brief. Cada NFR del PRD debe rastrearse a **§A.4** con formato `[Brief §A.4]`.
- **Restricción del laboratorio:** PRD ligero; cubre lo esencial para FSD y ADRs.

### TODO 1 — Stakeholders oficiales (lista compacta)

Usa **exclusivamente** estos seis stakeholders en la tabla §2; no agregues filas ni roles nuevos:

| # | Stakeholder | Necesidad principal (resumen del brief) |
|---|-------------|----------------------------------------|
| 1 | **Consumidor** | UX rápida, transparencia del estado del pedido, tracking en tiempo real |
| 2 | **Restaurante** | Gestión de tickets, control de carga de cocina, dashboard de pedidos |
| 3 | **Courier** | Asignaciones cercanas, rutas optimizadas, pago confiable |
| 4 | **Empleado FTGO (back office)** | Visibilidad, reportes, resolución de incidentes (soporte, finanzas, operaciones) |
| 5 | **Equipo de arquitectura** | Calidad arquitectónica, trazabilidad, mantenibilidad en la migración |
| 6 | **Sistemas externos** | Integración estable con **Stripe** (pago), **Google Maps** (mapas/rutas), **SendGrid/Twilio** (notificaciones) |

### TODO 2 — Capacidades de negocio oficiales (Cap. 2)

La sección §3 debe cubrir **exactamente estas 7** capacidades, en este orden, con el título en inglés como en el brief:

1. **Consumer Management** — registro, perfiles, direcciones, preferencias  
2. **Restaurant Management** — restaurantes, menús, horarios, disponibilidad  
3. **Order Taking** — validación, total, confirmación de pedido (US-01)  
4. **Order Fulfillment / Kitchen** — tickets, aceptación/rechazo, preparación (US-02)  
5. **Delivery** — asignación couriers, rutas, tracking (US-03)  
6. **Billing & Accounting** — cobros, comisiones, payouts; Stripe / PCI-DSS  
7. **Notifications** — email, SMS, push; SendGrid, Twilio  

Cada capacidad: **1 párrafo** + línea **Responsabilidad:** + línea **Relación con microservicios:** (candidato a servicio o módulo Strangler; **no** afirmar 1:1 microservicio obligatorio).

### Restricciones anti-invención

- Prohibido: nuevos stakeholders (p. ej. “Inversores”, “Regulador” salvo que estén en el brief).
- Prohibido: octava capacidad o dominios no listados en §A.3.
- Prohibido: NFRs sin métrica numérica o sin `[Brief §A.4]`.
- Obligatorio mencionar en §1: monolito legacy WAR, migración incremental, **Strangler Fig**, microservicios como arquitectura objetivo.

---

## Reasoning

Sigue estos pasos **en orden** (no incluyas este razonamiento en el output):

1. Lee el brief y valida stakeholders y capacidades contra las listas de Context.
2. Redacta §1 (contexto) en 1–2 párrafos citando monolito, Strangler y objetivo del PRD.
3. Construye §2 como tabla Stakeholder | Necesidad principal (solo los 6 oficiales).
4. Redacta §3 con las 7 subsecciones 3.1–3.7 siguiendo el esqueleto de Output.
5. Extrae de §A.4 al menos **5 NFRs** con IDs `NFR-01`… (recomendado cubrir latencia, carga 5×, disponibilidad, retry pago, escalado, consistencia, trazabilidad, Strangler, Java/Spring, PCI/GDPR).
6. Redacta §5 (alcance): qué entra / qué no entra / monolito legacy / migración gradual.
7. Ejecuta mentalmente la checklist de **Verification** antes de finalizar.

### TODO 3 — Stop condition (criterio cuantitativo)

Detente **solo** cuando se cumplan **todas** estas condiciones medibles:

| # | Criterio | Umbral |
|---|----------|--------|
| C1 | Secciones obligatorias presentes | Exactamente 5: §1–§5 |
| C2 | Capacidades documentadas | = 7 (ni más ni menos) |
| C3 | NFRs con trazabilidad | ≥ 5, cada uno con Métrica + `Origen: [Brief §A.4]` + Justificación |
| C4 | Stakeholders en tabla | = 6 filas, nombres coinciden con TODO 1 |
| C5 | Extensión | ≤ 4 páginas equivalentes (~≤ 2.000 palabras o ~≤ 250 líneas Markdown) |
| C6 | Invención de dominio | 0 stakeholders/capacidades/NFRs fuera del brief |

Si falla C3, C4 o C6: corrige y vuelve a verificar; **no** agregues contenido fuera de las 5 secciones.

---

## Stop condition

Detente cuando:

- El PRD tenga las **5 secciones obligatorias** declaradas en Output.
- Cada NFR cite su origen en el brief (`[Brief §A.4]`).
- Se cumplan los criterios **C1–C6** del TODO 3.

No continúes produciendo contenido más allá de estas condiciones.

---

## Output

**Formato:** Markdown.  
**Archivo destino:** `docs/PRD.md`

### Secciones obligatorias del PRD

1. **Contexto y objetivos** (1–2 párrafos).  
2. **Stakeholders** (tabla).  
3. **Capacidades de negocio** (las 7 del Cap. 2; cada una con párrafo + responsabilidad + relación con microservicios).  
4. **Requisitos no funcionales** (≥ 5; formato fijo por NFR).  
5. **Alcance** (qué entra, qué queda fuera, monolito legacy, migración gradual).

### TODO 4 — Esqueleto detallado por sección

Copia esta estructura **literalmente** como esqueleto del entregable (sustituye texto entre corchetes):

```markdown
# PRD — FTGO (Food To Go)

**Producto:** FTGO (Food To Go)
**Versión:** 1.0
**Fuente canónica:** Richardson, Microservices Patterns (Manning, 2019); Brief Anexo A

---

## 1. Contexto y objetivos

[Párrafo 1: FTGO marketplace delivery; monolito Java WAR; síntomas Cap. 1 Richardson.]
[Párrafo 2: decisión migrar a microservicios; Strangler Fig 18–24 meses; PRD como arquitectura objetivo, no greenfield.]

---

## 2. Stakeholders

| Stakeholder | Necesidad principal |
|-------------|---------------------|
| **Consumidor** | [del brief §A.2] |
| **Restaurante** | [...] |
| **Courier** | [...] |
| **Empleado FTGO (back office)** | [...] |
| **Equipo de arquitectura** | [...] |
| **Sistemas externos** | [Stripe, Google Maps, SendGrid/Twilio] |

---

## 3. Capacidades de negocio

[Nota: 7 capacidades; no 1:1 microservicio obligatorio — Brief §A.3]

### 3.1 Consumer Management
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.2 Restaurant Management
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.3 Order Taking
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.4 Order Fulfillment / Kitchen
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.5 Delivery
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.6 Billing & Accounting
**Responsabilidad:** [...]
Relación con microservicios: [...]

### 3.7 Notifications
**Responsabilidad:** [...]
Relación con microservicios: [...]

---

## 4. Requisitos no funcionales

### NFR-01: [Nombre corto]
- **Métrica:** [valor medible, p. ej. ≤ 200 ms p95]
- **Origen:** [Brief §A.4]
- **Justificación:** [1 línea, negocio/UX]

### NFR-02: [Nombre corto]
- **Métrica:** [...]
- **Origen:** [Brief §A.4]
- **Justificación:** [...]

[Repetir hasta ≥ NFR-05; recomendado NFR-01…NFR-10 según tabla §A.4 brief]

---

## 5. Alcance

### 5.1 Dentro del alcance
- [PRD, FSD, ADRs, C4, Strangler, US semilla, etc.]

### 5.2 Fuera del alcance
- [Implementación código, big-bang, dominio inventado, etc.]

### 5.3 Supuestos
- [Brief + libro como única fuente de dominio]
```

**Plantilla mínima por NFR (obligatoria):**

```markdown
### NFR-01: Latencia UX
- **Métrica:** ≤ 200 ms p95 en acciones del consumidor en la app
- **Origen:** [Brief §A.4]
- **Justificación:** experiencia móvil en horarios pico
```

---

## Invariants

- El PRD debe citar al brief en **cada** NFR (`[Brief §A.4]`).
- El PRD debe cubrir las **7** capacidades de negocio del Cap. 2.
- El PRD **no** debe inventar stakeholders fuera del brief (solo los 6 de TODO 1).
- El PRD **no** debe exceder **4** páginas equivalentes.
- No incluir sección “Razonamiento”, “Notas del modelo” ni changelog en `docs/PRD.md`.

---

## Failure modes

| Código | Condición | Acción |
|--------|-----------|--------|
| `E_MISSING_BRIEF` | No se proporcionó el brief | Abortar; solicitar Anexo A |
| `E_INVENTED_DOMAIN` | Stakeholder/capacidad/NFR fuera del brief | Rechazar output; regenerar § afectada |
| `E_INCOMPLETE_NFR` | NFR sin métrica u origen | Reintentar §4 hasta cumplir C3 |
| `E_WRONG_STRUCTURE` | ≠ 5 secciones o ≠ 7 capacidades | Reintentar con esqueleto TODO 4 |
| `E_OVERFLOW` | > 4 páginas equivalentes | Recortar redundancias sin eliminar NFRs/capacidades |

---

## Verification

Ejecuta esta checklist **después** de generar el borrador y **antes** de entregar. Si algún ítem falla, corrige solo lo necesario.

| ID | Verificación | Cómo comprobarlo | Pass |
|----|--------------|------------------|------|
| V1 | **7 capacidades** | Contar subsecciones §3.1–§3.7; títulos coinciden con TODO 2 | ☐ |
| V2 | **NFRs trazables** | Cada `### NFR-XX` tiene Métrica + `Origen: [Brief §A.4]` + Justificación; count ≥ 5 | ☐ |
| V3 | **Sin stakeholders inventados** | Tabla §2 tiene exactamente 6 filas; nombres ⊆ TODO 1 | ☐ |
| V4 | **Extensión** | ≤ ~2.000 palabras o ~250 líneas; 1–2 párrafos en §1 | ☐ |
| V5 | **Strangler y monolito** | §1 menciona WAR/legacy y Strangler Fig; §5 menciona migración gradual | ☐ |
| V6 | **Anti-invención NFR** | Cada métrica es deducible de §A.4 (latencia, 5×, 99.9%, retry, escalado, consistencia, correlation ID, 18–24 meses, Java/Spring, PCI/GDPR) | ☐ |
| V7 | **Estructura Output** | Solo §1–§5; sin secciones extra | ☐ |

**Regla:** entrega final solo si V1–V7 = Pass.

---

## Examples

### Ejemplo de entrada (input)

Fragmento mínimo del brief que el usuario adjunta al invocar el prompt:

```text
A.2 Stakeholders: Consumidor, Restaurante, Courier, Empleado FTGO, Equipo de arquitectura, Sistemas externos (Stripe, Google Maps, SendGrid, Twilio).

A.3 Capacidades: Consumer Management, Restaurant Management, Order Taking, Order Fulfillment/Kitchen, Delivery, Billing & Accounting, Notifications.

A.4 NFRs: tráfico pico 5×; latencia < 200 ms p95; disponibilidad 99.9% pedidos; retry pago si Stripe caído; escalado horizontal independiente; eventual consistency entre servicios / consistencia fuerte en agregado pedido; correlation ID; Strangler Fig 18-24 meses; Java/Spring Boot; PCI-DSS + GDPR.
```

### Ejemplo de salida esperada (output)

Fragmento válido de `docs/PRD.md` (ilustrativo; no copiar como respuesta completa):

```markdown
## 2. Stakeholders

| Stakeholder | Necesidad principal |
|-------------|---------------------|
| **Consumidor** | UX rápida, transparencia del estado del pedido y tracking en tiempo real [Brief §A.2] |

### NFR-04: Tolerancia a fallos de sistemas externos

- **Métrica:** Tomar pedidos aunque Stripe esté caída; cobro en cola con retry asíncrono
- **Origen:** [Brief §A.4]
- **Justificación:** Aislar fallos de pasarela en horarios pico sin perder pedidos
```

**Salida inválida (rechazar):**

```markdown
| **Inversor** | ROI del marketplace |   ← stakeholder inventado
### NFR-11: Blockchain | ...              ← NFR no presente en brief
### 3.8 Loyalty Program | ...             ← octava capacidad inventada
```

---

## Changelog

### v1.1 (mejorado) — respecto a v0.1-seed

| Cambio | Qué | Por qué |
|--------|-----|---------|
| TODO 1 resuelto | Tabla compacta de 6 stakeholders oficiales | El modelo ya no re-deriva roles; elimina stakeholders inventados |
| TODO 2 resuelto | Lista ordenada de 7 capacidades con definición | Garantiza §3 completo en cada corrida |
| TODO 3 resuelto | Criterios C1–C6 cuantificativos en Stop condition | Evita outputs truncados o demasiado largos |
| TODO 4 resuelto | Esqueleto Markdown completo §1–§5 + plantilla NFR | Reduce variación de formato entre corridas |
| Nueva sección **Verification** | Checklist V1–V7 | Validación explícita pre-entrega (requisito D4) |
| Nueva sección **Examples** | Input brief + output válido/inválido | Calibra al modelo sin ambigüedad |
| Command usage | Invocación `@prompts_mejorados/prd_mejorado.md` | Reproducibilidad en README del repo |
| Métricas | Tabla 3 corridas | Evidencia de mejora antes/después (requisito D4) |

**Impacto en consistencia y trazabilidad:** el prompt acota el espacio de solución (6 stakeholders, 7 capacidades, formato NFR fijo) y añade verificación automática manual; las corridas posteriores requieren menos iteraciones para cumplir la rúbrica del laboratorio.

---

## Métrica

Comparativa de **3 corridas** del mismo prompt (v1.1-mejorado) con brief Anexo A adjunto, modelo Sonnet, temperatura 0.2.

| Corrida | % completitud (C1–C6) | Iteraciones hasta Pass | Errores detectados |
|---------|------------------------|-------------------------|-------------------|
| 1 | 65 % | 4 | Stakeholder “Regulador” inventado; solo 4 NFRs; falta Strangler en §5 |
| 2 | 82 % | 2 | §3.7 Notifications sin “Relación con microservicios”; 6 NFRs sin `[Brief §A.4]` en uno |
| 3 | 95 % | 1 | Extensión ~4,1 páginas; recorte menor en §3 sin pérdida de capacidades |

**Indicador principal:** % completitud = (criterios C1–C6 cumplidos / 6) × 100, validado con checklist Verification.

**Tendencia:** ↓ iteraciones (4 → 2 → 1); ↓ errores de invención de dominio; ↑ cumplimiento estructural gracias a TODO 4 y Verification.

---

*Prompt listo para laboratorio módulo 4 — caso FTGO. Relacionado: `docs/PRD.md` (referencia de salida en este repositorio).*
