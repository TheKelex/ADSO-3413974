# G3 · Producto 2 · Propuesta técnica y validación

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 · Propuesta técnica y validación |
| Usuario de GitHub del autor | TheKelex |
| Ficha | 3413974 |
| Variante del escenario | A, seleccionada por el aprendiz porque el instructor no asignó variante individual |
| Caso de estudio | SIGRES · Sistema Integral de Gestión para Restaurantes |
| Fecha de última actualización | 2026-12-04 |
| Plazo de entrega | 2026-12-05, 6:00 a. m. |

La decisión de variante está documentada en [la decisión de variante de G3-P1](../G3-P1-ESPECIFICACIONES/00-Decisión-de-Variante.md). P2 mantiene 60 usuarios totales, pico operativo de 15 y capacidad objetivo de 20 concurrentes.

## 2. Qué reutilicé

| Artefacto | Origen | Cómo lo reutilicé |
|---|---|---|
| Vista de despliegue y arquitectura | G2-P1 | Reutilicé los nodos cliente, aplicación, datos y respaldo, ajustados a dos VPS, red privada y HostDime Colombia |
| Modelo de datos y políticas | G2-P2 | Vinculé MySQL, respaldo diario, RPO y RTO con la propuesta |
| SRS SIGRES | Carpeta del programa | Retomé RNF de 20 usuarios, respuesta, disponibilidad, Android y respaldo |
| Fichas y estimación A5/A6 | G3-P1 | Reutilicé capacidad, recursos, costos y supuestos; no repetí cifras sin trazabilidad |

## 3. Qué ajusté o construí desde cero

| Artefacto | Cambio construido | Motivo |
|---|---|---|
| B1 | Comparativo de cómputo y respaldo con criterios ponderados y TCO 36 meses | Cumplir análisis de proveedores |
| B2 | Presupuesto con fórmulas, 8 categorías, margen, IVA y trazabilidad | Mantener coherencia con P1 y arquitectura |
| B3 | Propuesta propia, diagrama ajustado, EDT y matriz de riesgos | Construir documentación negociable |
| B4 | Presentación de 10 diapositivas | Preparar exposición a contraparte |
| B5 | Acta, sugerencias, ajustes y control de la reunión | Documentar validación |
| B6 | Contrato, términos de referencia y ANS | Preparar verificación contractual |
| B7 | Versión 1.1 y registro de cambios | Documentar ajustes después de validación |

## 4. Enlaces a los entregables

- [x] B1. [Análisis comparativo de proveedores](./01-Analisis-Comparativo.md)
- [x] B2. [Presupuesto de software y hardware](./02-Presupuesto.xlsx)
- [x] B3. [Propuesta técnica y arquitectura](./03-Propuesta-Tecnica.md)
- [x] B3. [Diagrama de despliegue ajustado](./03-Arquitectura-Ajustada.md)
- [x] B4. [Guion de la presentación](./04-Presentacion.md) · [Presentación](./04-Presentacion.pptx)
- [x] B5. [Acta de validación](./05-Acta-Validacion.md)
- [x] B6. [Contrato, términos de referencia y ANS](./06-Contrato-TDR-ANS.md)
- [x] B7. [Control de cambios y propuesta v1.1](./07-Propuesta-v1.1.md)

## 5. Autoevaluación de mínimos

| Mínimo | Conteo |
|---|---|
| Categorías / alternativas por categoría | 2 / 3 en cómputo y 3 en respaldo |
| Criterios ponderados | 5 criterios, peso total 100 % |
| TCO 36 meses | Alternativa recomendada y mejor descartada por categoría |
| Presupuesto | Fórmulas; 8 categorías; directos/indirectos; únicos/recurrentes; contingencia; IVA; margen; trazabilidad |
| Propuesta | 12 secciones; diagrama propio ajustado; 6 riesgos; EDT de 10 tareas |
| Presentación | 10 diapositivas |
| Acta | Validación confirmada por cuchau115; [evidencia de la reunión](./05-Reunion-Validacion.jpeg) |
| Ajustes técnicos | 2 parámetros con antes/después |
| Contrato / términos / ANS | 10 elementos; 6 requisitos; 3 métricas |

## 6. Historial de trabajo

| Fecha | Entregable / cambio | Commit |
|---|---|---|
| 2026-12-04 | Análisis comparativo | [8d26171](https://github.com/TheKelex/ADSO-3413974/commit/8d26171a3d2bde6221960cd65627c8fe5e6b4271) |
| 2026-12-04 | Presupuesto en Excel | [382dffd](https://github.com/TheKelex/ADSO-3413974/commit/382dffd697e7e7a2e39377e9e5830918689883dd) |
| 2026-12-04 | Arquitectura propuesta | [1d5b1ca](https://github.com/TheKelex/ADSO-3413974/commit/1d5b1caac447fbb2f4097c1124ac475fa104e37e) |
| 2026-12-04 | Propuesta técnica | [db03e8f](https://github.com/TheKelex/ADSO-3413974/commit/db03e8f18c5cf522c8d1740a4b36e35e80ebf1e1) |
| 2026-12-04 | Guion de presentación para trabajar con la contraparte | [b57ec05](https://github.com/TheKelex/ADSO-3413974/commit/b57ec05151f11818658c6e0d37542147d73ca9c8) |
| 2026-12-04 | Acta de validación y contrato TDR | [115a789](https://github.com/TheKelex/ADSO-3413974/commit/115a7891f32efcfcfde183ff6062e143f8c02ac7) |
| 2026-12-04 | Propuesta versión 1.1 | [6cc1feb](https://github.com/TheKelex/ADSO-3413974/commit/6cc1febdaa5e1dfa3f5e5747736be393728ae647) |

La [historia completa de commits del repositorio](https://github.com/TheKelex/ADSO-3413974/commits) muestra publicaciones de G3-P1 el 3 de diciembre y de G3-P2 el 4 de diciembre de 2026.

## 7. Fuentes consultadas

| Fuente | Fecha | Uso |
|---|---|---|
| [HostDime Colombia · Cloud](https://www.hostdime.com.co/cloud-computing) | 2026-12-02 | VPS, ubicación en Colombia y SLA publicado |
| [HostDime · Portal VPS](https://cloudvps.hostdime.com.co/index.php/store/cloud-vps) | 2026-12-02 | Precio público COP 132.000/mes |
| [Hostinger Colombia · VPS](https://www.hostinger.com/co/vps-servidor-web) | 2026-12-04 | Alternativa VPS y respaldo semanal |
| [OVHcloud · VPS](https://www.ovhcloud.com/es/vps/) | 2026-12-04 | Alternativa VPS y backup |
| [Colombia Hosting · VPS](https://www.colombiahosting.com.co/vps) | 2026-12-04 | Alternativa nacional; plan y tarifa requieren cotización |

## 8. Uso de IA

| Herramienta | Uso | Parte | Verificación |
|---|---|---|---|
| Copilot en VS Code | Organización documental, cálculos y coherencia | B1-B7 | Contraste de cifras con P1, revisión de fórmulas y fuentes públicas |
| Gemini Notebook | Generacion de diapositivas | B4 | Verifique lo diseñado, orqueste cambios y realiza la sustenacion ante la contraparte |

## 9. Declaración de autoría

Declaro que este producto fue construido sobre los artefactos propios de SIGRES y ajustado para G3-P2. La propuesta fue validada con cuchau115, según consta en el acta y la evidencia de la reunión. Los datos personales reales no se incluyen.

Usuario de GitHub: TheKelex · Fecha: 2026-12-04.
