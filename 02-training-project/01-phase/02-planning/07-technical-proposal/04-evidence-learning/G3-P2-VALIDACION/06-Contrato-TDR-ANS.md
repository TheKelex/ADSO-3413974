# B6 · Verificación contractual, términos de referencia y ANS

## Lista de verificación para contrato

| N.º | Elemento | Sección que lo cumple |
|---:|---|---|
| 1 | Partes | Propuesta, identificación de contraparte institucional |
| 2 | Objeto | Resumen ejecutivo y alcance |
| 3 | Alcance | Inclusiones/exclusiones |
| 4 | Valor | Presupuesto B2 |
| 5 | Forma de pago e hitos | Condiciones comerciales |
| 6 | Plazos | EDT y vigencia |
| 7 | Entregables | Tareas y versión 1.1 |
| 8 | Criterios de aceptación | Especificaciones RNF |
| 9 | Garantías | Garantía de soporte por contratar |
| 10 | Propiedad intelectual y titularidad | LICENCIA pendiente de autorización |
| 11 | Confidencialidad y datos personales | Ley 1581 y medidas técnicas |
| 12 | ANS | Métricas abajo |
| 13 | Terminación | Condiciones comerciales |
| 14 | Vigencia | 30 días desde emisión |

## Matriz de cumplimiento de términos de referencia

| ID | Requisito simulado | Cumple | Evidencia |
|---|---|---|---|
| T1 | 60 cuentas totales | Sí | Usuarios en P1 |
| T2 | 20 concurrentes | Sí, objetivo probado | RNF-16 y prueba de carga |
| T3 | API <=2 s | Sí, criterio de aceptación | RNF-13 |
| T4 | Menú QR <=3 s a 20 Mbps | Sí, criterio de aceptación | RNF-15 |
| T5 | Respaldo diario y RPO <=24 h | Parcial | RNF-20; proveedor/cotización pendientes |
| T6 | Android 8/API 26 mínimo | Sí | RNF-31 |

## ANS propuesta

| Métrica | Valor | Ventana | Fuente de medición | Compensación |
|---|---:|---|---|---|
| Disponibilidad | 99 % mensual | 07:00–23:00 | Monitor HTTPS y bitácora | Revisión de causa y crédito por servicio pendiente de contratar |
| Respuesta API REST | Promedio <=2 s | Durante prueba de carga | JMeter/Postman | Optimización sin costo si corresponde a defectos |
| Recuperación | RTO <=4 h; RPO <=24 h | Ante incidente mayor | Acta de simulacro y marca del backup | Plan correctivo y nueva prueba |
