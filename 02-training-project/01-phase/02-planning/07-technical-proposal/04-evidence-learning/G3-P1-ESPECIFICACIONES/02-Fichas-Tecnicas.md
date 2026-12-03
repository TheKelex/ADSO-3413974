# A2 · Fichas técnicas de SIGRES

**Escenario:** variante A seleccionada por la falta de asignación.

## FT-SW-01 · SIGRES, aplicación web y móvil

| Campo | Especificación |
|---|---|
| Versión y fecha | Borrador 1.0 · 2026-12-02 |
| Tipo / categoría | Software de gestión para restaurante |
| Propósito | Centralizar pedidos, cocina, menú, caja, mesas e inventario; proveer menú QR de consulta. |
| Alcance / componente | Web administrativa, API PHP/Laravel, aplicación móvil de meseros React Native y menú QR. No incluye domicilios ni pasarela externa de pago. |
| Usuarios y cantidad requerida | Variante A: 60 cuentas totales y pico previsto de 15 concurrentes. Capacidad de aceptación: al menos 20 concurrentes por RNF-16. |
| Proveedor / alternativa | Desarrollo propuesto para SIGRES; no existe aún un producto SIGRES desplegado. |
| Plataforma y compatibilidad | Android 8.0 / API 26 o superior; navegadores modernos; API REST HTTPS; eventos de cocina por WSS. |
| Normas y requisitos aplicables | SRS RF-01–RF-17 y RNF-01–RNF-31; Ley 1581 y Decreto 1074 para datos personales; WCAG 2.2 como objetivo de accesibilidad web. |
| Licencia / modelo de cobro | Licenciamiento propio propuesto: MIT, sujeto a confirmar titularidad y permisos de todos los autores antes de publicar el código. |
| Garantía y soporte | A definir contractualmente; para el ejercicio se presupuestan 4 h de soporte al mes, no un SLA ya contratado. |
| Supuestos y dependencias | Una sede; conectividad para operaciones en tiempo real; los equipos de usuarios son existentes o se cotizan aparte. Las fórmulas de capacidad usan 20 usuarios concurrentes del SRS. |

### Criterios medibles de aceptación propuestos

| ID | Característica | Valor requerido | Unidad | Método / evidencia |
|---|---|---:|---|---|
| C-01 | Cuentas de usuario administrables | 60 | cuentas | Conteo de usuarios activos y asignación de roles en prueba funcional. |
| C-02 | Capacidad de concurrencia | 20 | usuarios simultáneos | Prueba de carga de 5 min, alineada con RNF-16; verificar degradación promedio ≤2× la carga baja. |
| C-03 | Respuesta de endpoints REST | ≤2 | segundos | JMeter/Postman a 15 usuarios concurrentes; menú y registro de pedido promedio <1 s (RNF-13). |
| C-04 | Carga inicial de web administrativa | ≤4 | segundos | Chrome DevTools, DOMContentLoaded, conexión de 10 Mbps (RNF-14). |
| C-05 | Carga de contenido inicial del menú QR | ≤3 | segundos | Medición LCP con PageSpeed Insights en conexión móvil equivalente a 20 Mbps (RNF-15). |
| C-06 | Notificación del pedido en cocina | ≤5 | segundos | Cronometrar 10 confirmaciones consecutivas desde mesero hasta panel de cocina (RNF-17). |
| C-07 | Disponibilidad objetivo del escenario | 99,0 | % mensual durante 07:00–23:00 | Registro de incidentes: `(minutos de servicio / minutos programados) × 100`; verificar mes calendario. Meta de variante A, superior al mínimo 95 % del SRS RNF-18. |
| C-08 | Compatibilidad móvil mínima | Android 8 / API 26 | nivel de API | Instalar APK y probar consulta de menú, pedido y estado en dispositivo compatible (RNF-31). |
| C-09 | Comunicación de clientes | TLS 1.2 o superior | versión de protocolo | Inspeccionar certificado y negociación HTTPS/WSS del entorno de prueba (RNF-03). |

**Resultado:** todos los criterios son metas de aceptación; hasta implementar y probar SIGRES, se encuentran pendientes.

## FT-SW-02 · MySQL Community Server

| Campo | Especificación |
|---|---|
| Versión y fecha | Borrador 1.0 · 2026-12-02 |
| Tipo / categoría | Sistema de gestión de base de datos relacional |
| Propósito | Persistir usuarios, mesas, menú, pedidos, pagos, facturas e inventario con integridad transaccional. |
| Alcance / componente | Una instancia productiva para una sede; una instancia de ensayo se provisiona temporalmente durante construcción. Réplica de alta disponibilidad no está incluida en esta estimación base. |
| Usuarios y cantidad requerida | 1 instancia productiva de base de datos; 20 usuarios simultáneos del sistema. Fórmula de instancia: 1 sede × 1 instancia primaria. |
| Proveedor / alternativa | MySQL Community; el hosting se estima por separado en FT-INF-02. |
| Plataforma y compatibilidad | MySQL 8.0 o superior, InnoDB, conexiones privadas desde la API Laravel, TLS para conexiones remotas. |
| Normas y requisitos aplicables | SRS RNF-19 y RNF-29; Ley 1581 / Decreto 1074 para datos personales; controles de seguridad del proyecto. |
| Licencia / modelo de cobro | GPLv2 para la distribución Community; sin tarifa por núcleo o usuario. Verificar obligaciones si se redistribuye o integra el servidor. |
| Garantía y soporte | Software comunitario sin garantía comercial del proyecto; soporte operativo presupuestado como horas de servicio. |
| Supuestos y dependencias | Una sede, un primario; datos transaccionales relacionales; respaldo diario en almacenamiento distinto al servidor. |

### Criterios medibles de aceptación propuestos

| ID | Característica | Valor requerido | Unidad | Método / evidencia |
|---|---|---:|---|---|
| C-01 | Versión mínima | MySQL 8.0 | versión mayor | Ejecutar `SELECT VERSION()` en el motor instalado (RNF-29). |
| C-02 | Instancias productivas | 1 | instancia | Inventario de despliegue para una sede. |
| C-03 | Capacidad del nodo DB | 4 vCPU, 6 GiB RAM, 120 GiB SSD | recursos de VM | Comparar configuración del plan contratado con el panel de infraestructura. |
| C-04 | Capacidad de prueba | 20 | sesiones de usuario simultáneas | Ejecutar carga SIGRES concurrente por 5 min y revisar errores y tiempos (RNF-16). |
| C-05 | Frecuencia de respaldo | 1 cada 24 h | respaldo | Revisar ejecución diaria y archivo en cuenta/ubicación distinta (RNF-20). |
| C-06 | Objetivo de punto de recuperación | ≤24 | horas (RPO) | Comparar marca temporal del respaldo restaurado con el corte; supuesto del diseño, requiere aprobación. |
| C-07 | Objetivo de tiempo de recuperación | ≤4 | horas (RTO) | Simulacro cronometrado de restauración; supuesto del diseño, requiere aprobación. |
| C-08 | Acceso del motor | Solo red privada, TCP 3306 | regla de red/puerto | Escaneo autorizado desde segmento de aplicación y desde una red externa controlada. |

## FT-INF-01 · Máquina virtual para aplicación

| Campo | Especificación |
|---|---|
| Versión y fecha | Borrador 1.0 · 2026-12-02 |
| Tipo / categoría | Infraestructura como servicio (VM de aplicación) |
| Propósito | Alojar la API Laravel, web administrativa, menú QR y eventos de cocina. |
| Alcance / componente | Un nodo productivo para una sede; no incluye balanceador ni segunda zona de disponibilidad. |
| Usuarios y cantidad requerida | 1 VM productiva: `1 sede × 1 nodo inicial`; dimensionada para 20 usuarios activos y sujeta a prueba de carga. |
| Proveedor / alternativa | HostDime Colombia Cloud VPS Superior, en su Data Center Nebula en Colombia; precio público de referencia, sujeto a validar condiciones en P2. |
| Plataforma y compatibilidad | Linux Ubuntu Server 24.04 LTS o equivalente; PHP/Laravel; HTTPS/WSS por 443; administración SSH restringida. |
| Normas y requisitos aplicables | SRS RNF-03, RNF-13–RNF-18, RNF-28 y RNF-30; meta de disponibilidad de variante A. |
| Licencia / modelo de cobro | VPS por recurso, tarifa pública de COP 132.000/mes con pago mensual; opción anual equivalente a COP 116.160/mes con prepago. Incluye 4 vCPU, 6 GiB RAM y 120 GiB SSD. |
| Garantía y soporte | El proveedor publica SLA de 99,9 % y soporte 24/7; verificar alcance, exclusiones e impuestos en las condiciones antes de contratar. |
| Supuestos y dependencias | Separar base de datos en nodo propio (FT-INF-02); TLS termina en proxy web. La ficha comercial indica 10 Mbps (~3 TB/mes), mientras el portal de compra menciona transferencia ilimitada con asterisco: confirmar el límite/política aplicable. |

### Criterios medibles de aceptación

| ID | Característica | Valor requerido | Unidad | Método / evidencia |
|---|---|---:|---|---|
| C-01 | Procesamiento | 4 | vCPU | Panel de VM o contrato. |
| C-02 | Memoria RAM | 6 | GiB | Panel de VM o contrato. |
| C-03 | Disco SSD | 120 | GiB | Panel de VM y `df -h` en el sistema invitado. |
| C-04 | Ancho de banda/transferencia publicado | 10 Mbps (~3 TB/mes) | por VPS | Validar límite contractual; contrastar la ficha comercial con el portal de compra, que indica transferencia ilimitada con asterisco. |
| C-05 | Conexiones públicas de servicio | TCP 443 | puerto | Escaneo desde red autorizada; HTTPS y WSS activos. |
| C-06 | Acceso administrativo | SSH restringido a IP autorizada | regla de firewall | Inspección de firewall y prueba externa autorizada. |
| C-07 | Arquitectura | 1 | nodo de aplicación | Verificar inventario y diagrama de despliegue; identificar explícitamente el punto único de falla. |

## FT-INF-02 · Máquina virtual para base de datos

| Campo | Especificación |
|---|---|
| Versión y fecha | Borrador 1.0 · 2026-12-02 |
| Tipo / categoría | Infraestructura como servicio (VM de datos) |
| Propósito | Ejecutar MySQL Community sin exponer el puerto de base de datos a Internet. |
| Alcance / componente | Un nodo MySQL primario para una sede; respaldos separados en almacenamiento de objetos. |
| Usuarios y cantidad requerida | 1 VPS productivo: `1 sede × 1 primario`; dimensionado para una capacidad SIGRES de 20 concurrentes, sujeto a prueba de carga. |
| Proveedor / alternativa | HostDime Colombia Cloud VPS Superior, en su Data Center Nebula en Colombia; precio público de referencia, sujeto a validar condiciones en P2. |
| Plataforma y compatibilidad | Linux Ubuntu Server 24.04 LTS o equivalente, MySQL 8.0+, InnoDB, disco SSD y red privada con la VM de aplicación. |
| Normas y requisitos aplicables | SRS RNF-19, RNF-20, RNF-29; Ley 1581 y Decreto 1074 para datos personales. |
| Licencia / modelo de cobro | VPS por recurso, tarifa pública de COP 132.000/mes con pago mensual; opción anual equivalente a COP 116.160/mes con prepago. Incluye 4 vCPU, 6 GiB RAM y 120 GiB SSD. MySQL Community GPLv2 no tiene tarifa de licencia. |
| Garantía y soporte | El proveedor publica SLA de 99,9 % y soporte 24/7; verificar alcance, exclusiones e impuestos en las condiciones antes de contratar. No se presupone alta disponibilidad de la solución SIGRES. |
| Supuestos y dependencias | El costo base no incorpora réplica. El almacenamiento externo de respaldos se contrataría aparte y requiere cotización; su costo está excluido de A6. Puerto 3306 únicamente en la red privada de aplicación. El límite de tráfico del VPS debe confirmarse antes de contratar. |

### Criterios medibles de aceptación

| ID | Característica | Valor requerido | Unidad | Método / evidencia |
|---|---|---:|---|---|
| C-01 | Procesamiento | 4 | vCPU | Panel de VM o contrato. |
| C-02 | Memoria RAM | 6 | GiB | Panel de VM o contrato. |
| C-03 | Disco SSD | 120 | GiB | Panel de VM y `df -h`. |
| C-04 | Ancho de banda/transferencia publicado | 10 Mbps (~3 TB/mes) | por VPS | Validar límite contractual; contrastar la ficha comercial con el portal de compra, que indica transferencia ilimitada con asterisco. |
| C-05 | Puerto MySQL | TCP 3306 privado, sin exposición pública | regla de red | Revisar firewall y probar conexión desde aplicación y desde segmento no autorizado. |
| C-06 | Persistencia | InnoDB con transacciones ACID | motor/configuración | Verificar motor de tablas y prueba de transacción/reinicio (RNF-19). |
| C-07 | Copia externa | 1 cada 24 h | respaldo/día | Comprobar archivo diario en cuenta/ubicación separada y ejecutar restauración (RNF-20). |

### Fuentes de precios de infraestructura

Precios públicos consultados el 2026-12-02: [HostDime Colombia · Computación en la Nube](https://www.hostdime.com.co/cloud-computing) y [portal de planes Cloud VPS](https://cloudvps.hostdime.com.co/index.php/store/cloud-vps). El plan VPS Superior publica COP 132.000/mes con pago mensual (o COP 116.160/mes con prepago anual), 4 vCPU, 6 GiB RAM y 120 GiB SSD. El proveedor indica que su Data Center Nebula está en Colombia. La ficha de la solución anuncia 10 Mbps (~3 TB/mes), mientras el portal de compra menciona transferencia ilimitada con asterisco; validar el límite contractual. El almacenamiento externo como servicio se cotiza a medida y no tiene precio público en la fuente consultada; está pendiente de cotización y no se incluye en A6. Valores sujetos a cambios e impuestos.
