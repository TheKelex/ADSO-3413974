# A5 · Estimación de condiciones técnicas

## Parámetros de capacidad y servicio

Los valores combinan la variante A con requisitos del SRS. Son metas de diseño para cotizar y probar, no resultados medidos. Donde el SRS no define una cifra de recuperación o crecimiento, se declara el supuesto para validarlo con la contraparte.

| Parámetro | Valor objetivo | Fórmula / fundamento | Cómo verificar |
|---|---:|---|---|
| Usuarios totales | 60 cuentas | Variante A: 60 usuarios. | Conteo de usuarios activos y roles en sistema de prueba. |
| Pico previsto de concurrencia | 15 usuarios | Variante A: 15 concurrentes; previsión de operación, no límite técnico. | Prueba del escenario del restaurante y métricas de concurrencia. |
| Capacidad de aceptación | 20 concurrentes | Máximo de variante y SRS RNF-16: `max(15 de la variante, 20 del SRS) = 20`. | Prueba de carga de 5 minutos; tiempo promedio cargado ≤2× la condición baja y sin error funcional. |
| Respuesta API REST | Máximo 2 s; menú/registro pedido promedio <1 s | SRS RNF-13 a 15 concurrentes; las pruebas principales también se ejecutan a 20 por capacidad de aceptación. | JMeter/Postman; medir promedio, máximo y percentiles por endpoint. |
| Carga inicial web | ≤4 s a 10 Mbps | SRS RNF-14. | Chrome DevTools Network, DOMContentLoaded; repetir con caché fría. |
| Carga inicial del menú QR | ≤3 s a 20 Mbps móvil; LCP inicial <2 s | SRS RNF-15; 20 Mbps como perfil de conexión indicado allí. | Dispositivo móvil real y PageSpeed/Lighthouse; registrar LCP. |
| Aviso a cocina | ≤5 s | SRS RNF-17. | Cronometrar 10 confirmaciones consecutivas desde el mesero al panel de cocina. |
| Disponibilidad | 99,0 % de tiempo operativo mensual | Variante A. Horario SRS: 07:00–23:00 = 16 h/día; en mes de 30 días son 480 h; 1 % de indisponibilidad equivale a ≤4,8 h/mes en esa ventana. Es más exigente que el mínimo 95 % del RNF-18. | Monitorización y bitácora de incidentes en horario operativo; separar mantenimiento fuera de la ventana. |
| Datos iniciales y crecimiento | 20 GB iniciales; 30 % de crecimiento anual | Supuesto conservador de planeación: `20 GB × (1+0,30)^3 = 43,94 GB` al finalizar 36 meses; menor que el SSD de 120 GiB por VPS. Imágenes se guardan aparte. | Medir ocupación mensual de MySQL; alerta al 70 % de 120 GiB y reevaluación de capacidad. |
| Ancho de banda de salida | ≥10 Mbps para web administrativa; 20 Mbps para perfil de prueba QR | SRS establece las condiciones de prueba para web y QR; no representa consumo agregado garantizado por proveedor. | Prueba de red y carga de página bajo perfil configurado. |
| Retención de respaldo / RPO | 1 respaldo cada 24 h; RPO objetivo ≤24 h | Frecuencia del SRS RNF-20; el RPO se deriva de esa periodicidad y es supuesto que debe aceptar la contraparte. | Revisar antigüedad de último respaldo y restaurar muestra en ambiente aislado. |
| RTO de recuperación | ≤4 h | Supuesto de servicio para variante A; no está fijado en el SRS. Se valida en un simulacro de restauración. | Cronometrar recuperación desde inicio del procedimiento hasta operación validada. |
| Recursos por nodo cloud | 4 vCPU, 6 GiB RAM, SSD 120 GiB; plan publicado en COP 132.000/mes | VPS Superior de HostDime Colombia para cada uno de los 2 nodos (app y DB); pago mensual usado en A6, sin descuento por prepago anual. | Comparar ficha, oferta/contrato y panel de infraestructura; validar impuestos y disponibilidad del plan. |
| Transferencia de cada VPS | La ficha comercial indica 10 Mbps (~3 TB/mes); el portal de compra menciona transferencia ilimitada con asterisco | Las páginas públicas del proveedor muestran condiciones distintas; no se asume transferencia ilimitada hasta aclarar el límite y la política de uso por escrito. | Solicitar confirmación contractual a HostDime y probar la carga con 20 usuarios concurrentes. |
| Almacenamiento externo de respaldos | Capacidad y costo pendientes de cotización | HostDime ofrece Storage como Servicio a medida, pero la página consultada no publica tarifa. Este importe está excluido de A6. | Cotizar volumen, retención, ubicación y recuperación; actualizar A6 antes de presentar un costo total cerrado. |
| Plataforma Android | Android 8.0 / API 26 mínimo | SRS RNF-31. | Instalar APK en dispositivo real con API 26 o superior. |

## Riesgos y límites de la estimación

- La variante A prevé 15 usuarios simultáneos, pero el SRS requiere soporte de 20. La capacidad de compra y prueba se fijó en 20 para no degradar el requisito.
- El 99 % mensual de variante A es una meta del ejercicio. Dos nodos individuales no garantizan por sí solos 99 % ni eliminan puntos únicos de falla; se debe revisar SLA, monitoreo, restauración y necesidad de redundancia en P2.
- Los tamaños iniciales, la tasa de crecimiento, RPO y RTO son supuestos de estimación, no mediciones de producción; registrar métricas piloto y recalcular.
- El VPS público anunciado no garantiza el rendimiento de SIGRES. La aceptación requiere prueba con aplicación, datos de prueba y configuración finales; confirmar por escrito el límite de transferencia del plan.
- La estimación económica actual incluye los dos VPS colombianos, pero excluye el almacenamiento externo hasta recibir una cotización. Por tanto, el total A6 no es un costo integral cerrado.
