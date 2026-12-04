# B7 · Propuesta ajustada versión 1.1

| Campo | Valor |
|---|---|
| Versión base | 1.0 |
| Versión ajustada | 1.1 |
| Fecha | 2026-12-04 |
| Estado | Ajustes documentales posteriores a la validación confirmada con cuchau115 |

## Control de cambios

| ID | Cambio | Archivo afectado | Motivo | Impacto |
|---|---|---|---|---|
| C-01 | Capacidad de aceptación de 15 a 20 concurrentes | P1 A5, P2 B3/B6 | RNF-16 prevalece sobre pico de variante | Sin cambio en presupuesto base |
| C-02 | Backup externo de referencia DigitalOcean COP 20.000/mes a costo pendiente/excluido | P1 A4/A6, P2 B2/B3/B5 | No existe cotización nacional verificable | −COP 240.000 primer año; −COP 720.000 a 36 meses |
| C-03 | Proveedor de cómputo actualizado a HostDime Colombia | P1 A2/A4/A6, P2 B1/B2/B3 | Actualización solicitada para precios nacionales | COP 264.000/mes por ambos VPS |
| C-04 | Alta disponibilidad no incluida | P2 B3/B6 | No cotizada ni exigida por variante | Riesgo operativo permanece abierto |

## Propagación

- **Propuesta:** arquitectura ajustada a dos VPS separados y respaldo externo por cotizar.
- **Presupuesto:** aplicación de dos VPS a COP 132.000/mes.
- **ANS:** 20 concurrentes, 99 % operativo, RPO <=24 h y RTO <=4 h.
- **Riesgos:** más incidencia por repositorios externos pendientes y ausencia de HA.

## Cambio rechazado

No se acepta alta disponibilidad inmediata como base del tope A. Se rechaza porque duplicaría nodos, necesita cotización y no forma parte del RNF mínimo demostrado. Puede negociarse como opción futura con costo nuevo.
