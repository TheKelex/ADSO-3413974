# A1 · Formato propio de ficha técnica

Este formato se usa en las cuatro fichas de [A2](./02-Fichas-Tecnicas.md). Se adapta al enfoque de descripción verificable de requisitos de ISO/IEC/IEEE 29148:2018; no se declara certificación ni conformidad formal con esa norma.

## Campos de identificación y condiciones

| N.º | Campo | Contenido que debe registrarse |
|---:|---|---|
| 1 | Identificador y nombre | Código único y nombre neutral del producto o servicio. |
| 2 | Versión y fecha | Versión del documento y fecha de actualización. |
| 3 | Tipo / categoría | Software, servicio, equipo o infraestructura. |
| 4 | Propósito | Necesidad que cubre en SIGRES. |
| 5 | Alcance / componente | Funciones y nodos incluidos; exclusiones explícitas. |
| 6 | Usuarios y cantidad requerida | Cantidad con unidad y fórmula derivada del escenario. |
| 7 | Proveedor / alternativa | Proveedor solo como referencia de costo; no implica selección o contratación. |
| 8 | Plataforma y compatibilidad | Versiones, protocolos, sistemas y límites de compatibilidad. |
| 9 | Normas y requisitos aplicables | RNF/RF, ley o estándar aplicable, distinguiendo obligaciones legales de objetivos del proyecto. |
| 10 | Licencia / modelo de cobro | Licencia, modalidad, periodicidad y obligación de cumplimiento. |
| 11 | Garantía y soporte | Cobertura declarada por proveedor o pendiente de cotizar; no inventar SLA. |
| 12 | Supuestos y dependencias | Volumen, conectividad, equipo existente y demás condiciones de validez. |
| 13 | Criterios de aceptación | Tabla de características medibles: valor, unidad y método de verificación. |
| 14 | Observaciones, fuentes y vigencia | Riesgos, exclusiones, enlaces y fecha de consulta de cada fuente. |

## Registro de características medibles

| ID | Característica | Valor requerido | Unidad | Método / evidencia de verificación |
|---|---|---:|---|---|
| C-01 | [Parámetro] | [Valor] | [Unidad] | [Prueba, medición, documento o herramienta] |
| C-02 | [Parámetro] | [Valor] | [Unidad] | [Prueba, medición, documento o herramienta] |

Una característica solo cuenta como medible si tiene **valor, unidad y método de verificación**. Si es un objetivo propuesto y no una función existente, debe identificarse como meta pendiente de validar.
