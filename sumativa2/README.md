# Sumativa 2 — Preparación y EDA de la supervivencia en el Titanic

**MCDI503 · Exploración Inteligente para la Ciencia de Datos** — Avance del Proyecto, Fases 2 y 3 (Evaluación Sumativa 2)

[← Proyecto](../README.md) · [← Sumativa 1](../sumativa1/README.md) · [Sumativa 3 →](../sumativa3/README.md)

Preparación de datos y análisis exploratorio univariado y bivariado del conjunto `titanic`, sobre la misma base congelada de la Sumativa 1. La fase:

- diagnostica la calidad y la limpia con controles, sin imputar ni eliminar registros;
- integra un catálogo histórico de puertos desde una fuente web;
- crea variables familiares y de edad;
- analiza las anomalías con escenarios de sensibilidad.

Las salidas se regeneran al ejecutar, y 27 comprobaciones automáticas validan las cifras que cita el informe.

| Campo | Detalle |
| --- | --- |
| **Equipo** | Grupo 10 · José Ignacio Rodríguez Cisternas · Sebastián Eduardo Rojas Araya · Yerko Gallardo Miranda |
| **Docente** | Sergio Paraíso Medina |
| **Fecha** | 6 de diciembre de 2026 |
| **Estado** | Entregada y evaluada. Los archivos se conservan tal como se entregaron. |
| **Entregables** | [`notebooks/mcdi503_f23_sumativo_grupo10.ipynb`](notebooks/mcdi503_f23_sumativo_grupo10.ipynb) · [`informe/mcdi503_f23_sumativo_grupo10.pdf`](informe/mcdi503_f23_sumativo_grupo10.pdf) (5 páginas) y su [DOCX editable](informe/mcdi503_f23_sumativo_grupo10.docx) |

---

## Objetivo y preguntas

> Preparar una copia analítica trazable del conjunto `titanic` y explorar cómo se relaciona la supervivencia observada con el sexo, la clase, la familia, la edad, la tarifa y el puerto de embarque, distinguiendo patrones de anomalías.

| Id | Pregunta | Dónde se responde |
| --- | --- | --- |
| **P1** | ¿Qué problemas de calidad hay y cómo se tratan? | §IV–V (Tabla 5.0) |
| **P2** | ¿Cómo se distribuyen la edad y la tarifa? | §VII (Tabla 7.1) |
| **P3** | ¿Cómo varía la supervivencia según sexo y clase? | §VIII (Tablas 8.1c y 8.3) |
| **P4** | ¿Qué relación tiene el tamaño familiar con la supervivencia? | §VIII (Tabla 8.1e) |
| **P5** | ¿Qué aportan la edad, la tarifa y el puerto? | §VIII (Tablas 8.1g, 8.5 y 8.6) |
| **P6** | ¿Qué anomalías hay y cómo afectan los resultados? | §IX (Tablas 9.3–9.6) |

**Alcance:** EDA descriptivo. No incluye modelos predictivos, pruebas de significación ni imputación.

## Datos

| Archivo (`data/raw/`) | Contenido |
| --- | --- |
| `titanic_seaborn.csv` | Copia congelada de la Sumativa 1 (891 × 15; SHA-256 `81787d32…b7d4f2`) |
| `rmg_titanic.html` | Copia de la fuente histórica (Royal Museums Greenwich), consultada el 6 de diciembre de 2026 |
| `catalogo_puertos.csv` | Transcripción de los nombres, el orden de escala y la fecha de salida de los 3 puertos |
| `procedencia_puertos.json` | Fuente, método, fecha, licencia (no identificada) y huellas |

La integración es un cruce `left` con `validate="many_to_one"`, claves únicas y auditoría semántica: enlaza 889 registros y deja 2 sin puerto. El orden de escala y la fecha dan contexto al viaje, pero no son evidencia independiente ni permiten inferir nacionalidad o causalidad.

## Estructura

```text
sumativa2/
├── notebooks/mcdi503_f23_sumativo_grupo10.ipynb   # evidencia principal ejecutada (secciones I–XI)
├── informe/                                       # informe PDF (5 páginas) y DOCX editable
├── figuras/                                       # 9 figuras exportadas por el notebook
├── data/
│   ├── raw/                                       # fuentes congeladas y su procedencia
│   └── processed/                                 # salidas regeneradas al ejecutar
└── docs/                                          # planificación, instrucciones y rúbrica
```

| Salida (`data/processed/`) | Contenido |
| --- | --- |
| `titanic_analitico.csv` | Copia analítica: 891 registros × 24 columnas |
| `diccionario_analitico.csv`, `esquema_analitico.json` | Significado, procedencia, tipos y categorías |
| `tabla_*.csv` | Tablas completas de resultados, con el índice exportado explícitamente |
| `resumen_ejecucion.json` | Inventario de salidas y resultado de los controles |

## Cómo reproducir

Desde la raíz del repositorio, con [uv](https://docs.astral.sh/uv/):

```bash
uv sync --frozen
uv run jupyter nbconvert --to notebook --execute --inplace sumativa2/notebooks/mcdi503_f23_sumativo_grupo10.ipynb
```

- **Sin red:** la ejecución usa los archivos de `data/raw/`. Si falta la copia del Titanic, el notebook descarga la misma fuente y la acepta solo si coincide su huella. El catálogo de puertos tiene una copia de respaldo en la celda V.2.
- **Huellas estables:** `.gitattributes` marca `data/raw/*` como `-text`, para que Git no cambie los saltos de línea.
- **Autoverificable:** la Tabla 11.1 verifica 27 controles, 9 de ellos sobre cifras del informe.

## Decisiones y alcance

- Cada problema de calidad tiene un tratamiento explícito, con su alternativa descartada y su justificación (Tabla 5.0).
- Se conservan las 891 filas y los faltantes originales.
- Se retiran tres columnas redundantes de la copia analítica, se normalizan claves y tipos, se crean indicadores de ausencia y se integran los atributos de puerto.
- Se añaden el tamaño familiar, grupos operativos de edad y familia, y `log1p(fare)`.
- No se imputan edades ni se eliminan automáticamente las coincidencias o los extremos. Los escenarios con y sin atípicos o coincidencias se comparan sin modificar la base final.

## Resultados clave

- **P1, calidad:** no hay errores de dominio ni contradicciones. Los problemas son de completitud: falta la edad en el 19,87 % y la cubierta en el 77,22 %, y en ambos casos los faltantes dependen de la clase. También hay 107 filas coincidentes; conservarlas evita mover la supervivencia de 38,38 % a 41,20 %.
- **P2, distribuciones:** la edad es casi simétrica (asimetría 0,39). La tarifa es muy asimétrica (asimetría 4,79), y baja a 0,39 con `log1p`.
- **P3, sexo y clase:** sobrevive el 74,20 % de las mujeres y el 18,89 % de los hombres. La ventaja femenina se mantiene en cada clase y el sexo es la asociación más intensa (V = 0,543).
- **P4, familia:** la relación no es monótona: sobrevive el 30,35 % de quienes viajan solos, el 57,88 % en familias de 2–4 personas y el 16,13 % en las de 5 o más.
- **P5, edad, tarifa y puerto:** sobrevive el 57,35 % de los niños de 0–11 años. La correlación entre edad y tarifa es positiva en total y negativa dentro de cada clase. Cherbourg tiene la mayor tasa (55,36 %) y también la mayor proporción de 1.ª clase.
- **P6, anomalías:** 104 de las 116 tarifas atípicas son de 1.ª clase y reflejan la estructura de precios.

## Retroalimentación y continuidad

La rúbrica asignó **4/6** a *Identificación e interpretación de patrones, anomalías y outliers*. Separar por clase explicaba por qué tantas tarifas altas aparecían como atípicas, pero el notebook concluyó que estaban «libres de errores». Que sean plausibles dentro de su clase no confirma cada importe: eso requeriría otra fuente.

Los entregables de esta carpeta **no se modifican**, porque ya fueron evaluados. La corrección se incorpora en la [Sumativa 3](../sumativa3/README.md#respuesta-a-la-retroalimentación-de-la-sumativa-2) (§III.2 del notebook):

- La tarifa se analiza **por boleto** y **por persona**.
- Los importes se contrastan con una segunda fuente y se declara su linaje común.
- Cada anomalía se clasifica como error de datos, anomalía plausible o comportamiento significativo, y se indica qué no se puede afirmar.
- Las 107 filas coincidentes se resuelven como personas distintas con los nombres de Kaggle.
