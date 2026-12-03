# Decisión del escenario de trabajo · G3

**Fecha:** 2026-12-02  
**Caso del proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Variante usada para los entregables:** A

## Decisión

El instructor no asignó una variante individual para el escenario de G3. Para poder desarrollar los productos de manera consistente, se adopta la **variante A** de la rúbrica como supuesto de trabajo. Esta elección es una decisión del aprendiz y no una asignación oficial del instructor.

| Parámetro de la variante A | Valor adoptado |
|---|---:|
| Usuarios totales | 60 |
| Usuarios concurrentes (pico) | 15 |
| Sedes | 1 |
| Disponibilidad objetivo | 99,0 % mensual |
| Tope de presupuesto del primer año | $45.000.000 COP |
| IVA de referencia | 19 % |
| TRM de referencia, si hay precios en USD | $4.000 COP/USD |

## Alcance del supuesto

Los valores de la variante A se usarán en las fichas técnicas, el dimensionamiento de licencias, las estimaciones técnicas y económicas, el comparativo de proveedores, el presupuesto, la propuesta y el ANS. Las cifras de costos se presentarán como estimaciones con sus fuentes, fechas de consulta, fórmulas, supuestos y exclusiones; la variante no se presenta como información confirmada por un cliente real.

El caso funcional sigue siendo SIGRES y se basa en el SRS y artefactos desarrollados previamente. La selección de la variante A solo resuelve los parámetros de capacidad y presupuesto que la guía deja sujetos a asignación.

## Conciliación con el SRS SIGRES

- La variante A estima 15 usuarios concurrentes en el pico operativo; el SRS, RNF-16, exige soportar 20 usuarios concurrentes. Por lo tanto, se dimensionará y verificará la capacidad para **20 concurrentes**; 15 se conserva como pico estimado de la variante.
- La variante A fija 99,0 % de disponibilidad mensual; el SRS, RNF-18, establece un mínimo de 95 % durante el horario operativo. Se toma 99,0 % como objetivo de diseño del ejercicio, superior al mínimo del SRS, y se medirá en horario operativo de 07:00 a 23:00. No se afirma que esta meta ya haya sido alcanzada.
- El tope de $45.000.000 COP corresponde al presupuesto del primer año según la variante; las hojas diferenciarán estimación antes y después de IVA.

## Fuente

Rúbrica G3, Anexo A · Variantes del escenario: `../../ADSO-3413974/02-training-project/01-phase/02-planning/07-technical-proposal/03-support-material/Rubricas_G3.md`.

En los README de G3-P1 y G3-P2 se declarará la variante A como **selección propia por falta de asignación**, no como una variante asignada por el instructor.
