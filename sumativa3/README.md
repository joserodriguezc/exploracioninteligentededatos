# Sumativa 3 — Pipeline exploratorio para la supervivencia en el Titanic

**MCDI503 · Exploración Inteligente para la Ciencia de Datos** — Proyecto final, Fase 4 (Evaluación Sumativa 3)

[← Proyecto](../README.md) · [← Sumativa 2](../sumativa2/README.md)

Cierre técnico del proyecto. Es un **pipeline exploratorio reproducible** que parte de la base verificada de las fases anteriores y la lleva a una matriz lista para modelar. En el camino transforma variables según los hallazgos del EDA, crea variables derivadas con sentido histórico y selecciona características con criterios medidos. Cada decisión queda registrada con su motivo y su efecto sobre los datos, y 20 comprobaciones automáticas validan las cifras que citan el informe y la presentación.

| Campo | Detalle |
| --- | --- |
| **Equipo** | Grupo 10 · José Ignacio Rodríguez Cisternas · Sebastián Eduardo Rojas Araya · Yerko Gallardo Miranda |
| **Docente** | Sergio Paraíso Medina |
| **Fecha** | 13 de diciembre de 2026 |
| **Estado** | Notebook ejecutado (20/20 comprobaciones) · informe PDF de 5 páginas · presentación de 20 diapositivas y guion de video de 20 min |
| **Entregables** | [`notebooks/mcdi503_f4_sumativo_grupo10.ipynb`](notebooks/mcdi503_f4_sumativo_grupo10.ipynb) · [`informe/mcdi503_f4_sumativo_grupo10.pdf`](informe/mcdi503_f4_sumativo_grupo10.pdf) · [`presentacion/mcdi503_f4_sumativo_grupo10.pptx`](presentacion/mcdi503_f4_sumativo_grupo10.pptx) · [`presentacion/guion_video.md`](presentacion/guion_video.md) |

---

## Objetivo y preguntas

> Construir un pipeline reproducible que transforme, cree y seleccione variables para explicar la supervivencia registrada de los 891 pasajeros, y dejar documentado el motivo de cada decisión y su efecto medido.

| Id | Pregunta | Dónde se responde |
| --- | --- | --- |
| **Q1** | ¿Qué transformaciones piden los hallazgos del EDA y qué efecto producen? | §IV (Tablas 4.1–4.7) |
| **Q2** | ¿Qué variables nuevas aportan información coherente con el problema? | §V (Tablas 5.1–5.2) |
| **Q3** | ¿Qué variables se priorizan, conservan, revisan o descartan, y por qué? | §VI (Tablas 6.1–6.6) |
| **Q4** | ¿Cómo queda el proceso trazable y reproducible? | §VII–VIII (Tablas 7.1–8.3) |

**Alcance:** se prepara el dataset y se mide la utilidad de los conjuntos de variables con una regresión logística validada. **No** se entrega un modelo final ni se hacen afirmaciones causales.

## Datos

La base es la misma de las fases anteriores. Las fuentes nuevas solo aportan identificadores y un contraste externo, y **todas se aceptan solo si su huella SHA-256 coincide**.

| Archivo (`data/raw/`) | Forma | Rol | SHA-256 |
| --- | --- | --- | --- |
| `titanic_seaborn.csv` | 891 × 15 | Base de las Fases 1–4 | `81787d32…b7d4f2` |
| `kaggle_titanic_train.csv` | 891 × 12 | Mismas personas, en el mismo orden (verificado 891/891 en 8 columnas); aporta nombre, boleto y cabina | `4a437fde…af4bd7` |
| `titanic3_vanderbilt.csv` | 1.309 × 14 | Contraste de tarifa, edad y boleto, y tamaño real de cada grupo de boleto. `boat`, `body` y `home.dest` **no** se usan porque son posteriores al resultado (fuga). | `db6df966…cc9d` |
| `catalogo_puertos.csv` | 3 × 4 | Escalas del viaje (Royal Museums Greenwich), heredado de la Sumativa 2 | `721cd897…37e6` |

La procedencia completa (URL de origen y de descarga, fecha de consulta, licencia y linaje) está en [`data/raw/procedencia_fuentes.json`](data/raw/procedencia_fuentes.json) y [`data/raw/procedencia_puertos.json`](data/raw/procedencia_puertos.json). titanic3 comparte linaje con Kaggle (Encyclopedia Titanica), así que la coincidencia entre ambas es **consistencia, no confirmación independiente**.

## El pipeline

```text
Fuentes verificadas (SHA-256)
   └─► base de la fase: seaborn + nombre/boleto/cabina de Kaggle + catálogo de puertos (891 × 22)
        └─► derivar_variables()        sin estado: V1–V8 y T1–T2, fila a fila
             └─► ImputadorContextual    con estado: T3 edad (mediana título × clase) · T4 puerto (moda)
                  └─► ColumnTransformer  con estado: T5 StandardScaler · T6 one-hot / pclass ordinal
                       └─► selección C1–C6  →  titanic_modelo.csv (891 × 12)
```

Las partes con estado forman un `Pipeline` de scikit-learn y se **reajustan dentro de cada partición** de la validación cruzada (`RepeatedStratifiedKFold`, 5 × 5), de modo que la evaluación no tiene fuga de información. Todo se define una sola vez en §IV.0 y se reutiliza en el resto del notebook.

### Transformaciones (ID4.1)

| Id | Transformación | Hallazgo que la motiva | Efecto medido |
| --- | --- | --- | --- |
| T1 | `fare_per_person = fare / tamaño del grupo de boleto` (contado en titanic3) | La tarifa es por boleto: 928 de 929 boletos tienen un único importe | Máximo 512,33 → 128,08 libras; mediana de 1.ª clase 60,29 → 30,00 |
| T2 | `log1p` de la tarifa por persona | Asimetría 4,79 | Asimetría 4,79 → 0,07 |
| T3 | Edad imputada con la mediana por título × clase, con indicador `age_missing` | 177 sin edad (27,7 % en 3.ª clase) | Casos en un único valor: 22,67 % (mediana global) → 12,12 %; *Master* recibe 4 años, no 28 |
| T4 | Puerto: moda «S» para 2 casos, con indicador | Mismo boleto 113572 | 0 faltantes |
| T5 | `StandardScaler` (se comparó con `RobustScaler`) | Escalas distintas | Robust estira `family_size` hasta 10,0 frente a 5,6 |
| T6 | One-hot (`handle_unknown="ignore"`) y `pclass` ordinal | Categóricas nominales | Matriz numérica completa |

### Variables derivadas (ID4.2)

| Id | Variable | Supervivencia observada por nivel |
| --- | --- | --- |
| V1 | `title` (Mr, Mrs, Miss, Master, Raro) | Master 57,5 % · Mr 15,7 % · Mrs 79,4 % · Miss 70,3 % |
| V2 | `family_size`, `is_alone`, `family_group` | Relación no monótona: solos 30,4 %, 2–4 personas 57,9 %, 5 o más 16,1 % |
| V3 | `ticket_group_size`, `ticket_group` | Boleto individual 27,0 % · de 2–4 personas 58,6 % · de 5 o más 25,0 % |
| V4 | `age_group`, `is_child` | Etapas de vida con la categoría «Sin registro» |
| V5 | `cabin_known`, `deck_group` | Cubierta DE 75,4 % frente a desconocida 30,0 % |
| V6 | `age_missing`, `embarked_missing` | La ausencia queda registrada como información |
| V7 | `woman_or_child` | 72,1 % frente a 16,0 % |
| V8 | `sex_pclass` | De 13,5 % (hombre de 3.ª) a 96,8 % (mujer de 1.ª) |

### Selección preliminar (ID4.3)

Seis criterios explícitos: **C1** relevancia (información mutua, V de Cramér y correlación punto-biserial), **C2** redundancia (|asociación| ≥ 0,70), **C3** interpretabilidad, **C4** consistencia, **C5** fuga y **C6** utilidad (AUC con validación cruzada y estudio de ablación).

| Decisión | Variables | Evidencia |
| --- | --- | --- |
| **Priorizadas (4)** | `title`, `pclass`, `family_group`, `age_imputed` | Quitar `title` cuesta −0,108 de AUC |
| **Conservadas (2)** | `fare_pp_log`, `age_missing` | Aportan contexto; ρ = −0,81 entre `pclass` y `fare_pp_log` |
| **En revisión (10)** | `embarked_imputed`, `cabin_known`, `deck_group`, `sex_pclass`, `ticket_group`, `woman_or_child`… | Ninguna sube el AUC en más de 0,002 en el modelo lineal; quedan para modelos no lineales |
| **Descartadas (25)** | Duplicados (`class`, `alone`…), contenidas (`sex`, `who`, `sibsp`…) y fuga (`alive`) | `sex`–`title`: V = 0,994; con `alive` el AUC es 1,000 |

AUC preliminar: originales 0,855 (10 columnas) · **selección final 0,872 (12 columnas)** · todas las candidatas 0,876 (53 columnas). Es una referencia de utilidad, no un modelo final.

## Respuesta a la retroalimentación de la Sumativa 2

En la Sumativa 2 se separaron las tarifas atípicas por clase, pero se concluyó que estaban «libres de errores». La Fase 4 corrige esa conclusión (§III.2, Tablas 3.3–3.7):

- 104 de las 116 tarifas atípicas son de 1.ª clase. La tarifa es **por boleto** (928/929 boletos con un único importe). Al calcularla por persona, los atípicos dentro de su clase bajan a 79.
- Las 891 tarifas coinciden con titanic3, pero ambas fuentes comparten linaje: eso es **consistencia, no confirmación**. Confirmar cada importe requeriría registros primarios de los boletos.
- Cada caso (A1–A10) se clasifica como **error de datos**, **anomalía plausible** o **comportamiento significativo**, e indica **qué no se puede afirmar**. El boleto 7534 (9,85 frente a 9,22 libras) queda marcado como posible error de registro y no se corrige. Las 107 filas idénticas resultan ser personas distintas (891 nombres únicos).

## Estructura

```text
sumativa3/
├── notebooks/mcdi503_f4_sumativo_grupo10.ipynb   # evidencia técnica principal (secciones I–IX)
├── informe/                                      # informe final: PDF (5 páginas) y DOCX editable
├── presentacion/                                 # presentación (.pptx) y guion del video
├── figuras/                                      # 9 figuras exportadas por el notebook
├── data/
│   ├── raw/                                      # fuentes congeladas y su procedencia
│   └── processed/                                # salidas regeneradas al ejecutar
└── docs/                                         # instrucciones, rúbrica y plantilla de la evaluación
```

| Sección del notebook | Contenido |
| --- | --- |
| I. Encabezado | Equipo, dataset, problema, objetivo y Q1–Q4 |
| II. Carga y entorno | Versiones, carga verificada de 4 fuentes y alineación seaborn ↔ Kaggle |
| III. Revisión inicial | Roles de los campos, estado heredado (H1–H8) y anomalías revisadas (A1–A10) |
| IV. Transformaciones | Definición única del pipeline y T1–T6 con su efecto antes/después |
| V. Variables derivadas | V1–V8 con reglas, asserts de coherencia y tasas por nivel |
| VI. Selección preliminar | Criterios C1–C6, redundancia, AUC por conjunto, ablación y decisión por variable |
| VII. Trazabilidad | Registro de decisiones, flujo del pipeline y 20 comprobaciones automáticas |
| VIII. Resultado final | Matriz 891 × 12, exportaciones y comparación inicial/final |
| IX. Cierre | Supuestos, limitaciones, correspondencia con la rúbrica y referencias APA |

### Salidas (`data/processed/`)

| Archivo | Contenido |
| --- | --- |
| `titanic_features.csv` | Dataset preparado legible: 891 filas × 41 variables candidatas |
| `titanic_modelo.csv` | Matriz transformada lista para modelar: 891 × 12, sin faltantes |
| `diccionario_variables.csv` | Origen, tipo, regla y decisión de cada variable |
| `esquema.json` | Tipos y categorías de las salidas |
| `resumen_ejecucion.json` | Huellas de las fuentes, selección, parámetros aprendidos (medianas, moda, medias y escalas) y resultado de los controles |
| `tabla_*.csv` | Las 32 tablas numeradas del notebook |

## Cómo reproducir

Requiere [uv](https://docs.astral.sh/uv/). Desde la raíz del repositorio:

```bash
uv sync --frozen
uv run jupyter nbconvert --to notebook --execute --inplace sumativa3/notebooks/mcdi503_f4_sumativo_grupo10.ipynb
```

- **Sin red:** las fuentes están en `data/raw/`. Si falta alguna, el notebook la descarga y la acepta solo si coincide su SHA-256. `.gitattributes` marca `data/raw/*` como `-text`, para que los saltos de línea no alteren las huellas.
- **Determinista:** se usa una semilla fija y `uv.lock` fija las versiones. La Tabla 2.1 registra las versiones efectivas.
- **Autoverificable:** la Tabla 7.2 detiene la ejecución si cambia alguna cifra citada en el informe o en la presentación.

## Limitaciones

- Se trabaja con 891 de los 1.309 pasajeros de titanic3 y sin tripulación.
- Las tarifas son consistentes entre fuentes del mismo linaje, pero no están confirmadas una a una.
- La imputación de la edad supone que falta al azar dentro de cada título × clase y reduce la variabilidad real.
- La selección se validó con un solo modelo lineal. Las diferencias de AUC menores a 0,005 no se consideran concluyentes.
- Las asociaciones son descriptivas, no causales.

## Stack

Python 3.14 · pandas · NumPy · scikit-learn · SciPy · Matplotlib · seaborn · Jupyter · uv. Para generar los entregables: python-docx, python-pptx y Microsoft Office (exportación a PDF).

## Referencias principales

- Harrell, F. E., Jr., & Cason, T. (s. f.). *titanic3* [Conjunto de datos]. Vanderbilt University. <https://hbiostat.org/data/>
- Kaggle. (2012). *Titanic – Machine learning from disaster* [Conjunto de datos]. <https://www.kaggle.com/competitions/titanic/data>
- Kuhn, M., & Johnson, K. (2019). *Feature engineering and selection: A practical approach for predictive models*. CRC Press.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
- Zheng, A., & Casari, A. (2018). *Feature engineering for machine learning*. O'Reilly Media.

La lista completa en formato APA 7 está en la sección IX del notebook y en el informe.
