# B1 · Análisis comparativo de proveedores

**Caso:** SIGRES · Variante A  
**Fecha de consulta:** 2026-12-04  
**Conversión:** COP 4.000/USD solo para alternativas internacionales; los precios colombianos se conservan en COP.

## Categoría 1 · Cómputo VPS

Especificación base normalizada para cada nodo: al menos 4 vCPU, 6 GiB RAM, 120 GiB SSD y backup disponible. Se requieren dos nodos.

| Alternativa | Especificación publicada | Precio comprobado | Ventajas | Riesgo |
|---|---|---|---|---|
| A1 HostDime Colombia VPS Superior | 4 vCPU, 6 GiB RAM, 120 GiB SSD, DC Nebula Colombia | COP 132.000/mes por VPS; mensualmente | Datos en Colombia, soporte 24/7, SLA 99,9 % | Tráfico público requiere confirmar límite |
| A2 Hostinger KVM 4 | 4 vCPU, 16 GiB RAM, 200 GiB NVMe | COP 38.900/mes de renovación publicada en la página; plan prepago | Backup semanal incluido, NVMe, red 1 Gbps | Centros globales, precio inicial promocional distinto |
| A3 OVHcloud VPS-2 | 4 vCore, 8 GiB RAM, 75 GiB NVMe | USD 8,50/mes = COP 34.000/mes | Backup diario incluido, SLA 99,9 %, tráfico ilimitado | Datacenter no colombiano; SSD inferior |
| A4 ColombiaHosting VPS | Servidores propios enterprise; plan público sin especificación/tarifa identificada | Cotización pendiente | Soporte local y servidores propios | No cumple evidenciar TCO completo |

Se excluye A4 del puntaje final por no contar con tres cifras públicas comparables. No se inventa precio ni se usa para el TCO recomendado.

### Criterios ponderados

| Criterio | Peso |
|---|---:|
| Costo a 36 meses | 30 % |
| Especificación técnica | 20 % |
| Disponibilidad y soporte | 20 % |
| Ubicación/soberanía y transferencia | 15 % |
| Recuperación y seguridad | 15 % |
| Total | 100 % |

| Alternativa | Costo 30 % | Especificación 20 % | Disponibilidad 20 % | Ubicación 15 % | Recuperación 15 % | Total |
|---|---:|---:|---:|---:|---:|---:|
| HostDime | 88 | 100 | 100 | 100 | 75 | 92,1 |
| Hostinger | 100 | 100 | 80 | 40 | 90 | 84,0 |
| OVHcloud | 100 | 80 | 100 | 30 | 100 | 82,5 |

### TCO 36 meses de cómputo

| Alternativa | Fórmula por los dos nodos | TCO 36 meses |
|---|---|---:|
| HostDime recomendada | `2 × COP 132.000 × 36` | COP 9.504.000 |
| Hostinger mejor descartada | `2 × COP 38.900 × 36`; uso de tarifa regular publicada, sin promociones ni impuestos | COP 2.800.800 |
| OVHcloud | `2 × USD 8,50 × COP 4.000 × 36` | COP 2.448.000 |

La alternativa técnicamente más barata no es necesariamente la recomendada: HostDime aporta ubicación colombiana, soporte local y cercanía contractual; las opciones internacionales requieren revisar transferencia, residencia de datos y soporte fiscal. Hostinger queda como mejor descartada por riesgo de ubicación y dependencia de promociones.

## Categoría 2 · Backup externo

| Alternativa | Cobertura publicada | Periodicidad/costo | TCO 36 meses |
|---|---|---|---:|
| HostDime Storage como Servicio | Almacenamiento a medida en Colombia | Cotización pendiente | No cerrado |
| Hostinger backup semanal | Incluido en los VPS publicados | COP 0 adicional en el plan | COP 0 |
| OVH backup Premium | Retención/restauración hasta 7 días | Desde USD 1,40/mes = COP 5.600/mes | COP 201.600 |

Se recomienda mantener el principio de 3-2-1 y cotizar HostDime; hasta recibir la cotización, Hostinger/OVH no deben presentarse como respaldo externo de datos en Colombia.

### Criterios ponderados para backup

| Criterio | Peso |
|---|---:|
| Separación física/lógica | 25 % |
| Cifra y transparencia | 20 % |
| Retención/restauración | 20 % |
| Ubicación y tratamiento de datos | 20 % |
| Operación diaria | 15 % |
| Total | 100 % |

| Alternativa | Ubicación | Retención | Evidencia | Puntaje orientativo |
|---|---|---|---|---:|
| OVH Premium | 30 | 100 | 100 | 78,0 |
| Hostinger semanal | 30 | 75 | 100 | 72,5 |
| HostDime Storage | 100 | 80 | 40 | 78,0 |

HostDime y OVH empatan en el puntaje orientativo, pero HostDime no tiene TCO cerrado y OVH aporta evidencia completa. Se recomienda OVH solo como alternativa técnica temporal; la decisión final debe privilegiar residencia en Colombia y una cotización formal.

## Fuentes

- HostDime: https://www.hostdime.com.co/cloud-computing
- HostDime VPS: https://cloudvps.hostdime.com.co/index.php/store/cloud-vps
- Hostinger: https://www.hostinger.com/co/vps-servidor-web
- OVHcloud: https://www.ovhcloud.com/es/vps/
- Colombia Hosting: https://www.colombiahosting.com.co/vps
