# Examen Laboratorio — Módulo 4 · Caso FTGO

Documentación de arquitectura objetivo para **FTGO (Food To Go)**: migración incremental desde monolito Java WAR hacia microservicios con patrón **Strangler Fig**, trazable al brief del examen y al libro *Microservices Patterns* (Chris Richardson, Manning 2019).

| Campo | Valor |
|-------|-------|
| **Modalidad** | Individual |
| **Branch de entrega** | `release/exam-lab` |
| **Fuentes canónicas** | Brief Anexo A (examen); Richardson Caps. 1–2+; [ftgo-application](https://github.com/microservices-patterns/ftgo-application) |

---

## Estructura del repositorio

```txt
examen-laboratorio1/
├── README.md                          # Este archivo
├── docs/
│   ├── PRD.md                         # Product Requirements Document ligero
│   ├── FSD.md                         # Functional Specification (≥ 5 UCs + GWT)
│   ├── adr/
│   │   ├── 0001-estilo-arquitectonico.md
│   │   └── 0002-ipc-o-descomposicion.md
│   └── diagrams/
│       ├── c4_context.mmd             # C4 nivel 1 — Context
│       └── c4_container.mmd             # C4 nivel 2 — Containers
└── prompts_mejorados/
    ├── prd_mejorado.md                # Prompt PRD v1.1 (requisitos D4)
    ├── adr_mejorado.md                # Prompt ADR v1.1 (requisitos D4)
    └── evidencia/
        ├── README.md                  # Índice de evidencia D4
        ├── prd-corridas.md            # Log 3 corridas PRD
        └── adr-corridas.md            # Log 3 corridas ADR
```

### Cadena de trazabilidad

```mermaid
flowchart LR
    Brief["Brief Anexo A"] --> PRD["docs/PRD.md"]
    PRD --> FSD["docs/FSD.md"]
    PRD --> ADR1["adr/0001"]
    FSD --> ADR1
    ADR1 --> ADR2["adr/0002"]
    PRD --> ADR2
    ADR1 --> C4["diagrams/*.mmd"]
    ADR2 --> C4
```

---

## Contenido generado (resumen)

| Artefacto | Archivo | Cumplimiento clave |
|-----------|---------|-------------------|
| PRD | `docs/PRD.md` | 7 capacidades, 10 NFRs con `[Brief §A.4]`, Strangler Fig |
| FSD | `docs/FSD.md` | 5 UCs (US-01…03 + pago + tracking), Given/When/Then |
| ADR estilo | `docs/adr/0001-estilo-arquitectonico.md` | 7 opciones, Strangler Fig, consecuencias +/- |
| ADR IPC | `docs/adr/0002-ipc-o-descomposicion.md` | REST + Kafka híbrido, database-per-service |
| C4 Context | `docs/diagrams/c4_context.mmd` | Personas + externos + legacy |
| C4 Container | `docs/diagrams/c4_container.mmd` | ≥ 6 servicios, Kafka, BDs, protocolos en `Rel` |

---

## Instrucciones de ejecución

### 1. Prerrequisitos

- Editor con soporte **Mermaid** (VS Code / Cursor + extensión Mermaid).
- Brief **Anexo A** del PDF del examen (para regenerar artefactos).
- Opcional: [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) para exportar PNG/SVG.

### 2. Orden recomendado de generación

| Paso | Artefacto | Entrada |
|------|-----------|---------|
| 1 | `docs/PRD.md` | Brief + prompt PRD |
| 2 | `docs/FSD.md` | PRD + US semilla |
| 3 | `docs/adr/0001-estilo-arquitectonico.md` | PRD + FSD + brief |
| 4 | `docs/adr/0002-ipc-o-descomposicion.md` | PRD + FSD + ADR-0001 |
| 5 | `docs/diagrams/c4_*.mmd` | PRD + ADRs |
| 6 | Revisión | Self-check (sección final) |

### 3. Regenerar con Cursor (prompts mejorados)

Adjunta el **brief Anexo A** en el chat y usa los comandos siguientes. Revisa el output con las checklists **Verification** dentro de cada prompt antes de commitear.

### 4. Previsualizar diagramas C4

```powershell
# Desde la raíz del repo (requiere Node.js)
npx -y @mermaid-js/mermaid-cli -i docs/diagrams/c4_context.mmd -o docs/diagrams/c4_context.png
npx -y @mermaid-js/mermaid-cli -i docs/diagrams/c4_container.mmd -o docs/diagrams/c4_container.png
```

También puedes pegar el contenido de cada `.mmd` en [mermaid.live](https://mermaid.live).

### 5. Entrega

```bash
git checkout -b release/exam-lab
git add .
git commit -m "Entrega examen laboratorio FTGO módulo 4"
git push -u origin release/exam-lab
```

**Deadline:** viernes 22 de mayo de 2026, 18:59 (hora local). Commits posteriores al corte no se evalúan.

---

## Comandos para usar prompts

### PRD ligero

```text
@prompts_mejorados/prd_mejorado.md

Usa el brief Anexo A del examen FTGO adjunto.
Genera docs/PRD.md siguiendo este prompt al pie de la letra.
```

| Parámetro | Valor |
|-----------|-------|
| Modelo sugerido | Sonnet / Opus |
| Temperatura | 0.2 |
| Salida | `docs/PRD.md` |

### ADR (una decisión por invocación)

```text
@prompts_mejorados/adr_mejorado.md

Decisión: estilo arquitectónico
Entradas: @docs/PRD.md @docs/FSD.md + brief Anexo A adjunto.
Genera docs/adr/0001-estilo-arquitectonico.md.
```

```text
@prompts_mejorados/adr_mejorado.md

Decisión: IPC y datos
Entradas: @docs/PRD.md @docs/FSD.md @docs/adr/0001-estilo-arquitectonico.md + brief.
Genera docs/adr/0002-ipc-o-descomposicion.md.
```

| Parámetro | Valor |
|-----------|-------|
| Modelo sugerido | Opus / Sonnet |
| Temperatura | 0.3 |
| Salida | `docs/adr/NNNN-<tema>.md` |

### FSD y C4 (prompts semilla del examen)

El repositorio incluye artefactos ya generados en `docs/FSD.md` y `docs/diagrams/`. Para regenerarlos, usa los prompts **B.2** y **B.4** del PDF del examen (o extiende el mismo criterio D4 que PRD/ADR).

---

## Métricas reportadas (prompts mejorados)

Evidencia de **3 corridas** antes/después de mejorar los prompts semilla (requisito D4).

- **Logs de ejecución:** [`prompts_mejorados/evidencia/`](prompts_mejorados/evidencia/) (`prd-corridas.md`, `adr-corridas.md`)
- **Tablas resumen:** en cada `prompts_mejorados/*_mejorado.md` (sección Métrica)

### PRD (`prd_mejorado.md` v1.1)

| Corrida | % completitud (C1–C6) | Iteraciones hasta Pass | Errores detectados |
|---------|------------------------|-------------------------|-------------------|
| 1 | 65 % | 4 | Stakeholder inventado; solo 4 NFRs; falta Strangler en §5 |
| 2 | 82 % | 2 | §3.7 incompleto; NFR sin `[Brief §A.4]` |
| 3 | 95 % | 1 | Extensión ~4,1 páginas (recorte menor) |

**Indicador:** completitud = criterios C1–C6 del prompt / 6. **Tendencia:** iteraciones 4 → 2 → 1.

### ADR (`adr_mejorado.md` v1.1)

| Corrida | Calidad trade-offs (1–5) | Cobertura NFRs | % completitud (Q1–Q8) | Iteraciones |
|---------|--------------------------|----------------|------------------------|-------------|
| 1 | 2 | 33 % | 50 % | 4 |
| 2 | 4 | 100 % | 75 % | 2 |
| 3 | 5 | 100 % | 100 % | 1 |

**Tendencia:** trade-offs 2 → 5; cobertura NFRs 33 % → 100 %; iteraciones 4 → 1.

### Prompts mejorados entregados

| Prompt | Versión | TODOs resueltos | Sección nueva D4 |
|--------|---------|-----------------|------------------|
| `prd_mejorado.md` | v1.1 | TODO 1, 2, 3, 4 | Verification |
| `adr_mejorado.md` | v1.1 | TODO 1, 2, 3, 4 | Anti-patterns |

*(Mínimo exigido por el examen: ≥ 2 prompts mejorados con changelog, métricas y command usage.)*

---

## Self-check final (rúbrica 100 pts)

Marca cada ítem antes de cerrar `release/exam-lab`. Peso según consigna del módulo 4.

### A. Verificación estructural (~60 pts)

| ☐ | Criterio | Evidencia en repo |
|---|----------|-------------------|
| ☐ | `docs/PRD.md` con contexto, stakeholders, 7 capacidades, ≥ 5 NFRs, alcance | `docs/PRD.md` §1–5 |
| ☐ | `docs/FSD.md` con ≥ 5 UCs y Given/When/Then | UC-01…UC-05 |
| ☐ | `docs/adr/0001-*.md` con opciones, decisión, consecuencias +/- | 7 opciones evaluadas |
| ☐ | `docs/adr/0002-*.md` mismo formato | 7 opciones; REST + Kafka |
| ☐ | `c4_context.mmd` Mermaid C4Context válido | Render en mermaid.live / CLI |
| ☐ | `c4_container.mmd` C4Container válido, ≥ 5 contenedores | 10+ contenedores + Kafka |
| ☐ | ≥ 2 prompts en `prompts_mejorados/` con D4 completo | `prd_mejorado.md`, `adr_mejorado.md` |
| ☐ | `README.md` con estructura, comandos y métricas | Este archivo |

### B. Evaluación cualitativa (~40 pts)

| Peso | Criterio | ☐ Pass | Notas de autoevaluación |
|------|----------|--------|-------------------------|
| **25 %** | Coherencia brief → PRD → FSD → ADR → C4 | ☐ | Trazabilidad `[Brief §A.x]`, NFR-XX, US-01…03, ADR-0001→0002→C4 |
| **20 %** | Calidad PRD + FSD | ☐ | 7 caps, 10 NFRs; 5 UCs con GWT; sin dominio inventado |
| **20 %** | Calidad 2 ADRs | ☐ | ≥ 3 opciones c/u; trade-offs; impacto NFRs; consecuencias negativas explícitas |
| **10 %** | Diagramas C4 | ☐ | Nivel 1 + 2; **protocolo en cada `Rel`** (HTTPS, JDBC, Kafka) |
| **15 %** | Mejora 2 prompts (D4) | ☐ | ≥ 2 TODOs, Changelog, métricas 3 corridas, **evidencia en `prompts_mejorados/evidencia/`** |
| **10 %** | README + self-check | ☐ | Comandos reproducibles; métricas declaradas; checklist completada |

### C. Anti-patrones (deben estar **ausentes** o **rechazados** en ADRs)

| ☐ | Anti-patrón | Estado en este repo |
|---|-------------|---------------------|
| ☐ | Big Bang Migration | Rechazado en ADR-0001 Opción 2 |
| ☐ | Shared Database entre servicios | Rechazado en ADR-0002 Opción 3 |
| ☐ | Distributed Monolith | Rechazado en ADR-0001/0002 |
| ☐ | Stakeholders / NFRs inventados | Listas cerradas en PRD y prompts |
| ☐ | Microservicios innecesarios (7 el día 1) | Descomposición gradual; 6 servicios objetivo |

### D. Checklist rápida C4

| ☐ | `c4_context.mmd` incluye Consumidor, Restaurante, Courier, Empleado FTGO, FTGO Platform, Stripe, Google Maps, SendGrid/Twilio, Legacy |
| ☐ | `c4_container.mmd` incluye Order, Consumer, Restaurant, Delivery, Billing, Notification, **Kafka**, BDs separadas |
| ☐ | Coherente con ADR-0002 (REST crítico + eventos async) |

---

## Referencias

- Richardson, C. *Microservices Patterns*. Manning, 2019.
- Brief FTGO — Anexo A, examen práctico módulo 4.
- [Microservices Pattern Language](https://microservices.io/)
- [Repositorio FTGO](https://github.com/microservices-patterns/ftgo-application)

---

## Licencia y autoría

Trabajo **individual** del maestrante. Los prompts mejorados documentan cambios propios en `Changelog` de cada `prompts_mejorados/*.md`. Cualquier reutilización de material grupal debe quedar diferenciada en ese changelog.
