# Exploración inicial de la supervivencia en el Titanic

**MCDI503 · Exploración Inteligente para la Ciencia de Datos** — Avance del Proyecto, Fase 1 (Evaluación Sumativa 1)

[← Proyecto](../README.md) · [Sumativa 2 →](../sumativa2/README.md)

Análisis exploratorio de datos (EDA) **reproducible y documentado** del conjunto `titanic`. Caracteriza la calidad de los datos y describe cómo se distribuyen la edad, la tarifa y la supervivencia observada según sexo y clase. Cada decisión queda registrada con su motivo y su resultado intermedio, y cada cifra citada se verifica automáticamente al final de la ejecución.

| Campo | Detalle |
| --- | --- |
| **Equipo** | Grupo 10 · José Ignacio Rodríguez Cisternas · Sebastián Eduardo Rojas Araya · Yerko Gallardo Miranda |
| **Docente** | Sergio Paraíso Medina |
| **Fecha** | 29 de noviembre de 2026 |
| **Estado** | Entregada y evaluada. Los archivos se conservan tal como se entregaron. |
| **Entregables** | [`notebooks/mcdi503_f1_sumativo_grupo10.ipynb`](notebooks/mcdi503_f1_sumativo_grupo10.ipynb) (notebook ejecutado) · [`informe/mcdi503_f1_sumativo_grupo10.pdf`](informe/mcdi503_f1_sumativo_grupo10.pdf) (informe de 3 páginas) |

---

## Objetivo y preguntas

> Caracterizar la estructura y la calidad del conjunto de datos `titanic` y describir cómo se distribuyen la edad, la tarifa y la supervivencia observada según sexo y clase, con decisiones documentadas y un flujo reproducible de principio a fin.

| Id | Pregunta exploratoria | Dónde se responde |
| --- | --- | --- |
| **P1** | ¿Qué problemas de calidad presentan las variables clave y cómo condicionan el análisis? | §III.4 → §VI.1 |
| **P2** | ¿Cómo se distribuyen la edad y la tarifa? | §IV.1 → §VI.2 |
| **P3** | ¿Cómo varía la supervivencia observada según sexo y clase? | §IV.3 → §VI.3 |

**Alcance:** primer ciclo de EDA **descriptivo**. No incluye modelos predictivos, inferencia estadística ni imputación.

## Datos

- **Fuente:** `titanic` del repositorio [seaborn-data](https://github.com/mwaskom/seaborn-data), el mismo archivo que entrega `seaborn.load_dataset("titanic")` (Waskom, 2021). Es el subconjunto de entrenamiento difundido por Kaggle.
- **Unidad de observación:** un pasajero por fila: **891 pasajeros × 15 variables**. No incluye a la tripulación.
- **Copia congelada:** `data/raw/titanic_seaborn.csv`, con huella SHA-256 `81787d320d7f7b03df935e91de8bd19e11d45c5bbcab86ef4d4a76dc91b7d4f2`.

## Estructura del repositorio

```text
sumativa1/
├── notebooks/
│   └── mcdi503_f1_sumativo_grupo10.ipynb   # notebook ejecutado (secciones I–VIII)
├── informe/                                # informe PDF (plantilla institucional, apartados I–IX) y borrador DOCX
├── data/raw/
│   └── titanic_seaborn.csv                 # copia congelada de la fuente
└── docs/                                   # planificación, instrucciones, rúbrica y plantilla de la evaluación
```

| Sección del notebook | Contenido |
| --- | --- |
| I. Identificación | Proyecto, equipo, datos y propósito |
| II. Contexto y objetivo | Problema, objetivo, P1–P3, alcance, supuestos y limitaciones preliminares |
| III. Carga y revisión | Entorno, carga verificada, diccionario de variables y diagnóstico de calidad en cuatro dimensiones |
| IV. Exploración preliminar | Distribuciones de edad y tarifa, disponibilidad de datos por clase y composición de la muestra |
| V. Decisiones y transformaciones | Registro D1–D11 y comprobación del antes y después de cada transformación |
| VI. Resultados | Respuestas a P1, P2 y P3 con sus tablas y figuras |
| VII. Supuestos y limitaciones | S1–S4, L1–L6 y pendientes para las fases siguientes |
| VIII. Cierre | Síntesis, hallazgos, comprobación final (13 verificaciones) y referencias |

## Cómo reproducir

Requiere [uv](https://docs.astral.sh/uv/). Desde la raíz del repositorio:

```bash
uv sync --frozen   # instala Python 3.14 y las versiones exactas fijadas en uv.lock
uv run jupyter nbconvert --to notebook --execute --inplace sumativa1/notebooks/mcdi503_f1_sumativo_grupo10.ipynb
```

También puede abrirse en Jupyter o VS Code con el kernel de `.venv` y ejecutarse con *Restart & Run All*.

### Garantías de reproducibilidad

- **Datos de entrada fijos:** se verifica la huella SHA-256 antes de interpretar los datos. Si falta la copia local, el notebook descarga los bytes originales y los guarda solo si la huella coincide. Una vez instalado el entorno, no se necesita conexión a internet.
- **Entorno fijado:** `uv.lock` fija las versiones exactas, y la Tabla 3.1 registra las versiones con las que se ejecutó el notebook.
- **Entrada intacta:** `df_raw` conserva los datos originales y todas las transformaciones se aplican sobre la copia de trabajo `df`.
- **Cifras verificadas:** las tablas de calidad y de limitaciones se calculan, no se escriben a mano. La Tabla 8.1 detiene la ejecución si los datos o cualquier cifra citada en el notebook o en el informe dejan de coincidir.
- **Rutas relativas:** la ejecución completa desde un kernel limpio termina sin errores ni advertencias.

## Hallazgos principales

**P1 — Calidad.**

- No hay valores fuera de dominio ni contradicciones entre columnas redundantes.
- Los problemas son de completitud. `deck` tiene 77,2 % de faltantes y `age`, 19,9 %. En ambos casos los faltantes dependen de la clase.
- `who` asigna como adultos a los 177 pasajeros sin edad.
- Hay 107 filas repetidas que no se pueden verificar sin un identificador. Eliminarlas elevaría la supervivencia observada de 38,38 % a 41,20 %, así que se conservan.

**P2 — Distribuciones.**

- La edad tiene mediana de 28 años (n = 714) y es casi simétrica: asimetría de 0,39.
- La tarifa tiene mediana de 14,45 libras frente a una media de 32,20, con fuerte asimetría (4,79). Esa asimetría se explica en buena parte por la mezcla de clases: las medianas son 60,29, 14,25 y 8,05 libras de 1.ª a 3.ª clase.

**P3 — Supervivencia.**

- Sobrevive el 74,20 % de las mujeres y el 18,89 % de los hombres.
- Por clase, sobrevive el 62,96 % en 1.ª, el 47,28 % en 2.ª y el 24,24 % en 3.ª.
- La ventaja femenina se mantiene en todas las clases, pero su tamaño varía: 59,92 puntos en 1.ª clase, 76,36 en 2.ª y 36,46 en 3.ª.
- El orden entre grupos se mantiene aunque se excluyan las filas repetidas.

Son **asociaciones descriptivas** de esta muestra. No identifican efectos causales ni se generalizan sin cautela al total del pasaje.

## Decisiones exploratorias

| Id | Decisión | Efecto verificado |
| --- | --- | --- |
| D1–D3 | Usar `titanic`; cargar una copia congelada verificada con SHA-256; conservar `df_raw` intacto | Entrada idéntica en cada ejecución |
| D4 | Conservar las 107 filas repetidas | Se evita un sesgo de +2,82 pp en la supervivencia |
| D5, D7 | Retirar `class`, `alive` y `embark_town`, que son 100 % redundantes | 15 → 12 columnas |
| D6, D8 | No imputar la edad; excluirla solo de sus propios cálculos | P2 con n = 714; P3 con los 891 pasajeros |
| D9 | Conservar ceros y extremos de tarifa; reportar mediana y RIC; agregar `log1p(fare)` | Asimetría 4,79 → 0,39 |
| D10 | No usar `deck` ni `who` como sustitutos de la edad | Faltantes diagnosticados por clase |
| D11 | Calcular tasas con denominadores explícitos | Tres agrupaciones de 891 pasajeros y 342 sobrevivientes |

El registro completo, con el motivo y la sección de cada decisión, está en §V.1 del notebook.

## Limitaciones

- La edad describe solo a 714 pasajeros, con menos presencia relativa de 3.ª clase. Por eso la edad descrita tiende a ser algo mayor que la de todos los pasajeros.
- La cubierta no permite comparar la supervivencia entre cubiertas.
- La unicidad de los pasajeros no se puede verificar sin un identificador.
- P3 no controla variables confusoras, y la interacción entre sexo y clase no se evalúa formalmente.

Las fases siguientes abordarían el tratamiento de la edad, la verificación de la unicidad con la versión de Kaggle (que incluye nombre, ticket y `PassengerId`), las variables familiares y de embarque, y la evaluación formal de la interacción entre sexo y clase (§VII.3).

**Continuidad:** la [Sumativa 2](../sumativa2/README.md) abordó la preparación de los datos, las variables familiares y de embarque, y las anomalías. La [Sumativa 3](../sumativa3/README.md) verificó la unicidad con los nombres de Kaggle (las 107 filas repetidas son personas distintas), imputó la edad por título × clase con un indicador de ausencia y midió la interacción sexo × clase como variable derivada (`sex_pclass`).

## Stack

Python 3.14 · pandas · NumPy · Matplotlib · seaborn · missingno · Jupyter · uv

## Referencias

- Bilogur, A. (2018). Missingno: a missing data visualization suite. *Journal of Open Source Software, 3*(22), 547. <https://doi.org/10.21105/joss.00547>
- Kaggle. (s. f.). *Titanic - Machine Learning from Disaster*. <https://www.kaggle.com/competitions/titanic>
- Paraíso, S. (2026). *Resumen aplicado del libro: EDA mínimo viable* [Apunte]. Universidad Andrés Bello.
- Rule, A., Birmingham, A., Zuniga, C., Altintas, I., Huang, S.-C., Knight, R., Moshiri, N., Nguyen, M. H., Rosenthal, S. B., Pérez, F., & Rose, P. W. (2019). Ten simple rules for writing and sharing computational analyses in Jupyter Notebooks. *PLOS Computational Biology, 15*(7), e1007007. <https://doi.org/10.1371/journal.pcbi.1007007>
- The pandas development team. (2026). *pandas-dev/pandas: Pandas* (Versión 3.1.1) [Software]. Zenodo. <https://doi.org/10.5281/zenodo.23955360>
- Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. <https://doi.org/10.21105/joss.03021>
