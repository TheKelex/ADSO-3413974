# G3 · Producto 1 · Especificaciones técnicas

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 · Especificaciones técnicas |
| Usuario de GitHub del autor | TheKelex |
| Ficha | 3413974 |
| Variante del escenario | A, seleccionada por el aprendiz como supuesto de trabajo; el instructor no asignó variante individual. |
| Caso de estudio | SIGRES · Sistema Integral de Gestión para Restaurantes |
| Última actualización | 2026-12-02 |
| Plazo de entrega | 2026-12-05, 6:00 a. m. |

La decisión y conciliación con el SRS están en [00-Decisión-de-Variante.md](./00-Decisión-de-Variante.md). En particular, el sistema se dimensiona para 20 concurrentes por RNF-16 aunque la previsión de variante A sea 15; la meta de disponibilidad del ejercicio es 99 %, frente al mínimo de 95 % del SRS.

## 2. Qué reutilicé de mi trabajo del año

| Artefacto | Origen | Reutilización |
|---|---|---|
| Requisitos y restricciones SIGRES | `03-execute/28-week/02-optional-activity/SRS - SIGRES.docx` | Seleccioné requisitos de rendimiento, seguridad, disponibilidad y tecnologías como criterios medibles. |
| Plataforma y arquitectura | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-ARTEFACTOS-DISEÑO/` | Reutilicé Laravel, MySQL, React Native y los nodos app/datos; dimensioné la propuesta para variante A, referencié VPS de un proveedor colombiano y dejé el almacenamiento externo pendiente de cotización. |
| Modelo de datos y reglas | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-DATOS-VERIFICACION/` | Reutilicé las tablas de usuario, pedido, factura e inventario para definir protección de datos y necesidades de almacenamiento. |
| Mockup e insumo normativo interno | `03-execute/14-week/02-optional-activity/MockUp SIGRES.pptx` y `Normativa del Proyecto-1.docx` | Se usan como contexto de interfaz y decisiones internas; las reglas internas no se presentan como ley. |

## 3. Qué ajusté o construí desde cero

| Artefacto | Ajuste / construcción | Motivo |
|---|---|---|
| Variante | Registré selección propia de A y su diferencia frente a los requisitos concurrentes y de disponibilidad del SRS. | Parámetros de la rúbrica no asignados individualmente. |
| A1/A2 | Construí un formato de 14 campos y cuatro fichas con metas y métodos de prueba cuantificados. | Rúbrica exige un formato usado en todas las fichas y 6+ mediciones por ficha. |
| A3/A4 | Vinculé normas, obligaciones de licencia, precios cloud y paquetes propuestos; separé requisitos internos de obligaciones legales. | Verificación normativa, licenciamiento y compatibilidad. |
| A5/A6 | Derivé capacidad y costos por fórmula, con horizonte 12/36 meses, 10 tareas de esfuerzo y reserva basada en valor esperado. | Coherencia con variante, arquitectura y tope del primer año. |

## 4. Enlaces a los entregables

- [x] A1. [Formato de ficha técnica](./01-Formato-Ficha-Tecnica.md)
- [x] A2. [Cuatro fichas técnicas diligenciadas](./02-Fichas-Tecnicas.md)
- [x] A3. [Referentes técnicos y normativos](./03-Referentes-Tecnicos.md)
- [x] A4. [Dimensionamiento de licencias y dependencias](./04-Licencias-y-Dependencias.md)
- [x] A5. [Estimación de condiciones técnicas](./05-Condiciones-Tecnicas.md)
- [x] A6. [Estimación económica preliminar con fórmulas vivas](./06-Estimacion-Preliminar.xlsx): cuatro hojas de cálculo para costos a 12/36 meses, esfuerzo, riesgos y supuestos/fuentes.

La estimación A6 da COP 23.583.420 para el primer año con IVA, frente al tope de COP 45.000.000; a 36 meses estima COP 38.156.160 con IVA. Incluye los dos VPS de HostDime Colombia al precio mensual publicado, pero excluye el almacenamiento externo de respaldos porque requiere cotización; no es un costo integral cerrado.

## 5. Autoevaluación de mínimos

| Mínimo | Conteo / estado |
|---|---|
| Fichas diligenciadas / características medibles por ficha | 4 / 7 o más |
| Referentes técnicos / normas obligatorias incluidas | 5 / sí |
| Componentes de licencias / dependencias previstas | 10 / 5 |
| Parámetros técnicos cuantificados | 13 |
| Ítems de esfuerzo para A6 | 10 |
| Hojas / fórmulas vivas de A6 | 4 hojas / 53 fórmulas; paquete XLSX y fórmulas inspeccionados |

## 6. Historial de trabajo

| Fecha | Avance | Commit |
|---|---|---|
| 2026-12-02 | Registré ADR, decisión de variante y formato base de las fichas técnicas. | [`2423fcd`](https://github.com/TheKelex/ADSO-3413974/commit/2423fcdb0228de6b8ef9851d724a197a3812ac88) · [Subida ADR y formato ficha](https://github.com/TheKelex/ADSO-3413974/commit/2423fcdb0228de6b8ef9851d724a197a3812ac88) |
| 2026-12-02 | Diligencié las fichas técnicas de software e infraestructura. | [`afd3710`](https://github.com/TheKelex/ADSO-3413974/commit/afd37108e4add748c645cd9825eced48b7894f35) · [Subida de ficha tecnica](https://github.com/TheKelex/ADSO-3413974/commit/afd37108e4add748c645cd9825eced48b7894f35) |
| 2026-12-02 | Registré referentes técnicos, normativa y estándares aplicables. | [`41497b3`](https://github.com/TheKelex/ADSO-3413974/commit/41497b3bd11ced2ad6d82f0db39006142fc90257) · [Subida de referentes tecnicos / leyes](https://github.com/TheKelex/ADSO-3413974/commit/41497b3bd11ced2ad6d82f0db39006142fc90257) |
| 2026-12-03 | Diligencié licencias, dependencias y dimensionamiento de componentes. | [`0ae86c3`](https://github.com/TheKelex/ADSO-3413974/commit/0ae86c3495b466f994b450dad72c3ef76632dfb8) · [Licencias y dependencias](https://github.com/TheKelex/ADSO-3413974/commit/0ae86c3495b466f994b450dad72c3ef76632dfb8) |
| 2026-12-03 | Documenté capacidad, rendimiento, respaldo, RPO y RTO como condiciones técnicas. | [`607bcf4`](https://github.com/TheKelex/ADSO-3413974/commit/607bcf437be70d86fa7e5c8ac6632f1c64121686) · [Condiciones tecnicas](https://github.com/TheKelex/ADSO-3413974/commit/607bcf437be70d86fa7e5c8ac6632f1c64121686) |
| 2026-12-03 | Agregué la estimación económica A6 con hojas y fórmulas de cálculo. | [`ba44c96`](https://github.com/TheKelex/ADSO-3413974/commit/ba44c96fa240f36a175946a4fd6000bb0a0ca2a7) · [Estimacion (Excel)](https://github.com/TheKelex/ADSO-3413974/commit/ba44c96fa240f36a175946a4fd6000bb0a0ca2a7) |

## 7. Fuentes consultadas

| Fuente | Fecha de consulta | Uso |
|---|---|---|
| SRS SIGRES (`03-execute/28-week/02-optional-activity/SRS - SIGRES.docx`) | 2026-12-02 | Requisitos funcionales, rendimiento, disponibilidad y stack permitido. |
| [Función Pública · Ley 1581 de 2012](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981) | 2026-12-02 | Protección de datos personales. |
| [Función Pública · Decreto 1074 de 2015](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608) | 2026-12-02 | Decreto Único Reglamentario; verificación de reglamentación aplicable. |
| [Función Pública · Ley 23 de 1982](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431) | 2026-12-02 | Derechos de autor. |
| [Comunidad Andina · Normativa Andina](https://www.comunidadandina.org/normativa-andina/) | 2026-12-02 | Portal oficial para localizar la Gaceta de la Decisión 351 de 1993. |
| [W3C · WCAG 2.2](https://www.w3.org/TR/WCAG22/) | 2026-12-02 | Estándar de accesibilidad web. |
| [ISO · ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html) | 2026-12-02 | Referencia para especificaciones verificables. |
| [HostDime Colombia · Computación en la Nube](https://www.hostdime.com.co/cloud-computing) y [portal de planes Cloud VPS](https://cloudvps.hostdime.com.co/index.php/store/cloud-vps) | 2026-12-02 | Precio publicado del VPS Superior en COP y alojamiento en centro de datos colombiano; almacenamiento externo requiere cotización. |
| [PHP License](https://www.php.net/license/) y repositorios oficiales de paquetes enlazados en A4 | 2026-12-02 | Verificación de licencias de runtime y dependencias propuestas. |
| [Rúbrica G3](../../ADSO-3413974/02-training-project/01-phase/02-planning/07-technical-proposal/03-support-material/Rubricas_G3.md), Anexos A y D | 2026-12-02 | Variante, TRM, IVA y convenciones de cálculo. |

## 8. Uso de herramientas de IA

| Herramienta | Uso | Parte | Verificación |
|---|---|---|---|
| Copilot en VS Code | Apoyo para organizar borradores, derivar medidas y revisar coherencia entre requisitos y fichas. | A1–A6 | Revisión de fuentes oficiales, aritmética con fórmulas, ejecución/verificación de hojas y revise / corregi todo el contenido elaborado con Copilot. |

## 9. Declaración de autoría

Declaro que estos artefactos son de mi autoría, que los insumos reutilizados y las fuentes están identificados, que el uso de IA está declarado y que puedo explicar cada decisión y cálculo en la verificación oral. La variante A fue elegida por mí ante la falta de asignación individual; no la atribuyo al instructor. No incluyo datos personales reales ni contratos de terceros.

Usuario de GitHub: TheKelex · Fecha: 2026-12-02.
