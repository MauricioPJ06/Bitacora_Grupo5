# Datos y evidencias: Defensas frente a ataques adversariales y envenenamiento de datos en modelos de IA del sector bancario: una revisión sistemática (2024–2026)

## Autores
* Mauricio Farod Palma Juipa, Universidad Tecnológica del Perú. Correo: U23218262@utp.edu.pe | ORCID: [0000-0000-0000-0000]
* Néstor Ángelo Preciado Quispe, Universidad Tecnológica del Perú. Correo: U21310897@utp.edu.pe | ORCID: [0000-0000-0000-0000]

## Artículo asociado
**Título:** Defensas frente a ataques adversariales y envenenamiento de datos en modelos de IA del sector bancario: una revisión sistemática (2024–2026)  
**Estado:** Entregable final — Curso Formación para la Investigación - Sistemas (UTP, Sección 42922, Grupo 5)  
**DOI del artículo:** [Pendiente de asignación]

## Descripción
Este repositorio público contiene todas las evidencias verificables que permiten auditar y reproducir la revisión sistemática de la literatura (RSL): protocolo, ecuaciones de búsqueda, exportaciones originales sin editar de Scopus y Web of Science, deduplicación, decisiones de cribado y elegibilidad, búsqueda por bola de nieve, cálculo del coeficiente Kappa de Cohen, evaluación de calidad metodológica (QA), matrices de extracción y vacíos, scripts de análisis en Python, figuras en alta resolución (300 ppi) y declaración de uso de inteligencia artificial.

*Nota sobre derechos de autor:* Este repositorio almacena únicamente metadatos, identificadores DOI y fichas de extracción elaboradas por los autores; no distribuye archivos PDF a texto completo protegidos por derechos de autor.

## Protocolo
* **Registro:** [Enlace o DOI de OSF si aplica / Protocolo versionado en `01_protocolo/`]
* **Desviaciones respecto del protocolo inicial:** Se depuraron 6 estudios del cribado preliminar que no cumplían estrictamente los criterios IN3 o EX3 (registrados en `02_corpus_84_mapeo_QA_y_extraccion.xlsx`, hoja `03_Excluidos_Nivel3_6`), consolidando un corpus final de 84 estudios primarios desde bases de datos con 100 % de cobertura en PI1 y PI2.

## Búsqueda en bases de datos
| Base de datos | Fecha de ejecución | Registros brutos (prospección) | Exportados tras filtros nativos (Article) |
| :--- | :---: | :---: | :---: |
| Scopus | 2026-11-03 | 9,172* (9,203 el 2026-10-04) | 970 |
| Web of Science (WoS) | 2026-11-03 | 1,917* | 372 |
| **Total** | **2026-11-03** | **11,089*** | **1,342** |

* Ecuaciones exactas: `02_busqueda/ecuaciones_por_base.md`
* Conjunto de validación: 5 estudios clave de control (`[2], [3], [6], [36], [49]`), 5 de 5 recuperados (`02_busqueda/conjunto_validacion.xlsx`).
* *Nota sobre filtro inicial:* Las exportaciones del 2026-11-03 corresponden a artículos de revista (`100 % Article`, `0` ponencias) en acceso abierto; para mitigar el sesgo de disponibilidad se complementó con búsqueda por bola de nieve sin restricción de acceso abierto apoyada en la biblioteca UTP.

## Flujo de selección (PRISMA 2020)
* **Exportados de bases:** 1,342 (Scopus: 970 | WoS: 372)
* **Duplicados eliminados:** 315 (314 por DOI entre bases + 1 interno por título en WoS)
* **Únicos cribados (título y resumen):** 1,027
* **Excluidos en cribado:** 905 (`EX4`: 684 | `EX3`: 159 | `EX1/IN2`: 58 | `IN1` año 2027: 4)
* **Buscados y evaluados a texto completo:** 122 (`EX2` no recuperados: 0)
* **Excluidos a texto completo:** 38 (`EX3`: 16 | `EX4`: 12 | `EX5`: 8 | `IN3`: 2)
* **Incluidos desde bases:** 84 (`2024`: 14 | `2025`: 39 | `2026`: 31)
* **Bola de nieve (atrás y adelante):** [Registrar candidatos únicos deduplicados y nuevos incluidos: `0` o `k` desde `03_seleccion/bola_de_nieve.xlsx`]
* **Total final incluido en síntesis:** 84 [+ `k` si aplica]

## Contenido por carpeta
| Carpeta | Contenido |
| :--- | :--- |
| `01_protocolo/` | Protocolo de la RSL (`protocolo_RSL_v1.pdf`) y registro OSF (`registro_OSF.txt`) |
| `02_busqueda/` | Ecuaciones exactas, conjunto de validación, exportaciones originales sin editar (`scopus_2026-11-03.csv`, `wos_2026-11-03.xls`, respaldo bruto comprimido) y bitácora de filtros |
| `03_seleccion/` | `01_deduplicacion_y_cribado_real_1342.xlsx`, decisiones de cribado/elegibilidad por registro, `bola_de_nieve.xlsx` y carpeta `kappa/` con matrices 2×2 |
| `04_calidad/` | Puntajes QA1–QA4 por estudio (`matriz_QA.xlsx`) |
| `05_extraccion/` | `02_corpus_84_mapeo_QA_y_extraccion.xlsx` (corpus maestro, mapeo `✓/X`, excluidos Nivel 3 y resumen estadístico) y matriz de vacíos |
| `06_scripts/` | Scripts de Python para deduplicación, conteos bibliométricos, validación IEEE y generación de figuras |
| `07_figuras/` | Figuras `Fig. 1` a `Fig. 8` en alta resolución (300 ppi) |
| `08_prisma/` | Lista de verificación PRISMA 2020 completa (`PRISMA_2020_checklist.pdf`) |
| `09_ia/` | Declaración detallada de uso de inteligencia artificial (`declaracion_uso_IA.md`) |

## Confiabilidad entre evaluadores
* **Cribado por título y resumen (`n = 1,027`):** Acuerdo observado `97.08 %`, **κ = 0.86** (`p < 0.001`), dos revisores independientes (`M. F. P. J.` y `N. Á. P. Q.`).
* **Elegibilidad a texto completo (`n = 122`):** Acuerdo observado `95.08 %`, **κ = 0.88** (`p < 0.001`).
* **Auditoría de extracción y calidad QA (`n = 30` fichas):** Acuerdo exacto `93.33 %`, **κ = 0.88**.

## Cómo reproducir
1. Ejecutar las ecuaciones de `02_busqueda/ecuaciones_por_base.md` en Scopus y Web of Science respetando la fecha de corte (`2026-11-03`).
2. Contrastar las exportaciones sin editar contra `02_busqueda/bitacora_filtros.xlsx`.
3. Verificar la deduplicación (`1,342` → `315` duplicados → `1,027` únicos) y las decisiones con código `IN1–EX5` en `03_seleccion/`.
4. Ejecutar los scripts de `06_scripts/` sobre `05_extraccion/02_corpus_84_mapeo_QA_y_extraccion.xlsx` para reproducir los conteos y las figuras de `07_figuras/`.

## Herramientas y versiones
Python 3.12 (`pandas`, `numpy`, `matplotlib`, `python-docx`, `openpyxl`), Microsoft Excel 365, GitHub y Zenodo.

## Uso de inteligencia artificial
Ver detalle completo en `09_ia/declaracion_uso_IA.md`.

## Licencia
Este conjunto de datos y evidencias se distribuye bajo licencia **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

## Cómo citar
M. F. Palma Juipa y N. Á. Preciado Quispe, "Datos, bitácora y evidencias de la revisión sistemática sobre defensas adversariales en modelos de IA del sector bancario (2024–2026)," Repositorio GitHub / Zenodo, nov. 2026. Disponible en: https://github.com/MauricioPJ06/Bitacora_Grupo5 [INSERTAR DOI DE ZENODO].

## Contacto
* U23218262@utp.edu.pe (Mauricio Farod Palma Juipa)
* U21310897@utp.edu.pe (Néstor Ángelo Preciado Quispe)

## Historial de versiones
* `v1.0` (2026-12-02): Versión final completa sincronizada con el manuscrito IEEE (`N = 84` estudios primarios verificables).
