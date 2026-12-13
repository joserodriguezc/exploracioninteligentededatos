# Exploración inteligente de la supervivencia en el Titanic

**MCDI503 · Exploración Inteligente para la Ciencia de Datos** · Magíster en Ciencia de Datos, Universidad Andrés Bello

Proyecto del curso, desarrollado en cuatro fases sobre un mismo conjunto de datos: los 891 pasajeros del conjunto de entrenamiento del Titanic. Parte con una exploración inicial reproducible y termina con un **pipeline exploratorio** que transforma, crea y selecciona variables para explicar la supervivencia registrada. Cada fase deja un notebook ejecutado, un informe en el formato institucional y comprobaciones automáticas que validan las cifras que se citan.

| Campo | Detalle |
| --- | --- |
| **Equipo** | Grupo 10 · José Ignacio Rodríguez Cisternas · Sebastián Eduardo Rojas Araya · Yerko Gallardo Miranda |
| **Docente** | Sergio Paraíso Medina |
| **Periodo** | Noviembre–diciembre de 2026 |
| **Pregunta guía** | ¿Qué atributos de los pasajeros y del viaje se asocian con la supervivencia y cómo prepararlos para un modelo de clasificación? |

---

## Entregas

| Entrega | Fase | Foco | Notebook | Informe | Presentación |
| --- | --- | --- | --- | --- | --- |
| [Sumativa 1](sumativa1/README.md) | 1 | Exploración inicial: estructura, calidad y primeras distribuciones | [ipynb](sumativa1/notebooks/mcdi503_f1_sumativo_grupo10.ipynb) | [PDF](sumativa1/informe/mcdi503_f1_sumativo_grupo10.pdf) | — |
| [Sumativa 2](sumativa2/README.md) | 2–3 | Preparación, integración de una fuente web, EDA univariado y bivariado y anomalías | [ipynb](sumativa2/notebooks/mcdi503_f23_sumativo_grupo10.ipynb) | [PDF](sumativa2/informe/mcdi503_f23_sumativo_grupo10.pdf) | — |
| [Sumativa 3](sumativa3/README.md) | 4 | Proyecto final: transformaciones, variables derivadas, selección y pipeline reproducible | [ipynb](sumativa3/notebooks/mcdi503_f4_sumativo_grupo10.ipynb) | [PDF](sumativa3/informe/mcdi503_f4_sumativo_grupo10.pdf) | [PPTX](sumativa3/presentacion/mcdi503_f4_sumativo_grupo10.pptx) · [guion](sumativa3/presentacion/guion_video.md) |

## Recorrido y hallazgos

**Fase 1 — Describir.** Los problemas de calidad son de completitud, no de dominio: falta la cubierta en el 77,2 % de los registros y la edad en el 19,9 %, y en ambos casos los faltantes dependen de la clase. Sobrevive el 74,2 % de las mujeres y el 18,9 % de los hombres, y la ventaja femenina se mantiene en las tres clases. La tarifa es muy asimétrica (4,79) porque mezcla tres estructuras de precio.

**Fases 2–3 — Preparar y explorar.** Se integró un catálogo de puertos (Royal Museums Greenwich) con un cruce validado. La familia tiene una relación no monótona con la supervivencia: 30 % para quienes viajan solos, 58 % en grupos de 2–4 personas y 16 % en los de 5 o más. La mayor tasa de Cherbourg (55,4 %) coincide con su mayor proporción de pasajeros de 1.ª clase.

**Fase 4 — Preparar para modelar.**

- La tarifa resultó ser **por boleto**: al calcularla por persona, la asimetría baja de 4,79 a 0,07.
- La edad se imputa por título × clase, conservando un indicador de ausencia.
- Se crearon ocho grupos de variables derivadas. El título (Master 57,5 % frente a Mr 15,7 %) es la más informativa: quitarlo cuesta −0,108 de AUC.
- La selección final usa **12 columnas con AUC preliminar 0,872**, frente a 0,876 con las 53 columnas candidatas.
- Las anomalías se clasifican como error, anomalía plausible o comportamiento significativo, y se dice explícitamente qué no se puede afirmar.

Todas son **asociaciones descriptivas** de esta muestra, no efectos causales.

## Estructura del repositorio

```text
.
├── README.md                 # este documento
├── pyproject.toml            # dependencias del proyecto
├── uv.lock                   # versiones exactas (entorno reproducible)
├── .python-version           # Python 3.14
├── .gitattributes            # data/raw/* sin conversión de saltos de línea
├── sumativa1/                # Fase 1 · exploración inicial
├── sumativa2/                # Fases 2–3 · preparación y EDA
└── sumativa3/                # Fase 4 · pipeline final (notebook, informe, presentación)
```

Cada sumativa es autocontenida y sigue la misma organización:

```text
sumativaN/
├── notebooks/    # notebook ejecutado: evidencia técnica principal
├── informe/      # informe en PDF (plantilla institucional) y su fuente editable
├── figuras/      # figuras exportadas por el notebook (Fases 2–4)
├── data/
│   ├── raw/        # fuentes congeladas, con huella SHA-256 y registro de procedencia
│   └── processed/  # salidas regeneradas al ejecutar el notebook
└── docs/         # instrucciones, rúbrica y plantillas de la evaluación
```

## Cómo reproducir

Requisitos: [uv](https://docs.astral.sh/uv/). uv instala la versión de Python indicada en `.python-version` si no está disponible.

```bash
git clone https://github.com/joserodriguezc/exploracioninteligentededatos.git
cd exploracioninteligentededatos
uv sync --frozen

# ejecutar cada notebook de principio a fin
uv run jupyter nbconvert --to notebook --execute --inplace sumativa1/notebooks/mcdi503_f1_sumativo_grupo10.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace sumativa2/notebooks/mcdi503_f23_sumativo_grupo10.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace sumativa3/notebooks/mcdi503_f4_sumativo_grupo10.ipynb
```

También se pueden abrir en Jupyter o VS Code con el kernel de `.venv` y ejecutar con *Restart & Run All*. Las ejecuciones no necesitan conexión a internet: todas las fuentes están versionadas en `data/raw/`.

### Garantías de reproducibilidad

- **Entradas fijas:** cada fuente se acepta solo si su SHA-256 coincide con la registrada. Si falta un archivo, el notebook descarga la fuente original y valida la huella antes de guardarlo.
- **Entorno fijado:** `uv.lock` fija todas las versiones, y cada notebook registra las versiones con las que se ejecutó.
- **Cifras autoverificadas:** una tabla final de comprobaciones detiene la ejecución si cambia algún dato o alguna cifra citada en el informe o en la presentación (13 controles en la S1, 27 en la S2 y 20 en la S3).
- **Rutas relativas** y semilla fija.

## Datos

| Fuente | Uso | Registro de procedencia |
| --- | --- | --- |
| `titanic` de [seaborn-data](https://github.com/mwaskom/seaborn-data) (891 × 15) | Base de las cuatro fases | SHA-256 `81787d32…b7d4f2` |
| Royal Museums Greenwich, página del *Titanic* | Catálogo de los 3 puertos de embarque (Fases 2–4) | [`procedencia_puertos.json`](sumativa3/data/raw/procedencia_puertos.json) |
| Kaggle, *Titanic – Machine Learning from Disaster*, `train.csv` | Nombre, boleto y cabina de las mismas 891 personas (Fase 4) | [`procedencia_fuentes.json`](sumativa3/data/raw/procedencia_fuentes.json) |
| Vanderbilt University, `titanic3` (1.309 pasajeros) | Contraste de valores y tamaño real de cada grupo de boleto (Fase 4) | [`procedencia_fuentes.json`](sumativa3/data/raw/procedencia_fuentes.json) |

Se trata de fuentes públicas de uso docente, y se atribuyen en cada entrega. Kaggle y `titanic3` comparten linaje (Encyclopedia Titanica), por lo que su coincidencia indica consistencia, no confirmación independiente.

## Convenciones

- **Nombres de archivo:** `mcdi503_f<fase>_sumativo_grupo10.<ext>`, sin tildes, eñes ni espacios.
- **Numeración:** las tablas y figuras se numeran por sección del notebook (Tabla 4.2, Figura 6.1), y el informe y la presentación las citan con esa misma numeración.
- **Decisiones:** cada decisión se registra con su id (D*, T*, V*, S*), el hallazgo que la motiva, su efecto medido y la alternativa descartada.
- **Git:** una rama por entrega (`feat/sumativaN`, `fix/...`) que se integra a `main` mediante pull request. Una entrega evaluada no se modifica: las correcciones derivadas de la retroalimentación se incorporan en la fase siguiente.

## Stack

Python 3.14 · pandas · NumPy · SciPy · scikit-learn · Matplotlib · seaborn · missingno · Jupyter · uv. Para generar los entregables: python-docx y python-pptx.

## Uso

Repositorio académico del curso MCDI503. El código y los documentos son trabajo original del Grupo 10. Los datos pertenecen a sus respectivas fuentes, citadas arriba.
