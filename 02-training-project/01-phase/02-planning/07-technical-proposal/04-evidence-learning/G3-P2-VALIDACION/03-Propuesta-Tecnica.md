# B3 · Propuesta técnica de SIGRES

**Versión:** 1.0  
**Fecha:** 2026-12-04  
**Vigencia:** 30 días naturales  
**Variante:** A seleccionada por falta de asignación individual

## 1. Resumen ejecutivo

SIGRES es una propuesta de software para centralizar pedidos, cocina, caja, mesas, inventario, usuarios, roles y menú QR. El ejercicio presupone 60 usuarios, 15 concurrentes en el pico operativo y 20 concurrentes de aceptación. La estimación base incluye dos VPS colombianos en HostDime, a COP 132.000/mes por VPS, y deja el almacenamiento externo por cotizar.

## 2. Entendimiento de la necesidad

El restaurante requiere operación web y móvil, control de pedidos y cocina, facturación y trazabilidad de inventario. Los RNF exigen API <=2 s, web <=4 s, menú QR <=3 s y respuesta de cocina <=5 s. La disponibilidad objetivo de variante es 99 % mensual en horario 07:00–23:00.

## 3. Alcance

**Incluye:** web administrativa, API Laravel, React Native para meseros, menú QR, MySQL, autenticación, roles, panel de cocina, inventario, facturación básica, informes, dos VPS y respaldos diarios.

**Excluye:** domicilios, pasarela externa de pago, dispositivos de usuario, internet del restaurante, dominio, HA/replicación, monitoreo comercial, almacenamiento externo hasta cotizar y soporte contratado no definido.

**Supuestos:** una sede, 20 GB iniciales, crecimiento anual del 30 %, RPO <=24 h y RTO <=4 h.

## 4. Solución y arquitectura

La solución separa aplicación y datos en dos VPS. Los clientes usan HTTPS y WSS; Laravel expone REST/JSON; MySQL usa red privada TCP 3306; el agente realiza respaldo diario cifrado hacia almacenamiento separado.

Diagrama propio ajustado en Markdown: [03-Arquitectura-Ajustada.md](./03-Arquitectura-Ajustada.md).

## 5. Especificaciones técnicas

Las condiciones técnicas completas están en G3-P1. Claves: 20 concurrentes, API <=2 s, web <=4 s a 10 Mbps, QR <=3 s a 20 Mbps, notificación de cocina <=5 s, Android 8/API 26, MySQL 8+ y cuatro vCPU/seis GiB/120 GiB por VPS.

## 6. Metodología y cronograma

Metodología incremental con cuatro iteraciones: acuerdo y diseño, backend/datos, interfaces e integración, pruebas y entrega.

| ID | Tarea | Duración (días hábiles) | Predecesoras | Hito |
|---|---|---:|---|---|
| T1 | Levantamiento y confirmación de alcance | 4 | — | Hito 1 |
| T2 | Diseño de arquitectura y datos | 5 | T1 | Hito 1 |
| T3 | Configuración de VPS y seguridad | 4 | T2 | Hito 2 |
| T4 | Backend Laravel y autenticación | 8 | T2 | Hito 2 |
| T5 | MySQL, repositorios y respaldos | 6 | T2, T3 | Hito 2 |
| T6 | Interfaz web y menú QR | 7 | T4, T5 | Hito 3 |
| T7 | App React Native de meseros | 7 | T4, T5 | Hito 3 |
| T8 | Integración de pedidos/cocina | 6 | T5, T6, T7 | Hito 3 |
| T9 | Pruebas funcionales, carga y seguridad | 5 | T8 | Hito 4 |
| T10 | Capacitación y puesta en producción | 4 | T9 | Hito 4 |

**Duración crítica:** 32 días hábiles por la ruta T1→T2→T4→T8→T9→T10, que acumula 4+5+8+6+5+4 días. T4 tiene holgura cero en esta ruta; T6/T7 pueden recorrer junto a T8 sin superar esa duración de 32 días. Las rutas T1→T2→T3→T5→T8→T9→T10 suman 30 días y tienen holgura positiva en la base propuesta.

## 7. Equipo y roles

| Rol | Responsabilidad |
|---|---|
| Líder/proveedor | Alcance, arquitectura, riesgos y entregables |
| Backend | Laravel, API, autenticación y servicios |
| Datos | MySQL, respaldo y restauración |
| Frontend/móvil | Web, QR y React Native |
| QA | Pruebas funcionales, carga, seguridad y aceptación |
| cuchau115 · Contraparte | Priorización, usuarios de prueba y aprobación |

## 8. Costos

El presupuesto dinámico está en [02-Presupuesto.xlsx](./02-Presupuesto.xlsx). La estimación base es COP 23.583.420 en 12 meses con IVA y COP 38.156.160 en 36 meses con IVA, excluyendo el backup externo pendiente. Los valores se ajustan cuando se reciba cotización formal.

## 9. Riesgos

| N.º | Riesgo | Probabilidad | Impacto COP | Valor esperado COP | Respuesta | Responsable |
|---|---|---:|---:|---:|---|---|
| R1 | Retrabajo por requisitos | 25 % | 1.600.000 | 400.000 | Mitigar con alcance y actas | Líder |
| R2 | Variación de tarifa cloud | 20 % | 1.200.000 | 240.000 | Mitigar con cotización formal | Infraestructura |
| R3 | Crecimiento de datos | 20 % | 1.500.000 | 300.000 | Mitigar con alertas al 70 % | Datos |
| R4 | Restauración incompleta | 15 % | 1.000.000 | 150.000 | Evitar mediante simulacros | Datos |
| R5 | Ausencia de HA | 25 % | 2.000.000 | 500.000 | Transferir/mitigar con proveedor y opción HA | Infraestructura |
| R6 | Seguridad o fuga de datos | 10 % | 2.000.000 | 200.000 | Mitigar por HTTPS, red privada y roles | Seguridad |

**Reserva a 12 meses:** COP 1.090.000. **Reserva a 36 meses:** COP 2.200.000. La reserva del presupuesto debe sumar solo los riesgos decididos.

## 10. Garantías y soporte

Se presupuestan cuatro horas mensuales de soporte. HostDime publica soporte 24/7 y SLA 99,9 %, pero su alcance comercial debe verificarse. Garantías, créditos, mantenimiento correctivo y correctivos posaceptación quedan sujetos al contrato.

## 11. Condiciones comerciales y propiedad intelectual

El precio de venta usa margen sobre el precio: `costo / (1 − margen)`, con margen a revisar en B2. La licencia propia propuesta para SIGRES es MIT, condicionada a confirmar titularidad y permisos de los autores. Las licencias MIT/GPL/de terceros deben conservar avisos y obligaciones. El IVA se calcula al final sobre subtotal más contingencia.

## 12. Vigencia y anexos

Vigencia de la oferta: 30 días naturales. Anexos: fichas G3-P1, comparativo B1, presupuesto B2, diagrama, acta B5, lista contractual B6 y control de cambios B7.
