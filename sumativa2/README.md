# Sumativa 2 — Preparación y EDA del Titanic

MCDI503, Exploración Inteligente para la Ciencia de Datos. Grupo 10. Fases 2 y 3, 6 de diciembre de 2026.

Integrantes: José Ignacio Rodríguez Cisternas; Sebastián Eduardo Rojas Araya; Yerko Gallardo Miranda.
Docente: Sergio Paraíso Medina.

## Estado

Notebook completo con once secciones, preguntas P1–P6, diagnóstico, preparación, integración de fuente web, análisis univariado/bivariado, anomalías, limitaciones y controles de cierre. El informe PDF y su versión editable DOCX están en `informe/`, con los nueve apartados requeridos y referencias a las salidas del notebook.

Se continúa la Sumativa 1 en una carpeta independiente. No se modifican sus archivos ni se presentan como nuevas sus cifras de referencia.

## Reproducir

Desde la raíz del repositorio, con Python 3.14 y uv:

```bash
uv sync --frozen
uv run jupyter nbconvert --to notebook --execute --inplace sumativa2/notebooks/mcdi503_f23_sumativo_grupo10.ipynb
```

También puede abrirse en Jupyter/VS Code y usar Restart & Run All con el kernel del entorno `.venv`. SciPy es dependencia directa del proyecto (`pyproject.toml`) y se usa para medidas de asociación. El notebook registra las versiones efectivas.

La ejecución no necesita red si existen los archivos de `data/raw/`. Esos archivos se versionan con `-text` en `.gitattributes`, para que Git no cambie sus saltos de línea y sus huellas SHA-256 coincidan en cualquier sistema. La copia de Titanic se valida con SHA-256 antes de leerla. Si falta, se descarga la misma fuente y solo se acepta si coincide su huella. El catálogo de tres puertos tiene una copia de respaldo incluida en la celda V.2 para ejecutar un notebook aislado; la página HTML y el registro de procedencia se conservan aquí para revisión documental.

## Archivos

- `notebooks/mcdi503_f23_sumativo_grupo10.ipynb`: evidencia principal ejecutada.
- `data/raw/titanic_seaborn.csv`: copia congelada de la Sumativa 1.
- `data/raw/rmg_titanic.html`: copia de la fuente histórica, consultada el 6 de diciembre de 2026.
- `data/raw/catalogo_puertos.csv`: transcripción de nombres, orden de escalas y fechas de salida.
- `data/raw/procedencia_puertos.json`: fuente, método, fecha, licencia no identificada y huellas.
- `data/processed/titanic_analitico.csv`: 891 registros y 24 columnas; se regenera al ejecutar.
- `data/processed/diccionario_analitico.csv` y `esquema_analitico.json`: significado, procedencia, tipos y categorías.
- `data/processed/tabla_*.csv`: tablas completas de resultados; el índice se exporta explícitamente.
- `data/processed/resumen_ejecucion.json`: inventario de salidas y controles.
- `figuras/`: nueve figuras exportadas y también visibles en el notebook.
- `docs/`: planificación e instrucciones/rúbrica proporcionadas.
- `informe/`: informe final en PDF y fuente editable DOCX.

## Decisiones y alcance

Cada problema de calidad tiene un tratamiento explícito con alternativa descartada y justificación (Tabla 5.0). Se conservan las 891 filas y los faltantes originales; se retiran tres columnas redundantes de la copia analítica, se normalizan claves/tipos, se crean indicadores de ausencia y se integran atributos de puerto. Se añaden tamaño familiar, grupos operativos de edad/familia y log1p de la tarifa. No se imputan edades ni se eliminan automáticamente coincidencias o extremos.

El cruce es `left`, con `validate="many_to_one"`, claves únicas y auditoría semántica: 889 enlazados y dos sin puerto. El orden de escala y la fecha contextualizan el viaje; no son evidencia independiente ni permiten inferir nacionalidad o causalidad.

Las correlaciones y V de Cramér son descriptivas. Los análisis usan denominadores por relación; se muestran tamaños familiares exactos y agrupados. Se comparan escenarios con/sin atípicos o coincidencias sin modificar la base final. No se hacen modelos predictivos ni pruebas de significación.

## Informe complementario

El PDF sintetiza el notebook en cinco páginas, incluida portada y bibliografía. Contiene los nueve apartados, dos tablas compactas y una figura con resultados calculados, y referencias cruzadas a secciones, tablas y figuras del notebook. La Tabla 11.1 verifica 27 controles, nueve de ellos sobre cifras citadas en el informe.
