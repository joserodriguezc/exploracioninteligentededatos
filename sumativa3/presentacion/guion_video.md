# Guion del video — Proyecto final, Fase 4

**MCDI503 · Exploración inteligente para la ciencia de datos · Grupo 10**
Presentación: [`mcdi503_f4_sumativo_grupo10.pptx`](mcdi503_f4_sumativo_grupo10.pptx) · Duración objetivo: **≈ 20 minutos** (total planificado: **20:00**)

Este guion se genera desde las notas del orador de la presentación, así que el texto de cada diapositiva coincide con sus notas.
Todas las cifras provienen del notebook ejecutado (`sumativa3/notebooks/mcdi503_f4_sumativo_grupo10.ipynb`) y se validan en su Tabla 7.2.

## Reparto y estructura

Reparto: José Ignacio: 6:15 · Sebastián: 7:00 · Yerko: 6:45.

| Apartado del video (entregable §III) | Diapositivas | Integrante |
|---|---|---|
| I. Problema y contexto del proyecto | D1–D3 | José Ignacio |
| II. Dataset y recorrido desarrollado | D4–D5 | José Ignacio |
| III. Principales hallazgos exploratorios previos | D6–D8 | Sebastián |
| IV. Transformaciones y variables derivadas | D9–D12 | Sebastián (D9–D10) · Yerko (D11–D12) |
| V. Selección preliminar de características | D13–D15 | Yerko |
| VI. Valor analítico del cierre del proyecto | D16–D18 | Yerko (D16) · Sebastián (D17) · José Ignacio (D18) |
| VII. Limitaciones y cierre final | D19–D21 | José Ignacio |

## Cronograma

| # | Diapositiva | Integrante | Inicio | Duración |
|---|---|---|---|---|
| D1 | Portada | José Ignacio | 0:00 | 0:30 |
| D2 | ¿Qué atributos explican quién sobrevivió al Titanic? | José Ignacio | 0:30 | 1:00 |
| D3 | Cuatro preguntas guían el cierre | José Ignacio | 1:30 | 0:45 |
| D4 | Cuatro fuentes verificadas, una misma muestra | José Ignacio | 2:15 | 0:50 |
| D5 | El recorrido: de describir a preparar para modelar | José Ignacio | 3:05 | 0:45 |
| D6 | Lo que dejó el EDA y la decisión que motiva | Sebastián | 3:50 | 1:00 |
| D7 | Anomalías revisadas: las tarifas altas no son errores… ni datos confirmados | Sebastián | 4:50 | 1:45 |
| D8 | Error, anomalía plausible o patrón: 10 casos clasificados | Sebastián | 6:35 | 1:00 |
| D9 | Un pipeline único, sin fuga de información | Sebastián | 7:35 | 0:45 |
| D10 | T1 + T2: corregir la unidad, luego comprimir la escala | Sebastián | 8:20 | 1:15 |
| D11 | T3: imputar la edad según el perfil, no con una sola mediana | Yerko | 9:35 | 1:15 |
| D12 | Ocho grupos de variables nuevas con sentido histórico | Yerko | 10:50 | 1:30 |
| D13 | Seis criterios explícitos para 41 candidatas | Yerko | 12:20 | 1:00 |
| D14 | Menos variables, la misma información útil | Yerko | 13:20 | 1:15 |
| D15 | Decisión final: 4 priorizadas, 2 conservadas, 10 en revisión, 25 descartadas | Yerko | 14:35 | 0:45 |
| D16 | Antes y después del pipeline | Yerko | 15:20 | 1:00 |
| D17 | Reproducible y verificable de principio a fin | Sebastián | 16:20 | 1:15 |
| D18 | Qué aprendimos del problema y para qué sirve | José Ignacio | 17:35 | 0:45 |
| D19 | Supuestos y limitaciones explícitos | José Ignacio | 18:20 | 0:45 |
| D20 | Síntesis del recorrido y próximos pasos | José Ignacio | 19:05 | 0:45 |
| D21 | Referencias | José Ignacio | 19:50 | 0:10 |
| | **Total** | | | **20:00** |

## Texto por diapositiva

### D1. Portada

**José Ignacio · 0:30 · inicio 0:00**

Buenos días. Somos el Grupo 10 y presentamos el cierre del proyecto: un pipeline exploratorio reproducible para estudiar la supervivencia en el Titanic. Vamos a recorrer el problema, el dataset y las fases previas, y nos vamos a detener en las decisiones de esta Fase 4: transformaciones, variables nuevas y selección preliminar de características.

### D2. ¿Qué atributos explican quién sobrevivió al Titanic?

**José Ignacio · 1:00 · inicio 0:30**

El problema que trabajamos durante todo el curso es explicar la supervivencia registrada de los pasajeros a partir de sus atributos personales y del viaje. Es un caso clásico, pero tiene todo lo que exige un proceso de datos real: faltantes, redundancias, anomalías y variables escondidas en texto. El objetivo general del proyecto fue pasar de una exploración descriptiva a un conjunto preparado y documentado para modelar. El valor para la toma de decisiones es saber qué variables importan, cuáles sobran y cuáles podrían inducir error, antes de invertir en un modelo.

### D3. Cuatro preguntas guían el cierre

**José Ignacio · 0:45 · inicio 1:30**

El cierre se organizó en cuatro preguntas, una por cada indicador de la fase. Primero, qué transformaciones piden los hallazgos del EDA y qué efecto tienen. Segundo, qué variables nuevas aportan información con sentido histórico. Tercero, qué características se priorizan, se conservan, se revisan o se descartan, y con qué criterio. Y cuarto, cómo dejamos todo registrado para que cualquiera pueda reproducirlo. El alcance es preparatorio: usamos un modelo lineal solo como referencia de utilidad, no como modelo final.

### D4. Cuatro fuentes verificadas, una misma muestra

**José Ignacio · 0:50 · inicio 2:15**

La base es la misma de todo el curso: la copia de seaborn con 891 pasajeros y 15 variables. En esta fase sumamos el train.csv de Kaggle, que tiene las mismas 891 personas en el mismo orden; lo comprobamos columna a columna y coincide en las 891 filas. Su aporte es el nombre, el boleto y la cabina, que seaborn no incluye. También usamos el manifiesto titanic3 de Vanderbilt, con 1.309 pasajeros, solo para contrastar valores y contar cuántas personas comparten cada boleto. Sus columnas de bote y cuerpo no se usan, porque son posteriores al naufragio y serían fuga. Todas las fuentes se verifican con su huella SHA-256 antes de leerlas.

### D5. El recorrido: de describir a preparar para modelar

**José Ignacio · 0:45 · inicio 3:05**

Este es el recorrido completo. En la Fase 1 describimos el dataset y su estructura. En las Fases 2 y 3 diagnosticamos la calidad, limpiamos sin imputar, integramos el catálogo de puertos y exploramos relaciones y anomalías. La Fase 4 toma esos hallazgos y los convierte en decisiones de ingeniería y selección de variables, dentro de un pipeline único. Ahora Sebastián presenta los hallazgos que sostienen esas decisiones.

### D6. Lo que dejó el EDA y la decisión que motiva

**Sebastián · 1:00 · inicio 3:50**

Estos son los hallazgos de la Fase 3 que motivaron cada decisión, recalculados en el notebook. La tarifa es muy asimétrica, con 116 atípicos: eso lleva a las transformaciones T1 y T2. Faltan 177 edades, sobre todo en tercera clase: eso motiva la imputación contextual y el título. La brecha por sexo es enorme, 74 contra 19 por ciento, y hay un gradiente por clase. La relación con el tamaño familiar no es lineal: los que viajan solos y las familias grandes sobreviven menos. Y había 107 filas idénticas sin un identificador que las explicara.

### D7. Anomalías revisadas: las tarifas altas no son errores… ni datos confirmados

**Sebastián · 1:45 · inicio 4:50**

Aquí retomamos la retroalimentación de la Fase 3. Separar por clase ya mostraba que 104 de las 116 tarifas atípicas eran de primera clase, pero de eso concluimos que estaban libres de errores, y eso era excesivo. Con las nuevas fuentes encontramos tres cosas. Primero, la tarifa es del boleto y no de la persona: 928 de 929 boletos tienen un solo importe que se repite en todos sus titulares. El boleto de 512 libras, repartido entre sus cuatro titulares, son 128 por persona. Segundo, las 891 personas coinciden con titanic3 en todo, pero ambas fuentes vienen de la misma compilación: eso es consistencia, no confirmación. Confirmar cada importe requeriría los registros originales de venta. Y tercero, el gráfico muestra que el límite global mezcla tres estructuras de precio distintas.

### D8. Error, anomalía plausible o patrón: 10 casos clasificados

**Sebastián · 1:00 · inicio 6:35**

Con esto clasificamos cada anomalía en una categoría explícita y dejamos escrito qué no se puede afirmar. Hay un posible error de registro: el boleto 7534 tiene dos importes distintos en ambas fuentes, y lo dejamos visible en vez de corregirlo sin evidencia. Las 107 filas idénticas resultaron ser personas distintas, porque los 891 nombres son únicos. Las tarifas cero, las edades estimadas y la cabina T son anomalías plausibles que conservamos. Ninguna regla estadística convierte un valor en error.

### D9. Un pipeline único, sin fuga de información

**Sebastián · 0:45 · inicio 7:35**

Todo el pipeline está definido una sola vez en el notebook. derivar_variables es un paso sin estado: cada variable se calcula a partir de la propia fila o del manifiesto, nunca del resultado. Después vienen los pasos que aprenden parámetros: la imputación contextual y el ColumnTransformer, que escala y codifica. Estos forman un Pipeline de scikit-learn que se vuelve a ajustar dentro de cada partición de validación, así que la evaluación no ve datos de prueba.

### D10. T1 + T2: corregir la unidad, luego comprimir la escala

**Sebastián · 1:15 · inicio 8:20**

La primera transformación corrige la unidad: dividimos la tarifa del boleto por las personas que lo comparten, contadas en el manifiesto completo de 1.309 pasajeros. Esto importa porque 207 pasajeros tienen compañeros de boleto fuera de nuestra muestra. Con eso la asimetría baja de 4,79 a 3,16 y el máximo de 512 a 128 libras. Luego aplicamos log1p, que admite las tarifas cero y es reversible, y la asimetría queda en 0,07. No eliminamos ni recortamos ningún registro: los extremos siguen visibles, solo pesan menos.

### D11. T3: imputar la edad según el perfil, no con una sola mediana

**Yerko · 1:15 · inicio 9:35**

Para la edad comparamos dos estrategias. Con la mediana global, 28 años, el 22,67 por ciento de los registros queda en un único valor, y un niño sin edad recibe la misma edad que un adulto joven. Imputando por la mediana de título por clase, ese porcentaje baja a 12,12 y los niños Master reciben 4 años. La variable age_missing conserva la marca de que el dato faltaba. Además: el puerto, con solo dos faltantes, se imputa con la moda y queda marcado; las numéricas se estandarizan, porque el RobustScaler estiraba demasiado las colas de los conteos; y las categóricas se codifican en indicadores.

### D12. Ocho grupos de variables nuevas con sentido histórico

**Yerko · 1:30 · inicio 10:50**

Creamos ocho grupos de variables. La más valiosa es el título, que extraemos del nombre: resume sexo y etapa de vida. Los niños Master sobreviven 57,5 por ciento, frente a 15,7 de los hombres adultos, una diferencia que el sexo por sí solo no captura. Los grupos familiares y de boleto reproducen la forma no monótona. woman_or_child codifica la norma de mujeres y niños primero, y la interacción sexo por clase va de 13,5 por ciento en hombres de tercera a casi 97 en mujeres de primera. La línea gris es la tasa global de 38 por ciento.

### D13. Seis criterios explícitos para 41 candidatas

**Yerko · 1:00 · inicio 12:20**

Para seleccionar usamos seis criterios explícitos: relevancia, medida con información mutua y asociación; redundancia, con un umbral de 0,70 entre candidatas; interpretabilidad; consistencia, que mira faltantes y varianza; fuga de información; y utilidad preliminar, con validación cruzada. El mapa de calor muestra la redundancia: por ejemplo, sex y title tienen una V de 0,99, y la clase y la tarifa por persona una correlación de −0,81. Cuando dos variables son redundantes, dejamos como núcleo la más interpretable o relevante.

### D14. Menos variables, la misma información útil

**Yerko · 1:15 · inicio 13:20**

Comparamos conjuntos de variables con una regresión logística validada 25 veces. El conjunto seleccionado, con 12 columnas, alcanza un AUC de 0,872, frente a 0,855 de las variables originales y 0,876 usando las 53 columnas de todas las candidatas: la diferencia es menor que la variación entre particiones. El conjunto F es un control de fuga: con la variable alive el AUC llega a 1, porque copia el resultado. La ablación confirma qué importa: quitar el título cuesta 0,108 de AUC, y reemplazarlo por el sexo cuesta 0,012.

### D15. Decisión final: 4 priorizadas, 2 conservadas, 10 en revisión, 25 descartadas

**Yerko · 0:45 · inicio 14:35**

Esta es la decisión final. Priorizamos el título, la clase, el grupo familiar y la edad imputada. Conservamos la tarifa por persona, que es redundante con la clase pero agrega variación dentro de cada clase, y la marca de edad faltante. Diez variables quedan en revisión, para probarlas con modelos no lineales. Y descartamos 25: duplicados, variables contenidas en otras más informativas y la variable alive, que es fuga. El gráfico muestra que la relevancia por sí sola no decide: alive es la más relevante y se descarta.

### D16. Antes y después del pipeline

**Yerko · 1:00 · inicio 15:20**

Este es el resultado del pipeline sobre los datos. Al inicio, 709 filas, casi el 80 por ciento, tenían algún faltante en los predictores; al final, ninguna, y la ausencia quedó como variable. La tarifa pasó a la unidad correcta y casi simétrica. Todo quedó numérico y en escala común: una matriz de 891 por 12. Y cada una de las 41 columnas tiene documentados su origen y su decisión. Las 107 filas que parecían duplicados resultaron ser personas distintas.

### D17. Reproducible y verificable de principio a fin

**Sebastián · 1:15 · inicio 16:20**

Todo lo que hemos mostrado sale de un único notebook, y cualquiera puede comprobarlo. Para reproducirlo bastan dos comandos: el primero instala las versiones exactas de las librerías, fijadas en el archivo de bloqueo, y el segundo ejecuta el notebook de principio a fin, sin pasos manuales. Antes de leer cualquier dato, el notebook verifica la huella SHA-256 de las cuatro fuentes; si un archivo cambió, se detiene. Al final corre 20 comprobaciones automáticas: que el objetivo y el orden de las filas no cambiaron, que la matriz final no tiene faltantes ni variables de fuga, y que las cifras clave que citamos en el informe y en esta presentación son las que produce la ejecución. Si una falla, el notebook se detiene. Y cada decisión queda en un registro con su motivo, su efecto medido y la alternativa descartada.

### D18. Qué aprendimos del problema y para qué sirve

**José Ignacio · 0:45 · inicio 17:35**

¿Qué nos deja este cierre? Tres cosas. La primera es una comprensión más precisa del problema: la supervivencia se ordena en torno al título, que resume sexo y etapa de vida, a la clase y al tamaño del grupo de viaje. Y las tarifas extremas se explican sobre todo por la estructura de precios y los boletos compartidos, aunque cada importe no se puede confirmar. La segunda es un dataset completo y en escala común, donde cada variable tiene una decisión justificada. La tercera es un pipeline reutilizable: como se reajusta dentro de cada partición, no filtra información y se puede aplicar al conjunto de prueba de Kaggle sin reescribir ningún paso.

### D19. Supuestos y limitaciones explícitos

**José Ignacio · 0:45 · inicio 18:20**

Ahora, los límites. Trabajamos con 891 de los 1.309 pasajeros, sin tripulación. Sobre las tarifas: Kaggle y titanic3 se compilaron a partir de la misma fuente, la Encyclopedia Titanica. Por eso, que coincidan solo descarta errores al copiar los datos: si un importe ya venía mal en el origen, estaría mal en las dos. Confirmarlo exigiría los registros originales de venta. Además, suponemos que el importe se reparte por igual dentro de cada boleto y que la edad falta al azar dentro de cada título y clase. La selección se validó con un solo modelo lineal. Y lo que mostramos son asociaciones, no causas.

### D20. Síntesis del recorrido y próximos pasos

**José Ignacio · 0:45 · inicio 19:05**

En síntesis, partimos de describir un dataset, aprendimos a diagnosticarlo y explorarlo, y cerramos con un pipeline que transforma, crea y selecciona variables con decisiones documentadas. La continuidad natural es una etapa de modelamiento: comparar modelos lineales y no lineales con la selección final y las variables en revisión, siempre con el pipeline dentro de la validación cruzada, y probar la sensibilidad a la imputación de la edad. Muchas gracias.

### D21. Referencias

**José Ignacio · 0:10 · inicio 19:50**

Estas son las fuentes de datos y metodológicas usadas. Todo el detalle está en el notebook y el informe.

## Indicaciones de grabación

- Toda la grabación se hace sobre la presentación; no hace falta abrir el notebook. Grabar con la presentación a pantalla completa y la cámara de quien habla visible en una esquina. Cada cambio de integrante se anuncia con una frase de traspaso (por ejemplo: «Sebastián nos cuenta qué dejó el EDA»).
- En las diapositivas con figura, señalar con el puntero el elemento que se menciona: el límite IQR en la Figura 3.1, la barra C en la Figura 6.2 y el control de fuga en gris.
- El mensaje sobre anomalías (D7–D8) responde a la retroalimentación de la Sumativa 2 y debe decirse tal cual: las tarifas altas son **plausibles dentro de su clase** y **consistentes entre fuentes**, pero **confirmar cada importe requeriría otra fuente**. No decir «libres de errores».
- Hablar de asociación, no de causa. «AUC preliminar» siempre con «referencia, no modelo final».
- Exportar en MP4 (1080p). Revisar que dure entre 18 y 22 minutos y que el audio sea parejo entre integrantes.
