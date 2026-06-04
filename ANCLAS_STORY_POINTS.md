# Anclas de Story Points (SP) — Guía de Decisión

> QA Shift-Left Methodology · Practia-Demo
> Alineado a **ISTQB v4 (Foundation 2023)** e **ISO/IEC/IEEE 29119 / 29148**
> Autor: Elyer Gregorio Maldonado — Senior QA Automation

---

## ¿Para qué sirve este cuadro?

Son las **historias *ancla* de referencia**. En el **Planning Poker**, el
equipo compara la nueva User Story contra estas anclas y decide
**cuántos Story Points** asignar según el tipo de funcionalidad.

> Objetivo: que todos estimen con el **mismo criterio** — que "mediano"
> signifique lo mismo para QA, Dev y PO.

---

## Cuadro de Anclas — Story Points

| SP | ≈ Esfuerzo | Tipo de funcionalidad (ancla de decisión) | Ejemplo concreto |
|----|-----------|--------------------------------------------|------------------|
| **1** | ≈ 4 h | Cambio cosmético, sin lógica ni datos | Ajustar texto/estilo de un label |
| **2** | ≈ 8 h | Mostrar dato simple / consumir MS existente | Mostrar el nombre del usuario logueado |
| **3** | ≈ 16 h | Formulario con validación básica + guardado | Alta de contacto con 3 campos |
| **5** | ≈ 32 h | CRUD medio, validaciones múltiples, lógica moderada | **HU-01 Login** (validación + bloqueo + sesión) |
| **8** | ≈ 64 h | CRUD complejo, varias integraciones, validación cruzada | Checkout con pago + stock + facturación |
| **13** | > 96 h | Épica / historia demasiado grande → **DIVIDIR** | Migración de un módulo completo de usuarios |

> Las equivalencias en horas son **orientativas**: SP es una medida
> **relativa** de esfuerzo, no horas exactas.

---

## Cómo usar el cuadro (regla práctica)

1. Tomá la US a estimar.
2. Preguntá: **"¿Se parece más al ancla de 3 o a la de 5?"**
3. Asigná el SP del ancla más cercana.
4. Si la US cae en **13** → **no se estima**: se **divide** en
   historias menores antes de entrar al Sprint.

---

## Buenas prácticas (ISTQB / Agile)

| Práctica | Descripción |
|----------|-------------|
| Definir anclas al inicio del proyecto | Todos interpretan igual "bajo / medio / alto" |
| Usar Planning Poker | Cada uno estima; se debate y se consensúa |
| Registrar en la US | El SP queda documentado en la propia historia |
| Revisar cada sprint | Si cambian dependencias/riesgos, se recalibra |

---

*QA Shift-Left Methodology · Practia-Demo · 2026 — documento de Weekly*
