# A4 · Dimensionamiento de licencias y dependencias

**Fecha de revisión:** 2026-12-02. Para infraestructura se toma como referencia un proveedor colombiano con centro de datos en Colombia; los precios publicados están expresados en COP y no requieren conversión con la TRM de la variante. Impuestos y condiciones finales deben confirmarse en la cotización/contrato. La arquitectura SIGRES se encuentra en diseño; los paquetes indicados como dependencias son **propuestos**, no descubiertos en un manifiesto de una implementación SIGRES. Deben confirmarse en `composer.json`/`package.json` antes de distribuir el software.

## Componentes de plataforma y licenciamiento

| Componente | Tipo / licencia o términos | Modelo de cobro y cantidad calculada | Costo de referencia | Obligación / decisión |
|---|---|---|---:|---|
| Ubuntu Server LTS o distribución Linux equivalente | Software libre; componentes con licencias individuales (GPL, BSD y otras). | 2 instancias: 1 VM de aplicación + 1 VM de datos; `1 sede × 2 nodos`. | $0 de licencia | Mantener avisos de los componentes cuando se redistribuya una imagen; revisar términos de soporte de la distribución elegida. |
| MySQL Community Server 8.0+ | GPLv2 para la distribución Community; alternativa de licencia comercial de Oracle en otros escenarios. | 1 instancia primaria productiva; no se cobra por usuario en el cálculo. | $0 de licencia | No presentar el software como propietario. Revisar obligaciones GPL antes de redistribuir o integrar el servidor; se propone instalarlo como servicio independiente. |
| PHP 8.x | PHP License 3.01 / BSD modificada, permisiva. | 1 runtime de aplicación; sin tarifa por usuario o núcleo. | $0 | Conservar avisos de copyright/licencia si se redistribuye el runtime. |
| Laravel Framework | MIT. | 1 código base de API; una licencia no equivale a una cuenta de usuario. | $0 | Incluir aviso MIT y texto de licencia en las distribuciones que incorporen el framework. |
| React Native | MIT. | 1 aplicación móvil; cobertura funcional para 60 cuentas y prueba de carga del sistema a 20 concurrentes. | $0 | Conservar avisos MIT; revisar avisos de cada dependencia nativa transitiva al compilar APK. |
| Herramientas de desarrollo (Visual Studio Code y Git) | VS Code: términos de producto de Microsoft, gratuito para uso; Git: GPLv2. | 1 puesto del autor para esta entrega; no se presupuesta suscripción. | $0 | No confundir VS Code con el proyecto Code-OSS; revisar términos del producto y redistribuir avisos de Git si se empaqueta. |
| Repositorio y control de versiones (GitHub Free) | Servicio propietario con nivel Free; los commits y el repositorio del fork son públicos según configuración actual. | 1 propietario + 1 revisor = 2 cuentas; no usar datos personales ni secretos. | $0 en nivel Free consultado; sujeto a términos y límites del plan | Respetar términos de uso, no subir secretos/datos reales y guardar copias independientes del historial. |
| VPS de aplicación (HostDime Colombia Cloud VPS Superior) | Infraestructura como servicio; plan en Data Center Nebula, Colombia. | 1 VPS para 1 sede; 4 vCPU/6 GiB/120 GiB SSD. Se toma pago mensual, sin prepago anual. | COP 132.000/mes; COP 116.160/mes equivalente con prepago anual | El proveedor publica SLA de 99,9 %; revisar las políticas vigentes. La ficha de la solución anuncia 10 Mbps (~3 TB/mes), mientras el portal de compra menciona transferencia ilimitada con asterisco: confirmar el límite/política contractual. |
| VPS de datos (HostDime Colombia Cloud VPS Superior) | Infraestructura como servicio; plan en Data Center Nebula, Colombia. | 1 VPS separado para MySQL, con recursos iguales a FT-INF-02. | COP 132.000/mes; COP 116.160/mes equivalente con prepago anual | Restringir puerto 3306 a red privada; el plan no crea una réplica ni alta disponibilidad de SIGRES. |
| Almacenamiento externo de respaldos (HostDime Storage como Servicio) | Almacenamiento como servicio; proveedor colombiano. | Capacidad y retención a definir según RPO y volumen; cotización a medida. | Pendiente de cotización; excluido de A6 | No se publica tarifa en la fuente consultada. Cifrar respaldos, usar credenciales limitadas y probar restauración; confirmar ubicación y términos de tratamiento de datos. |

### Cálculo de infraestructura de referencia

- Cómputo: `(1 VPS aplicación + 1 VPS datos) × COP 132.000/VPS-mes = COP 264.000/mes`.
- Costo de los dos VPS: `COP 3.168.000/12 meses` o `COP 9.504.000/36 meses`, antes de impuestos del proveedor, ajustes de tarifa o servicios adicionales. No se aplica el descuento de prepago anual en el comparativo.
- Almacenamiento externo de respaldos: tarifa pendiente de cotización; está excluido del total de A6. El subtotal/total de A6 debe actualizarse cuando se obtenga una cotización colombiana para capacidad, retención y frecuencia requeridas.

## Inventario inicial de dependencias previstas para el código

No hay repositorio de código SIGRES con manifiestos `composer.json` o `package.json` para auditar todavía. Por ello, esta lista registra candidatas de la arquitectura seleccionada y **no afirma que estén instaladas**. Licencia verificada en los repositorios oficiales el 2026-12-02:

| Dependencia prevista | Área | Licencia declarada | Fuente de licencia | Obligación / alerta |
|---|---|---|---|---|
| `laravel/framework` | Backend PHP | MIT | [Repositorio Laravel Framework · LICENSE.md](https://github.com/laravel/framework/blob/12.x/LICENSE.md) | Conservar copyright y licencia; inspeccionar dependencias transitivas al congelar versión. |
| `laravel/sanctum` | Autenticación API | MIT | [Repositorio Laravel Sanctum · LICENSE.md](https://github.com/laravel/sanctum/blob/4.x/LICENSE.md) | Conservar aviso MIT y revisar que la versión elegida sea compatible con Laravel. |
| `laravel/reverb` | Eventos WebSocket para cocina | MIT | [Repositorio Laravel Reverb · LICENSE.md](https://github.com/laravel/reverb/blob/main/LICENSE.md) | Conservar aviso; dimensionar un worker/servicio en el nodo de aplicación y probar RNF-17. |
| `react-native` | App Android para meseros | MIT | [Repositorio React Native · LICENSE](https://github.com/react/react-native/blob/main/LICENSE) | Conservar aviso MIT y revisar licencias de módulos nativos transitivos del APK. |
| `axios` | Cliente HTTP/API | MIT | [Repositorio Axios · LICENSE](https://github.com/axios/axios/blob/v1.x/LICENSE) | Conservar aviso MIT; mantener versión fijada y actualizar ante avisos de seguridad. |

Todas las licencias directas listadas son permisivas MIT; esto no sustituye el análisis de dependencias transitivas. Antes del primer release: generar SBOM, escanear licencias desde los manifiestos fijados y revisar GPL/AGPL u obligaciones de atribución. No incluir código de terceros sin licencia verificable.

## Licencia propuesta para el software SIGRES

**Propuesta condicionada: MIT**, porque permite uso y modificación comercial y académica con baja fricción, exigiendo conservar el aviso de copyright y licencia. SIGRES aún está en fase documental y no hay implementación propia publicada. Antes de añadir `LICENSE` o liberar código se debe confirmar por escrito la titularidad y autorización de todas las personas que aporten código, revisar material del equipo y separar licencias de terceros. La selección de MIT no convierte los artefactos grupales del SRS en propiedad individual.

## Fuentes de precios y licencias consultadas

1. [HostDime Colombia · Computación en la Nube](https://www.hostdime.com.co/cloud-computing), consulta 2026-12-02: VPS Superior COP 132.000/mes (pago mensual) o COP 116.160/mes con prepago anual; 4 vCPU, 6 GiB RAM, 120 GiB SSD; centro de datos en Colombia. La misma página anuncia 10 Mbps (~3 TB/mes); validar el límite contractual.
2. [HostDime Colombia · Portal de planes Cloud VPS](https://cloudvps.hostdime.com.co/index.php/store/cloud-vps), consulta 2026-12-02: lista el VPS Superior a COP 132.000/mes y declara transferencia ilimitada con asterisco; confirmar la política aplicable con el proveedor.
3. [HostDime Colombia · Storage como Servicio](https://www.hostdime.com.co/cloud-computing), consulta 2026-12-02: servicio disponible a medida, sin tarifa pública identificada; solicitar cotización. No incluido en A6.
4. [Licencia de PHP](https://www.php.net/license/), consulta 2026-12-02: PHP License v3.01 / BSD modificada para el código PHP.
5. [Licencia de Laravel](https://laravel.com/docs/12.x/license), consulta 2026-12-02: MIT.
6. [W3C GitHub · Git](https://github.com/git/git/blob/master/COPYING), consulta 2026-12-02: GPLv2.
7. La variante A y la TRM/IVA de referencia provienen de `Rubricas_G3.md`, Anexos A y D; no son cotizaciones de proveedor. La TRM no se usa para los precios publicados en COP de HostDime.
