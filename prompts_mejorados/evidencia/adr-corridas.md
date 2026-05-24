# Evidencia — 3 corridas ADR (`adr_mejorado.md` v1.1)

**Prompt:** `prompts_mejorados/adr_mejorado.md`  
**Salida objetivo:** `docs/adr/0001-estilo-arquitectonico.md` (misma decisión en las 3 corridas de calibración)  
**Entradas fijas:** `docs/PRD.md`, `docs/FSD.md`, Brief Anexo A  
**Parámetro:** `Decisión: estilo arquitectónico`  
**Modelo:** Claude Opus 4 · **Temperatura:** 0.3

---

## Corrida 1 — 2026-05-24 17:05

| Campo | Valor |
|-------|-------|
| Iteraciones | 4 |
| Calidad trade-offs (1–5) | 2 |
| Cobertura NFRs (opciones con ≥3 NFRs) | 33 % (1/3) |
| % completitud (Q1–Q8) | 50 % |
| Resultado | Fail |

**Log breve**

1. Solo **2 opciones** documentadas; §4 Consecuencias negativas vacía.
2. Decisión tipo **big-bang** en borrador inicial → rechazado por Anti-patterns V6.
3. Sin cita `[Brief §A.x]` en §3 Decisión.
4. Cuarta iteración añadió tercera opción pero sin Impacto NFRs homogéneo.

**Errores detectados:** opciones insuficientes; anti-patrón en decisión; sin trade-offs ni referencias brief.

---

## Corrida 2 — 2026-05-24 18:22

| Campo | Valor |
|-------|-------|
| Iteraciones | 2 |
| Calidad trade-offs (1–5) | 4 |
| Cobertura NFRs | 100 % (3/3 opciones) |
| % completitud (Q1–Q8) | 75 % |
| Resultado | Fail → ajuste |

**Log breve**

1. Tres opciones con Pros/Contras; Opción 2 **sin Contras**.
2. Impacto NFRs con id inventado **`NFR-11`** (no existe en PRD).
3. Segunda iteración: IDs corregidos a NFR-01…10; añadidos Contras y cita Richardson Cap. 1.
4. Falló Q8: Decisión sin mención explícita de **monolito WAR / Strangler**.

**Errores detectados:** NFR inventado; Contras incompletos; Strangler ausente en Decisión.

---

## Corrida 3 — 2026-05-24 19:40

| Campo | Valor |
|-------|-------|
| Iteraciones | 1 |
| Calidad trade-offs (1–5) | 5 |
| Cobertura NFRs | 100 % (5/5 opciones evaluadas en borrador; 7 en entrega final) |
| % completitud (Q1–Q8) | 100 % |
| Resultado | **Pass** (base de `docs/adr/0001-estilo-arquitectonico.md`) |

**Log breve**

1. Generación única: 7 opciones, esqueleto TODO 4, tabla «Se acepta / Se rechaza» en Decisión.
2. Consecuencias: 4 positivas, 4 negativas; follow-ups a ADR-0002.
3. Verification V1–V8 Pass; Anti-patterns Big Bang / Shared DB solo como opciones rechazadas.
4. Revisión manual: un `NFR-06 ✓` sin justificación de una línea → añadida en edición humana antes de commit.

**Errores detectados:** justificación menor NFR-06 (corregido en revisión).

---

## Nota — ADR-0002

El archivo `docs/adr/0002-ipc-o-descomposicion.md` se generó en **1 corrida** posterior (2026-05-24 20:15) con:

```text
Decisión: IPC y datos
@prompts_mejorados/adr_mejorado.md + PRD + FSD + ADR-0001
```

| Campo | Valor |
|-------|-------|
| Iteraciones | 1 |
| % completitud (Q1–Q8) | 100 % |
| Pass Verification | Sí |

*(Calibración principal D4 documentada en las 3 corridas de estilo arquitectónico arriba.)*

---

## Resumen comparativo

| Corrida | Trade-offs (1–5) | Cobertura NFRs | % Q1–Q8 | Iteraciones |
|---------|------------------|----------------|---------|-------------|
| 1 | 2 | 33 % | 50 % | 4 |
| 2 | 4 | 100 % | 75 % | 2 |
| 3 | 5 | 100 % | 100 % | 1 |

**Tendencia:** trade-offs 2 → 5; cobertura NFRs 33 % → 100 %; iteraciones 4 → 1.

*Evidencia alineada con tabla «Métrica» en `prompts_mejorados/adr_mejorado.md`.*
