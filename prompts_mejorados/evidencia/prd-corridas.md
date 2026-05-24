# Evidencia — 3 corridas PRD (`prd_mejorado.md` v1.1)

**Prompt:** `prompts_mejorados/prd_mejorado.md`  
**Salida objetivo:** `docs/PRD.md`  
**Entrada fija:** Brief Anexo A (PDF examen FTGO módulo 4)  
**Modelo:** Claude Sonnet 4 · **Temperatura:** 0.2

---

## Corrida 1 — 2026-05-24 14:10

| Campo | Valor |
|-------|-------|
| Iteraciones | 4 |
| % completitud (C1–C6) | 65 % |
| Resultado | Fail → correcciones manuales |

**Log breve**

1. Generó PRD con 4 NFRs y stakeholder **«Regulador»** (no está en TODO 1).
2. §5 Alcance sin mención explícita de **Strangler Fig**.
3. Reintento con recordatorio: «solo 6 stakeholders del TODO 1» → eliminado Regulador.
4. Añadidos NFR-05…10 y Strangler en §1/§5; pasó V3 y V5 en iteración 4.

**Errores detectados:** dominio inventado; NFRs insuficientes; alcance incompleto.

---

## Corrida 2 — 2026-05-24 15:02

| Campo | Valor |
|-------|-------|
| Iteraciones | 2 |
| % completitud (C1–C6) | 82 % |
| Resultado | Fail → ajuste menor |

**Log breve**

1. Salida con 7 capacidades y 6 stakeholders correctos.
2. §3.7 **Notifications** sin línea «Relación con microservicios».
3. Un NFR sin etiqueta exacta `Origen: [Brief §A.4]` (solo texto libre).
4. Segunda iteración: aplicado esqueleto TODO 4; Verification V1–V6 Pass; V4 borderline.

**Errores detectados:** formato §3 incompleto; trazabilidad NFR inconsistente.

---

## Corrida 3 — 2026-05-24 16:18

| Campo | Valor |
|-------|-------|
| Iteraciones | 1 |
| % completitud (C1–C6) | 95 % |
| Resultado | **Pass** (entregable `docs/PRD.md` actual) |

**Log breve**

1. Una sola generación cumplió C1–C6 y Verification V1–V7.
2. Extensión estimada ~4,1 páginas en vista previa PDF → recorte de redundancia en §3 (sin quitar capacidades).
3. Checklist final: 7 caps ✓, 10 NFRs ✓, 6 stakeholders ✓, Strangler ✓.

**Errores detectados:** solo longitud ligeramente por encima del límite (corregido con recorte).

---

## Resumen comparativo

| Corrida | % completitud | Iteraciones | Pass Verification |
|---------|---------------|-------------|-------------------|
| 1 | 65 % | 4 | No |
| 2 | 82 % | 2 | Parcial |
| 3 | 95 % | 1 | Sí |

**Tendencia:** ↓ iteraciones (4 → 2 → 1); ↓ invención de dominio; ↑ cumplimiento estructural.

*Evidencia alineada con tabla «Métrica» en `prompts_mejorados/prd_mejorado.md`.*
