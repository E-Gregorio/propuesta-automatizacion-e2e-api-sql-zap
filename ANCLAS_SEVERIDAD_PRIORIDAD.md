# Anclas de Severidad y Prioridad — Guía de Decisión de Bugs

> QA Shift-Left Methodology · Practia-Demo
> Alineado a **ISTQB v4 (Foundation 2023)** e **ISO/IEC/IEEE 29119-3**
> Base: `templates/informe de defecto.md`
> Autor: Elyer Gregorio Maldonado — Senior QA Automation

---

## La diferencia clave (esto va primero)

| Concepto | Pregunta que responde | Lo define |
|----------|-----------------------|-----------|
| **Severidad** | ¿Cuánto **daño** hace el defecto? | **QA** (técnico/objetivo) |
| **Prioridad** | ¿Con qué **urgencia** se corrige? | **PO / negocio** |

> Son independientes: un bug puede ser **Severidad Baja** pero **Prioridad
> P1** (ej. error de ortografía en el logo del home — no rompe nada pero
> es vergonzoso y urgente), o **Severidad Alta** y **Prioridad P3** (falla
> grave en un módulo que nadie usará hasta dentro de 2 sprints).

---

## CUADRO 1 — Anclas de SEVERIDAD (impacto técnico)

| Severidad | Criterio de decisión (ancla) | Ejemplo concreto |
|-----------|------------------------------|------------------|
| **Bloqueante** | Impide continuar; no hay workaround; frena pruebas o un flujo principal completo | Login no autentica a nadie · la app no levanta |
| **Alta** | Funcionalidad central rota, pero hay workaround o afecta a parte de los usuarios | Checkout falla con un medio de pago de 3 |
| **Media** | Funciona, pero con comportamiento degradado o incumple un requisito no-funcional | **BUG-01**: login OK pero redirección 5.9s (> 3s del CA) |
| **Baja** | Defecto cosmético o menor; no afecta la operación | Texto desalineado, typo, color fuera de guía |

**Regla:** "¿El usuario **puede completar** la tarea?"
No → Bloqueante/Alta · Sí pero mal → Media · Sí, solo se ve feo → Baja.

---

## CUADRO 2 — Anclas de PRIORIDAD (urgencia de corrección)

| Prioridad | Criterio de decisión (ancla) | Cuándo se corrige |
|-----------|------------------------------|-------------------|
| **P1** | Crítico para negocio/legal/seguridad; bloquea release o demo | **Inmediato** — entra al sprint actual ya |
| **P2** | Afecta criterio de aceptación o métrica del sprint | **Antes del Sprint Review / Demo** |
| **P3** | Molesto pero tolerable; hay workaround aceptable | **Próximo sprint** (backlog priorizado) |
| **P4** | Mejora menor / cosmético sin impacto | **Cuando haya capacidad** (puede diferirse) |

---

## CUADRO 3 — Matriz Severidad × Prioridad (referencia rápida)

| Severidad ↓ \ típicamente → | Prioridad sugerida |
|------------------------------|--------------------|
| **Bloqueante** | P1 (casi siempre) |
| **Alta** | P1 o P2 |
| **Media** | P2 o P3 — *BUG-01 = P2* |
| **Baja** | P3 o P4 (P1 solo si es imagen/marca visible) |

> La matriz es **orientativa**: la Prioridad final la decide el PO según
> contexto de negocio. La Severidad NO se negocia (es técnica).

---

## CUADRO 4 — Tipo / Clasificación del defecto (ISO 29119-3)

Independiente de severidad y prioridad — sirve para **métricas por tipo**:

| Tipo | Ejemplo |
|------|---------|
| **Funcional** | El cálculo del total da mal |
| **Interfaz** | Botón no responde / layout roto |
| **Rendimiento** | Respuesta supera umbral (**BUG-01**) |
| **Seguridad** | Inyección, fuga de datos, auth débil |
| **Datos** | Migración corrompe registros |
| **Ambiente** | Falla solo en un entorno/config |
| **Requisito** | Ambigüedad o contradicción en el CA |

---

## Ejemplo aplicado — BUG-01

| Atributo | Valor | Por qué (ancla aplicada) |
|----------|-------|--------------------------|
| **Severidad** | **Media** | Login funciona, pero degradado: incumple CA-E8 no-funcional (< 3s) |
| **Prioridad** | **P2** | Afecta criterio de aceptación y métrica del sprint → antes de la Demo |
| **Tipo** | **Rendimiento** | Comportamiento funcional correcto, tiempo fuera de umbral |

---

## Buenas prácticas

| Práctica | Descripción |
|----------|-------------|
| Severidad la pone QA | Criterio técnico objetivo, no negociable |
| Prioridad la pone PO | Decisión de negocio sobre la urgencia |
| Registrar el tipo siempre | Habilita métricas de calidad por categoría (ISO 29119) |
| Usar las anclas en triage | Todos clasifican igual → consistencia y auditoría |

---

*QA Shift-Left Methodology · Practia-Demo · 2026 — documento de Weekly*
