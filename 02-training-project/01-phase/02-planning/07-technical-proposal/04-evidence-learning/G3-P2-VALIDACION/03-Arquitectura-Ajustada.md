# Arquitectura ajustada de la propuesta SIGRES

El diagrama siguiente es propio de G3-P2. Ajusta la vista de despliegue de G2 al proveedor, los protocolos, los dos VPS y el respaldo externo pendiente de cotización.

```mermaid
flowchart LR
    Staff["Usuarios administrativos\nAdministrador / Cajero / Mesero"]
    QR["Cliente de menú QR"]

    subgraph Cliente["Dispositivos cliente"]
        Web["Navegador web\nHTTPS 443"]
        Mobile["React Native\nAndroid 8+"]
        QRWeb["Menú QR\nHTTPS 443"]
    end

    subgraph AppVPS["VPS aplicación - HostDime Colombia"]
        API["Laravel API\nREST / JSON"]
        Admin["Web administrativa\nHTML / CSS / JS"]
        Menu["Menú QR"]
        Reverb["Reverb / WebSocket\nWSS 443"]
        Backup["Agente de respaldo\nEjecución diaria"]
    end

    subgraph DataVPS["VPS datos - HostDime Colombia"]
        DB[("MySQL 8+\nInnoDB")]
    end

    Storage[("Almacenamiento externo\nPendiente de cotización")]

    Staff --> Web
    Staff --> Mobile
    QR --> QRWeb

    Web --> Admin
    Web --> Reverb
    Mobile --> API
    Mobile --> Reverb
    QRWeb --> Menu
    QRWeb --> API

    Admin --> API
    Menu --> API
    API --> DB
    Reverb --> API

    API -->|"REST / JSON"| DB
    Backup -->|"MySQL privado / TCP 3306"| DB
    Backup -->|"Copia cifrada / TLS 443"| Storage
```

## Especificación de despliegue

| Nodo o componente | Especificación | Conexión / protocolo | Observación |
|---|---|---|---|
| Dispositivos cliente | Navegador moderno, React Native Android 8+ | HTTPS 443 y WSS 443 | Prueba con 20 usuarios concurrentes |
| VPS aplicación | 4 vCPU, 6 GiB RAM, 120 GiB SSD | Público HTTPS/WSS | Precio publicado: COP 132.000/mes |
| Laravel API | PHP/Laravel, REST y JSON | HTTPS 443 | Respuesta promedio máxima: 2 s |
| Reverb | Eventos de cocina | WSS 443 | Aviso objetivo: máximo 5 s |
| VPS datos | 4 vCPU, 6 GiB RAM, 120 GiB SSD | Red privada | Precio publicado: COP 132.000/mes |
| MySQL | Versión 8.0+ con InnoDB | TCP 3306 privado | Sin exposición pública |
| Agente de respaldo | Ejecución diaria | MySQL privado y TLS 443 externo | RPO objetivo <=24 h |
| Almacenamiento externo | Capacidad a cotizar | TLS 443 | RTO objetivo <=4 h; proveedor y costo pendientes |

## Decisiones técnicas

- El tráfico público de los clientes termina en el VPS de aplicación mediante HTTPS/WSS.
- El VPS de datos no acepta conexiones públicas a MySQL.
- El menú QR, la web administrativa y la app móvil usan la misma API.
- El respaldo diario usa un almacenamiento separado y requiere cifrado.
- El 99 % de disponibilidad es una meta de variante, no una garantía demostrada.
- No se incluye alta disponibilidad inmediata porque requiere infraestructura y costo adicionales.
