# Guía de estudio de Miguel · Proyecto III de Minería de Datos

Abre el [notebook](notebooks/proyecto_3.ipynb) junto a esta guía. **Empieza a estudiar por tu Fase III.** Si vas a ejecutar el código, usa el orden original del notebook desde la primera celda. Las referencias como «celda 42» cuentan desde 1 e incluyen las celdas Markdown. Puedes encontrar cada bloque buscando en el notebook el nombre de la variable o función que aparece junto al número.

| Orden de estudio | Qué deberías poder hacer al terminar |
|---|---|
| [1. Mi Fase III en detalle](#fase3) | Seguir una predicción, calcular las métricas y defender la elección del modelo. |
| [2. Fase I](#fase1) | Reconstruir una fila cliente-mes usando las ventas. |
| [3. Fase II](#fase2) | Explicar de dónde vienen los modelos y sus umbrales. |
| [4. Fase III en palabras sencillas](#repaso) | Contar tu trabajo a la junta en un minuto. |
| [5. Fase IV](#fase4) | Convertir los resultados en decisiones que puedan ponerse a prueba. |
| [6. Práctica y seguimiento](#practica) | Ensayar preguntas sobre el código y registrar dónde necesitas otra explicación. |

<a id="fase3"></a>

## 1. Mi Fase III · Cómo evalué y elegí el modelo

**Tu pregunta.** Al terminar el mes sabemos quién compró. ¿Podemos identificar cuáles de esos compradores volverán el mes siguiente? Jeremy te entrega dos modelos entrenados. Tu tarea es comprobar qué hicieron en **los mismos 80 casos cliente-mes de 2013**. Un cliente puede aparecer en más de un mes. En siete de los 80 casos hubo recompra.

### 1.1 Sigue una predicción real antes de leer el bucle

Al cierre de octubre, el cliente 6 había comprado. La logística le asignó **0,0716** de probabilidad estimada de recompra para noviembre. El umbral elegido en validación era **0,10**. Como 0,0716 es menor que 0,10, el modelo predijo **0**. En noviembre el cliente compró, por lo que la etiqueta real fue **1**. Acabas de reconstruir el único falso negativo de la logística.

| Cliente y mes de resultado | Probabilidad de la logística | Predicción con umbral 10 % | Real | Interpretación |
|---|---:|---:|---:|---|
| 52 · junio | 20,07 % | 1 | 1 | Verdadero positivo (VP). Se detectó la recompra. |
| 15 · enero | 13,90 % | 1 | 0 | Falso positivo (FP). Se habría revisado un caso que no recompró. |
| 6 · noviembre | 7,16 % | 0 | 1 | Falso negativo (FN). La recompra quedó fuera de las alertas. |
| 1 · enero | 0,06 % | 0 | 0 | Verdadero negativo (VN). Se acertó la ausencia de recompra. |

**Prueba oral.** Si el profesor tapa la última columna, di primero qué predijo el modelo y luego qué ocurrió. «Positivo» significa que el modelo señaló recompra. «Verdadero» o «falso» indica si esa predicción coincidió con la realidad. Puedes localizar los cuatro ejemplos por cliente, mes y modelo en el [detalle de predicciones](resultados/tablas/fase3_predicciones_prueba.csv).

### 1.2 Qué recibes al iniciar tu fase · celdas 36, 40 y 42

| Objeto del código | Qué contiene | Para qué lo necesitas |
|---|---|---|
| `X_prueba` | Las siete características de cada caso reservado. | Es la entrada con que el modelo calcula la probabilidad. |
| `y_prueba` | Los 80 resultados reales, escritos como 0 o 1. | Permite comprobar la predicción una vez emitida. |
| `modelos_ajustados` | Un diccionario con la logística, el árbol y la referencia ya entrenados con los 325 casos de desarrollo. | Usas un modelo por vuelta del bucle. |
| `umbrales_modelos` | 0,10 para logística y 0,50 para árbol y referencia. | Convierte cada probabilidad en una decisión. |
| `prueba_reservada` | Incluye las claves de cliente y mes. | Permite regresar desde un error hasta el caso que lo produjo. |
| `modelos_validacion` | Versiones de los modelos entrenadas con el pasado disponible en cada bloque anual. | En la celda 56 recuperas la versión que corresponde a cada año. |

La celda 40 imprime los modelos, los umbrales y la longitud de `X_prueba` y `y_prueba`. **Tener 80 filas en ambos objetos no basta para saber si están en el mismo orden.** Por eso, al empezar la comparación, la celda 42 ejecuta `assert X_prueba.index.equals(y_prueba.index)`. Si se ordenara una tabla por cliente y la otra por probabilidad, podrías atribuir a una persona el resultado de otra. Ese control compara los índices y su orden.

### 1.3 De siete variables a una probabilidad · celda 42

```python
for familia, nombre in nombres_evaluacion.items():
    modelo = modelos_ajustados[familia]
    umbral = umbrales_modelos[familia]

    indice_recompra = list(modelo.classes_).index(1)
    probabilidades = modelo.predict_proba(X_prueba)[:, indice_recompra]
```

| Línea o expresión | Cómo explicársela al profesor |
|---|---|
| `.items()` | Recorre pares de clave y valor. Por ejemplo, `familia` vale `"ArbolDecision"` y `nombre` contiene el rótulo «Árbol de decisión» para la tabla. |
| `modelos_ajustados[familia]` y `umbrales_modelos[familia]` | La misma clave recupera el modelo y su umbral correspondiente. Así cada uno conserva la configuración fijada en validación. |
| `modelo.classes_` | Guarda el orden de las clases que aprendió el clasificador. `list(...).index(1)` busca la posición de la clase «sí recompra». |
| `predict_proba(X_prueba)` | Devuelve una fila por caso y una columna por clase. Aquí se obtiene una matriz de 80 × 2. En la logística y el árbol, el pipeline primero aplica las transformaciones aprendidas. |
| `[:, indice_recompra]` | Los dos puntos toman todas las filas. Lo que sigue a la coma elige una columna. El resultado son 80 probabilidades estimadas de recompra. |

El bloque siguiente arma `casos_evaluados` con las columnas `Real` y `Puntuacion`. Llama a `metricas_de_validacion(casos_evaluados, umbral)`, guarda un diccionario por modelo en `filas_evaluacion` y lo convierte en `comparacion_prueba`. Aunque la función se definió en la Fase II, calcula sobre **el bloque que recibe**. En esta llamada recibe los datos de prueba. `to_csv(index=False)` guarda la tabla sin el índice de pandas y `display(...round(4))` redondea la vista que lees en el notebook.

**Si te preguntan «¿dónde entrenas el modelo en este bloque?»** El entrenamiento final ocurrió en la celda 36 con `.fit(X_desarrollo, y_desarrollo)`. Aquí uso `predict_proba` para aplicar lo aprendido a casos posteriores. Si ajustara el modelo con las respuestas de 2013, perdería el sentido de la prueba reservada.

### 1.4 Cómo se calculan las métricas · celda 32, llamada desde la 42

```python
real = bloque["Real"].to_numpy()
pred = (bloque["Puntuacion"].to_numpy() >= umbral).astype("int8")
tn, fp, fn, tp = confusion_matrix(real, pred, labels=[0, 1]).ravel()
```

1. `to_numpy()` extrae los valores de la columna en el orden de las filas.
2. `>= umbral` compara cada probabilidad con el punto de corte. Si el valor es exactamente igual al umbral, entra en las alertas. `astype("int8")` traduce `True` y `False` a 1 y 0.
3. `labels=[0, 1]` fija el orden de las clases. La matriz tiene filas reales y columnas predichas. `.ravel()` lee primero la fila de los negativos y después la de los positivos. Por eso el orden de asignación es **VN, FP, FN, VP**. Las letras inglesas `tn` y `tp` significan *true negatives* y *true positives*.
4. La función devuelve las métricas. Precisión, recall, F1 y exactitud usan `pred`. `roc_auc_score` recibe las puntuaciones originales para evaluar el orden entre casos. Si solo hay una clase real, el código guarda `np.nan` para el AUC.

**Reconstruye la matriz de la logística a mano.** Empieza por los dos totales reales, siete positivos y 73 negativos. De los siete, seis tuvieron alerta y uno quedó fuera. De los 73, hubo 17 alertas y quedaron 56 aciertos sin recompra.

| Resultado real | Predijo 0 | Predijo 1 | Total real |
|---|---:|---:|---:|
| 0 · Sin recompra | 56 VN | 17 FP | 73 |
| 1 · Con recompra | 1 FN | 6 VP | 7 |
| **Total predicho** | **57** | **23** | **80** |

| Pregunta en palabras | Cálculo con tus números | Qué significa para el equipo |
|---|---|---|
| ¿Cuántas alertas acerté? | Precisión = VP / (VP + FP) = 6/23 = **26,09 %** | Entre los casos que habría revisado, aproximadamente uno de cada cuatro recompró. |
| ¿Cuántas recompras encontré? | Recall o sensibilidad = VP / (VP + FN) = 6/7 = **85,71 %** | Encontré seis de los siete positivos observados. |
| ¿Qué equilibrio logré entre precisión y recall? | F1 = 2VP / (2VP + FP + FN) = 12/30 = **0,40** | Las 17 falsas alarmas pesan en el F1 aunque el recall sea alto. |
| ¿Qué proporción de todos los casos acerté? | Exactitud = (VP + VN) / total = 62/80 = **77,50 %** | Incluye los aciertos en ambas clases. |
| ¿Qué proporción de negativos activó una alerta? | Tasa de falsos positivos = FP / (FP + VN) = 17/73 = **23,29 %** | Es la coordenada horizontal del punto de la logística en la curva ROC. |

**Pregunta de denominadores.** «¿El 23,29 % de las alertas fueron falsas?» La proporción de alertas falsas entre las **23 alertas** es 17/23, o **73,91 %**. El 23,29 % sale al dividir entre **los 73 casos sin recompra**. Dibuja el borde de la columna o fila correspondiente antes de dividir.

### 1.5 Leer la comparación y las curvas · celdas 42 y 44

| Modelo en prueba de 2013 | Umbral | Exactitud | Precisión | Recall | F1 | ROC/AUC |
|---|---:|---:|---:|---:|---:|---:|
| Referencia mayoritaria | 0,50 | 91,25 % | 0 | 0 | 0 | 0,5000 |
| Regresión logística | 0,10 | 77,50 % | 26,09 % | 85,71 % | **0,40** | 0,8258 |
| Árbol de decisión | 0,50 | 91,25 % | 0 | 0 | 0 | **0,8973** |

Fuente de los valores y conteos completos por modelo. [Tabla comparativa](resultados/tablas/fase3_comparacion_prueba.csv)

**¿Cómo puede el árbol tener el mayor AUC y perder por F1?** Imagina tomar una recompra y un caso sin recompra al azar. El AUC mide con qué frecuencia el positivo queda por encima en puntuación, dando medio crédito a los empates. El árbol ordenó bien muchos de esos pares. Su mayor puntuación en 2013 fue **0,3563**. Con un umbral de **0,50**, todos los casos quedaron por debajo y emitió cero alertas. Acertó los 73 negativos, perdió los siete positivos y su F1 fue cero. Su precisión se registra como cero por la convención `zero_division=0` cuando el denominador es cero.

**¿Cómo se dibuja esa diferencia?** `plt.subplots` crea una figura para las curvas y otra con tres ejes para las matrices. `zip(..., ejes_matrices)` empareja cada modelo con su panel. `RocCurveDisplay.from_predictions(y_prueba, probabilidades, ...)` varía el umbral y dibuja sensibilidad frente a tasa de falsos positivos. Para el umbral utilizado, `predicciones[reales == 0]` conserva los negativos. La media de las comparaciones `== 1` da la fracción con alerta. Al filtrar `reales == 1` se obtiene el recall. `scatter` coloca el punto y `annotate` escribe el umbral. La logística cae cerca de **(0,233, 0,857)** y el árbol en **(0, 0)**. La diagonal sirve de referencia a un ordenamiento al azar. `ConfusionMatrixDisplay.from_predictions` recibe las clases ya decididas. `savefig` exporta y `plt.show()` muestra las figuras. [Curvas ROC](resultados/figuras/fase3_curvas_roc.png) · [Matrices de confusión](resultados/figuras/fase3_matrices_confusion.png)

### 1.6 De la matriz al caso individual · celdas 46 y 49

```python
detalle["Prediccion"] = (detalle["ProbabilidadRecompra"] >= umbral).astype(int)
detalle["FalsaAlarma"] = detalle["Real"].eq(0) & detalle["Prediccion"].eq(1)
detalle["RecompraPerdida"] = detalle["Real"].eq(1) & detalle["Prediccion"].eq(0)
detalle["RecompraDetectada"] = detalle["Real"].eq(1) & detalle["Prediccion"].eq(1)
```

- **Antes de estas líneas**, `prueba_reservada.loc[X_prueba.index, ...]` recupera las claves en el orden de la prueba. `detalle = claves_prueba.copy()` permite añadir columnas a una tabla propia de cada modelo. Una vez verificado el orden, `y_prueba.to_numpy()` aporta la realidad fila por fila.
- **En las tres marcas**, `.eq` pregunta si los valores son iguales y `&` exige que se cumplan las dos condiciones en esa fila. El cliente 15 de enero queda marcado en `FalsaAlarma` y el cliente 6 de noviembre en `RecompraPerdida`.
- **Después**, `pd.concat(..., ignore_index=True)` apila los resultados de los tres modelos y asigna un índice nuevo. Hay **3 × 80 = 240 filas**. El control `duplicated(["Modelo", "IdCliente", "MesCorte"])` verifica que cada caso aparezca una sola vez dentro de cada modelo.
- **Para explicar cuándo falló**, `.loc[...]` selecciona solo la logística y `groupby("MesResultado").agg(...)` agrupa por el mes en que se observa el desenlace. `size` cuenta filas. `sum` cuenta los unos de la etiqueta o las marcas verdaderas. De enero a mayo hubo una alerta falsa por mes. Junio tuvo tres falsas alarmas y noviembre la única recompra perdida.
- **La celda 49** convierte tres columnas de ese resumen en barras con `plot.bar`. `max().max()` encuentra el mayor conteo entre todos los meses y series para graduar el eje con enteros. [Desempeño mensual](resultados/figuras/fase3_desempeno_mensual_logistica.png)

### 1.7 Elegir un modelo y poner a prueba el argumento · celdas 51 y 53

La celda 51 toma `comparacion_prueba["F1"].max()` y filtra con `.eq(f1_maximo)`. Esto conserva todas las filas empatadas en el máximo. En 2013 solo quedó la logística. **Puedes defender «obtuvo el mejor F1 con los umbrales fijados»**. Hubo siete positivos, de modo que una recompra más o menos cambia el recall en 1/7, unos 14,3 puntos porcentuales. Se usó 2013 para comparar y elegir al ganador. Otro período permitiría comprobar cómo funciona después de esa elección.

**El profesor cambia la pregunta.** «La junta solo tiene capacidad para revisar 23 casos. ¿Cuál modelo pondría más recompras en esa lista?» Ahora se ordenan las probabilidades y se toma un número fijo de filas por modelo. En el notebook el cupo corresponde a las 23 alertas que la logística produjo en todo 2013.

| Expresión de la celda 53 | Qué hace y por qué |
|---|---|
| `groupby("Modelo", sort=False)` | Forma una lista independiente por modelo, así los tres reciben el mismo cupo. |
| `sort_values(..., ascending=[False, True, True])` | Ordena primero la probabilidad de mayor a menor. En caso de empate usa el mes más temprano y luego el ID más pequeño. |
| `head(cupo)` y `seleccionados["Real"].sum()` | Toma los primeros 23 y cuenta cuántos recompraron. |
| `.iloc[-1]`, `.gt(puntuacion_corte)` y `.eq(puntuacion_corte)` | Lee la puntuación del último seleccionado. Identifica quién entra con seguridad y quién depende del desempate. |
| `plazas_empate`, `max(0, ...)` y `min(...)` | Calcula las plazas que quedan en el grupo empatado. Para el mínimo se intenta llenarlas primero con negativos. Para el máximo, primero con positivos. En ambos se suman los positivos que ya estaban por encima del corte. |

**Resultado.** El árbol recuperó **7/7** con precisión **7/23 = 30,43 %**. La logística recuperó **6/7** con precisión **6/23 = 26,09 %**. Para el árbol el mínimo y el máximo según el desempate fueron siete. La referencia asignó la misma puntuación a todos y el criterio de desempate recuperó cero, con rango posible de cero a siete. El cupo se definió después de observar el volumen de alertas de 2013. Además, el ordenamiento usa los 80 casos del año juntos. Para operar al cierre de cada mes haría falta definir un cupo mensual de antemano y evaluarlo respetando ese calendario.

### 1.8 Qué variables ayudaron a la logística · celdas 56, 58 y 60

**Piensa en el gasto.** Mantén fijas las etiquetas, las demás columnas y el modelo entrenado. Ahora reparte al azar entre los casos de validación los valores de `Gasto90dUM`. Se conservan los montos que existían, pero cada comprador puede recibir el de otro. Si al romper esa correspondencia baja el F1, el modelo aprovechaba información que llevaba esa variable.

1. **Celda 56.** `f1_recompra_con_umbral(modelo, datos, etiquetas)` vuelve a obtener la probabilidad de la clase 1 y aplica el umbral logístico 0,10. `pos_label=1` especifica que interesa la recompra. Pasar esa función como `scoring` hace que la importancia se mida con la misma regla de alertas que defendiste.
2. `for anio, _, indices_validacion in bloques_temporales` recupera el año y las filas a evaluar. `_` indica un dato de esa tupla que aquí se ignora. `continue` salta los años fuera de 2010 y 2011. En 2012 hubo cero recompras. Con el convenio usado el F1 positivo sería cero incluso después de desordenar una variable, por lo que ese bloque no distingue su aporte.
3. `modelos_validacion[familia_importancia][anio]` recupera la logística entrenada con años anteriores a ese bloque. `.loc[indices_validacion]` selecciona los compradores y etiquetas del año correspondiente. El F1 original fue **0,5185** en 2010 y **0,4000** en 2011.
4. `permutation_importance(..., n_repeats=30, random_state=SEMILLA)` desordena **una columna a la vez**, 30 veces, y vuelve a medir el F1. `importances_mean` resume el F1 original menos el F1 tras la permutación. La semilla permite repetir las permutaciones.
5. **Celda 58.** La tabla tiene una fila por variable. `mean(axis=1)` promedia las dos caídas anuales en esa fila, dando el mismo peso a ambos años. `sort_values(..., ascending=False)` las ordena por esa media y `to_csv` guarda el resultado.
6. **Celda 60.** `set_index("Variable")` pone los nombres de variables en el eje. `plot.barh` dibuja barras horizontales separadas para 2010 y 2011 y `axvline(0)` marca el cero. Así se ve si la importancia se sostuvo en ambos años.

| Variable | Caída F1 en 2010 | En 2011 | Promedio | Cómo defenderla |
|---|---:|---:|---:|---|
| Gasto en 90 días | 0,1551 | 0,1691 | **0,1621** | Tiene la mayor caída media y aporta en ambos bloques. |
| Días desde la última compra | 0,1760 | 0,0697 | **0,1228** | La recencia tuvo más peso en 2010. |
| Antigüedad observada | 0,2069 | 0,0106 | **0,1088** | Su media oculta una diferencia marcada entre años. |

**Si preguntan «¿entonces gastar más hace volver al cliente?»** La permutación mide cuánto empeora la predicción al romper la correspondencia entre variable y cliente. Para saber en qué dirección cambia la puntuación habría que analizar el modelo y sus predicciones. Para afirmar que una acción provoca recompras habría que medir su efecto. Cuando la caída es cercana a cero hubo poco cambio con esta métrica. Una caída negativa indica que, en promedio, el F1 mejoró al desordenar esa columna en los bloques evaluados. [Tabla de importancia](resultados/tablas/fase3_importancia_logistica.csv) · [Gráfico por año](resultados/figuras/fase3_importancia_logistica.png)

<a id="fase1"></a>

## 2. Fase I · Cómo Brian construyó el caso que tú evalúas

**Pregunta de entrada.** El archivo original tiene líneas de factura. Si un comprador paga cinco canciones en una sola factura, hay cinco filas. El equipo quiere predecir si ese comprador vuelve al mes siguiente. Por eso reúne las compras del mismo cliente en el mismo mes antes de crear la etiqueta. De **2.240 líneas, 412 facturas y 59 clientes** se obtienen **405 oportunidades cliente-mes** con resultado observable y **40 recompras**. El KPI-04 resume la retención del grupo. La predicción se hace para cada integrante.

### 2.1 De la venta al ejemplo supervisado · celdas 3 a 15

| Celda | Qué buscar en el código | Qué entra, qué hace y qué sale |
|---:|---|---|
| 3 | `Path.cwd()`, `pd.read_csv`, `hashlib.sha256` | Busca el archivo desde la raíz o el directorio del notebook, prepara las carpetas de resultados, fija la ventana de 90 días y el último mes observable. Carga las 66 columnas originales. La huella SHA-256 permite detectar un cambio en el archivo de entrada. |
| 5 | `dtypes`, `nunique`, `isna`, `str.strip`, `assert` | Perfila tipos, valores distintos, nulos y texto vacío. Trabaja sobre una copia, convierte la fecha con `pd.to_datetime` y verifica claves únicas de línea, coherencia de facturas, importes y fechas. `np.allclose` comprueba que importe ≈ precio × cantidad admitiendo pequeños errores de representación decimal. |
| 7 | `groupby(["MesVenta", "IdCliente"]).agg(...)` | Produce una fila por comprador y mes. `nunique` cuenta facturas o géneros distintos. `sum` acumula dinero y unidades. Otra agrupación por mes crea el resumen general. Los controles concilian el total de ingresos y facturas con el origen. |
| 8 | `mensual_desarrollo`, `plt.subplots(2, 1)` | Filtra los meses previos a la prueba y dibuja dos series con la misma escala temporal, compradores distintos e ingresos. Una muestra personas y la otra unidades monetarias. |
| 10 | `MesCorte + 1`, `merge`, `fillna(0)` | Asigna el mes siguiente a cada comprador activo y busca al mismo cliente en ese mes. El cruce conserva a los compradores del mes de corte. Calcula también el KPI mensual y la distribución de la etiqueta en desarrollo. |
| 11 | `retencion_desarrollo` | Dibuja los compradores del mes anterior y los que volvieron, y debajo la tasa de retención. Los conteos permiten interpretar porcentajes obtenidos con grupos pequeños. |
| 13 | `ejemplo_enero` y el filtro por cliente 2 | Reconstruye enero de 2009 y comprueba contra las ventas que de seis compradores solo el cliente 2 volvió en febrero. KPI-04 de febrero = 1/6 = 16,67 %. |
| 15 | `construir_predictores` | Recorre cada mes de corte, toma el historial conocido, construye las variables y después une la etiqueta por cliente y mes. Así obtienes la tabla que llega a la Fase II. |

**La línea que suele provocar más preguntas en esta fase es el cruce de la celda 10.**

```python
cohortes = cohortes.merge(presencia_siguiente, on=["MesResultado", "IdCliente"],
                          how="left", validate="one_to_one")
cohortes["RecompraMesSiguiente"] = cohortes["RecompraMesSiguiente"].fillna(0).astype("int8")
```

Lee `on` como «deben coincidir el mes de resultado y el cliente». `how="left"` conserva también a quienes compraron en enero y no aparecen en febrero. `validate="one_to_one"` detectaría claves repetidas capaces de multiplicar las filas. Los clientes encontrados reciben 1. Para los demás, `fillna(0)` significa «el mes era observable y el cliente no compró». El filtro anterior exige `MesResultado <= 2013-12`. Así, quienes compraron en noviembre de 2013 tienen etiqueta observable en diciembre. Quienes compraron en diciembre necesitarían enero de 2014.

**Cómo leer la ventana de la celda 15.** `fin_exclusivo = (mes + 1).start_time` es el primer instante del mes siguiente. `historia` conserva fechas estrictamente anteriores a ese instante. `reciente` conserva dentro de esa historia las ventas desde 90 días antes, incluyendo el día inicial. La función usa `groupby` para los totales, la última venta conocida para país y recencia, y la primera venta registrada para antigüedad. Luego `pd.concat(filas)` une los bloques mensuales.

| Predictor entregado | Qué sabíamos al cierre |
|---|---|
| `RecenciaDias` | Días desde la última compra hasta el último día del mes. Un valor pequeño indica compra reciente. |
| `Facturas90d` | Cuántas facturas distintas tuvo ese comprador en la ventana. |
| `Gasto90dUM` | Cuánto sumaron sus importes en los últimos 90 días, en unidades monetarias. |
| `Generos90d` | Cuántos géneros musicales distintos compró en la ventana. |
| `AntiguedadObservadaDias` | Cuánto tiempo pasó desde su primera compra registrada en el extracto. Su relación con la empresa podría haber empezado antes. |
| `DiasVentanaObservados` | Cuántos días de la ventana cubre el archivo. Al principio del historial pueden estar disponibles menos de 90. |
| `PaisCliente` | País que figuraba en su última venta conocida. |

### 2.2 Cómo justifican y comprueban las variables · celdas 17 a 24

| Celda | Instrucciones que debes reconocer | Qué puedes explicar |
|---:|---|---|
| 17 | `describe().T`, `quantile`, `.corr`, `.rank().corr` | En el bloque inicial de 2009 calcula cuartiles y marca valores fuera de [Q1 − 1,5 × IQR, Q3 + 1,5 × IQR], donde IQR = Q3 − Q1. Pearson mide asociación lineal. Correlacionar los rangos obtiene Spearman y permite estudiar relaciones monótonas. |
| 18 | `boxplot`, `imshow` | Los diagramas de caja muestran distribuciones y casos extremos. Los mapas de calor muestran correlaciones. Gasto y unidades tuvieron correlación 1 en ese bloque. El equipo conservó gasto como predictor y unidades para auditoría. Los casos atípicos revisados tenían fechas e importes coherentes y se conservaron. |
| 20 | `columnas_predictoras`, `columna_objetivo`, `diccionario` | Declara seis numéricas y país como entradas. Distingue claves, fechas, variable de auditoría y etiqueta. Un `assert` comprueba que el objetivo quede fuera de las entradas. |
| 22 | `cliente in compradores_por_mes[mes_resultado]`, `assert_frame_equal` | Reconstruye todas las etiquetas comprobando la pertenencia del cliente al conjunto de compradores del mes siguiente. Para tres cortes recalcula las variables después de retirar las ventas futuras y exige igualdad. También comprueba la huella de entrada. |
| 24 | `to_csv` y `pd.read_csv` | Exporta la tabla cliente-mes, el diccionario y los resúmenes. Reabre la tabla para verificar dimensiones, unicidad y etiquetas. La salida principal contiene 405 filas y 13 columnas. |

**Preguntas para cerrar la fase.**

- **¿Por qué no borrar automáticamente un valor fuera de los límites IQR?** El criterio marca casos para revisar. En frecuencia, por ejemplo, si casi todos tienen el mismo número de facturas, el IQR puede valer cero. Una frecuencia diferente puede ser una compra válida.
- **¿Qué es fuga de información aquí?** Incluir en el gasto de octubre las compras de noviembre usaría el futuro para predecir noviembre. La fecha de corte y las reconstrucciones de la celda 22 ayudan a detectar ese error.
- **¿Por qué se repite un cliente entre desarrollo y prueba?** El problema consiste en predecir futuras compras de compradores conocidos en meses sucesivos. Se respeta el calendario y el ID se usa como clave para unir y auditar.

[Datos cliente-mes](resultados/tablas/cliente_mes.csv) · [Diccionario de variables](resultados/tablas/diccionario_cliente_mes.csv)

<a id="fase2"></a>

## 3. Fase II · Cómo Jeremy obtuvo los modelos y los umbrales

**Imagina que el calendario se detiene al cierre de 2009.** Conoces los resultados hasta diciembre. Entrenas con ellos, avanzas a 2010 y compruebas tus predicciones. Después amplías el entrenamiento con 2010 para evaluar 2011. Este proceso se llama validación temporal con ventana de entrenamiento creciente. El equipo reservó 2013 para tu evaluación.

| Meses de resultado usados para entrenar | Año validado | Casos de entrenamiento | Casos de validación | Recompras en validación |
|---|---:|---:|---:|---:|
| 2009 | 2010 | 76 | 83 | 12 |
| 2009–2010 | 2011 | 159 | 83 | 10 |
| 2009–2011 | 2012 | 242 | 83 | 0 |

**Por qué hay 249 casos de validación y 325 de desarrollo.** Los 76 iniciales aportan historia para el primer ajuste. Los tres bloques posteriores aportan 83 casos cada uno, de modo que hay 249 predicciones de validación por candidato. Tras elegir parámetros se reentrena con los 325 casos de desarrollo, que contienen 33 recompras. Las 80 observaciones restantes son la prueba. [Bloques temporales](resultados/tablas/fase2_bloques_temporales.csv)

### 3.1 Qué aprende cada modelo y cómo se evitan datos futuros

| Celda | Línea o bloque | Explicación para la defensa |
|---:|---|---|
| 27 | `es_desarrollo = ...dt.year < ANIO_INICIO_PRUEBA_PROPUESTO` | Divide por **mes de resultado**. `.loc[es_desarrollo]` toma desarrollo y `.loc[~es_desarrollo]` toma el complemento. Una predicción al cierre de diciembre de 2012 corresponde a enero de 2013 y entra en prueba. `isdisjoint` comprueba que los índices de ambos grupos sean distintos. |
| 27 | `i_train`, `i_valid` y `bloques_temporales.append(...)` | Construye índices para años pasados y para el año que se valida. Verifica que los resultados de entrenamiento ya eran observables al primer corte de validación. |
| 29 | `crear_pipeline(clasificador, escalar)` | Encadena preparación y clasificador. El `SimpleImputer` numérico aprende la mediana. Para país aprende la moda y `OneHotEncoder` crea indicadores por categoría. `handle_unknown="ignore"` permite transformar un país nuevo dejando sus indicadores conocidos en cero. |
| 29 | `StandardScaler`, `ColumnTransformer`, `remainder="drop"` | El escalador centra las numéricas y las divide por su desviación para la logística regularizada. El árbol divide por umbrales sobre cada variable y trabaja en sus unidades originales. `ColumnTransformer` aplica cada tratamiento a sus columnas y descarta las demás. |
| 29 | `LogisticRegression`, `DecisionTreeClassifier`, `DummyClassifier(strategy="prior")` | La logística transforma una suma ponderada de variables en una probabilidad. El árbol separa casos mediante reglas y estima la probabilidad en la hoja alcanzada. La referencia asigna a todos la frecuencia de recompra aprendida en entrenamiento, que queda por debajo de 0,50. |
| 31 | `ParameterGrid`, `clone`, `set_params(**parametros)` y `.fit(...)` | Enumera configuraciones. `**` pasa los pares del diccionario como parámetros. `clone` crea una instancia nueva sin parámetros aprendidos. Cada ajuste aprende solo con sus filas de entrenamiento y predice sobre las filas del año siguiente. |
| 31 | `escalador.n_samples_seen_`, `escalador.mean_` | Comprueba que la cantidad de filas y las medias aprendidas por el escalador coinciden con las del entrenamiento de ese bloque. Es una comprobación concreta contra la fuga de información. |
| 32 | `umbrales_candidatos`, `metricas_de_validacion`, `sort_values` | Reutiliza las probabilidades guardadas para probar nueve puntos de corte. Ordena por familia, mayor F1 conjunto, mayor precisión, menor distancia a 0,5, orden del candidato y menor umbral. `drop_duplicates("Familia")` conserva la primera configuración de cada familia. |
| 34 | `axvspan`, `plot` y `axvline` | La primera figura sitúa los años de entrenamiento, validación y prueba. La segunda muestra el F1 de validación según el umbral para la configuración elegida de cada algoritmo. |
| 36 | `modelos_ajustados` y `modelos_validacion` | Ajusta cada modelo elegido sobre todo desarrollo para predecir 2013. Guarda también los ajustes por año para la importancia por permutación. Comprueba medianas, medias, categorías y la transformación de un caso de control con país nuevo y un faltante. |
| 38 y 40 | `np.where`, `to_csv`, `json.dumps` y `print` | Escribe la asignación desarrollo/prueba, las configuraciones y las métricas. El protocolo JSON conserva semilla, fechas, versiones, variables, parámetros y umbrales. La celda 40 muestra qué recibe Miguel al continuar en el mismo kernel. |

### 3.2 Qué significa «ajustar hiperparámetros» en este proyecto

- **Logística.** Se prueban cuatro valores de `modelo__C` y dos opciones de pesos de clase. `modelo__` dirige el parámetro al paso llamado `modelo` del pipeline. Un `C` menor aplica regularización más fuerte y limita la magnitud de los coeficientes. La opción elegida fue **C = 1, sin pesos y umbral 0,10**.
- **Árbol.** Se prueban tres profundidades máximas, dos mínimos de casos por hoja y dos opciones de pesos de clase. Limitar la profundidad reduce el número de divisiones consecutivas. Exigir suficientes casos por hoja evita reglas sostenidas por muy pocos ejemplos. El elegido tuvo **profundidad 2, mínimo 10 por hoja, sin pesos y umbral 0,50**.
- **Número de comparaciones.** Hubo 8 + 12 = 20 configuraciones. Tres bloques implican **60 ajustes de búsqueda** para esas familias. Aplicar nueve umbrales a las predicciones de cada configuración produce **180 combinaciones** en la tabla. Cambiar un umbral solo requiere volver a comparar las puntuaciones guardadas.
- **Desbalance.** La opción `balanced` da más peso durante el ajuste a la clase menos frecuente usando los datos de entrenamiento. El corte cronológico mantiene el orden de los meses. La bitácora registra que el profesor aceptó esa justificación para el requisito de partición.

**Pregunta del profesor.** «¿Por qué el árbol tuvo F1 de 0,5484 en validación y después cero en prueba?» La validación reúne predicciones de modelos entrenados con ventanas anteriores. Allí encontró 17 de 22 recompras con 23 falsas alarmas. En 2013 se aplicó el árbol reentrenado con todo el desarrollo a otro período. Todas sus puntuaciones quedaron por debajo de 0,50. En logística, el F1 conjunto de validación fue 0,3048 y el de prueba 0,40. Las configuraciones se eligieron con validación, de modo que esos dos bloques responden a preguntas distintas.

**Otra pregunta.** «¿Qué hicieron con 2012 si no hubo positivos?» El año se conservó en la validación conjunta porque sus falsas alarmas importan. La celda 32 comprueba si hay dos clases reales antes de calcular el AUC anual. En 2012 lo deja indefinido. Los 249 casos juntos sí contienen ambas clases. [Resumen de validación](resultados/tablas/fase2_resumen_validacion.csv) · [Protocolo de modelado](resultados/tablas/fase2_protocolo.json)

<a id="repaso"></a>

## 4. Fase III otra vez · Tu explicación en un minuto

> «Recibí dos modelos entrenados y una referencia. Los probé con los mismos 80 casos de 2013. En siete casos se observó una recompra. La logística marcó 23 casos. Seis de esos casos sí recompraron y 17 fueron falsas alarmas. Eso me dio 86 % de recall y 26 % de precisión. El árbol ordenó mejor los casos, pero con el umbral que habíamos fijado antes de la prueba emitió cero alertas. Elegí la logística porque obtuvo el mejor F1 para detectar recompras con esa regla. Si la junta prefiere revisar un cupo fijo, vale la pena probar el árbol en otro período. Para el modelo elegido, el gasto reciente fue la variable de mayor importancia media en los dos años de validación analizados».

**Si te quedas en blanco**, escribe `80 → 7 → 23 → 6` en una hoja. Léelo como «80 casos, siete recompras reales, 23 alertas, seis aciertos entre esas alertas». De ahí recuperas precisión (6/23), recall (6/7), falsas alarmas (23 − 6) y recompras perdidas (7 − 6). Después puedes explicar las métricas con tus propias palabras.

<a id="fase4"></a>

## 5. Fase IV · Qué podría decidir la junta con estos resultados

**Estado de la entrega.** El notebook revisado llega hasta la importancia de variables al cierre de la Fase III. La bitácora asigna a Cristopher la presentación ejecutiva y propone tres líneas de trabajo. Los ejemplos siguientes te preparan para defender **decisiones propuestas**. El impacto económico y el efecto de contactar compradores todavía tendrían que medirse. [Propuestas del equipo](agentes.md#parte-4--decisiones-de-negocio-y-defensa)

| Decisión que podrías defender | Evidencia de la Fase III | Cómo comprobar si funcionó |
|---|---|---|
| Que el equipo comercial pruebe una comunicación de novedades entre compradores priorizados por la logística. | Entre las 23 alertas hubo 6 recompras (26,1 %). En la cohorte completa hubo 7 de 80 (8,75 %). La lista concentra compradores que regresaron. | Dentro de un piloto, asignar al azar una parte a recibir el contacto y otra al control. Comparar la proporción que vuelve en ambos grupos y registrar el costo por contacto. |
| Que operaciones defina cuántos casos puede atender al mes antes de ampliar el seguimiento. | El umbral 0,10 habría generado 23 revisiones en el año, 17 de ellas falsas alarmas. Con el cupo anual exploratorio de 23, el árbol recuperó una recompra más. | Fijar capacidad mensual y evaluar esa regla en meses posteriores. Registrar cuántos se revisan, cuántos recompran y cuánto trabajo requiere cada revisión. |
| Que la junta revise periódicamente si conviene mantener la priorización automática. | De enero a mayo de 2013, las cinco alertas fueron falsas. El gasto en 90 días fue la variable de mayor importancia media en validación. | Comprobar que el gasto llegue completo y a tiempo. Llevar un registro mensual de precisión, recall y falsas alarmas junto al número de positivos. Revisar el piloto si la calidad de los datos o el desempeño se deterioran. |

**Pregunta comercial difícil.** «Si detectaron seis recompras, ¿cuánto dinero ganó la empresa gracias al modelo?» Fueron seis recompras históricas que el modelo habría señalado. Para estimar ganancia adicional se necesita conocer el margen por compra, el costo de contactar y cuánto cambió la tasa de recompra por el contacto. El grupo de control permite estimar ese último dato. Chinook es un conjunto académico de ventas generadas y 2013 aporta solo siete casos positivos.

**Qué pide el profesor.** El enunciado asigna 10 % a EDA y preparación, 30 % a modelado, 20 % a evaluación y selección, 10 % a impacto y recomendaciones, y 30 % a la defensa. La presentación ejecutiva debe ajustarse al límite indicado de 12 a 15 láminas. Hay **20 minutos de exposición grupal y 5 de preguntas técnicas individuales**. Todos deben poder explicar el código y las decisiones de las cuatro fases. [Enunciado y rúbrica, páginas 2 a 5](Proyecto%20%23%203%20Minera%20de%20Datos.pdf)

<a id="practica"></a>

## 6. Práctica oral y seguimiento para Miguel

### Simulacro con el notebook abierto

Tapa la columna derecha. Responde en voz alta y señala la línea en el notebook. Para una respuesta completa di **qué dato entra, qué operación se hace y qué consecuencia tiene**. Las preguntas son posibles preguntas de práctica elaboradas a partir del proyecto.

| Si el profesor señala esta línea y pregunta… | Respuesta que puedes comprobar |
|---|---|
| **1.** `[:, indice_recompra]`, celda 42. ¿Qué sacas de allí? | Una probabilidad de recompra por caso. Tomo todas las filas y la columna que `classes_` identifica como clase 1. |
| **2.** `>= umbral`, celda 32. ¿Qué sale para 0,10 exactos en logística? ¿Y para el cliente 6? | Con 0,10 sale 1 por la igualdad. El cliente 6 tenía 0,0716 y obtuvo 0. Como volvió en noviembre, fue falso negativo. |
| **3.** `.ravel()`, celda 32. ¿Cuál de los cuatro valores representa trabajo comercial innecesario si se revisa cada alerta? | El segundo, FP = 17 para la logística. El orden completo es VN, FP, FN, VP. El costo monetario de cada revisión habría que medirlo. |
| **4.** `roc_auc_score(real, bloque["Puntuacion"])`, celda 32. ¿Por qué usas esa columna? | Contiene el orden de las probabilidades. Convertirlas primero en 0 o 1 descartaría diferencias entre clientes por encima o por debajo del mismo umbral. |
| **5.** `zero_division=0`, celda 32. ¿Por qué aparece precisión cero para el árbol? | No hubo ninguna alerta. La fracción de aciertos entre alertas tiene denominador cero y el código reporta 0 por convención. |
| **6.** `groupby("MesResultado")`, celda 46. ¿La recompra perdida del cliente 6 aparece en octubre o noviembre? | En noviembre. Octubre fue el corte en que se emitió la predicción. Noviembre fue el mes en que se observó la recompra. |
| **7.** `head(cupo)`, celda 53. ¿Cómo entran clientes que el árbol había clasificado como 0? | Aquí eliges los 23 mejor puntuados. Una puntuación puede quedar entre las 23 mayores aunque esté por debajo de 0,50. |
| **8.** `scoring=f1_recompra_con_umbral`, celda 56. ¿Qué regla mantienes al permutar? | Mantengo el umbral 0,10 y mido el F1 positivo en cada repetición. Solo cambio la asignación de los valores de una variable a los casos. |
| **9.** `mean(axis=1)`, celda 58. ¿Qué dos cantidades promedias? | Para una variable, la caída de F1 al permutarla en 2010 y en 2011. Cada caída anual ya resume 30 repeticiones. |
| **10.** `how="left"`, celda 10. ¿Qué perderías con una unión interna en este cruce? | Se perderían los compradores del mes de corte ausentes en el mes siguiente. Necesitamos esas filas para representar la clase 0. |
| **11.** `clone(...).fit(...)`, celda 31. ¿Qué garantiza ese ajuste? | Cada combinación y bloque usa una instancia nueva que aprende con el pasado de ese bloque. Después se puntúa el año siguiente. |
| **12.** `modelos_validacion[familia_importancia][anio]`, celda 56. ¿Por qué eliges esa versión del modelo? | Para medir la importancia sobre un año que esa versión no usó para entrenarse. El modelo final entrenado hasta 2012 ya habría visto los casos de 2010 y 2011. |

### Ensayo de cinco minutos para tu parte

| Tiempo | Qué mostrar | Qué debes ser capaz de decir |
|---|---|---|
| 0:00–0:40 | La tabla comparativa | Quiénes son los 80 casos, qué significa recompra y cuándo se fijaron los umbrales. |
| 0:40–2:00 | La matriz de la logística | De dónde salen las 23 alertas, la precisión, el recall y el F1. Cuenta el caso del cliente 6. |
| 2:00–3:15 | Las curvas ROC | Por qué el árbol ordenó mejor y aun así emitió cero alertas. Explica qué cambia al fijar un cupo. |
| 3:15–4:20 | La importancia por permutación | Qué se desordena, qué permanece fijo y por qué el gasto en 90 días encabeza la tabla. |
| 4:20–5:00 | La decisión y su límite | Qué capacidad de revisión exigiría la logística y por qué otro período ayudaría a confirmar el resultado. |

### Registro de aprendizaje para las próximas sesiones

**Preferencia expresada por Miguel.** Quiere empezar por su Fase III, entender el código por bloques con ejemplos y ensayar preguntas que el profesor pueda hacer señalando una línea. **Las dificultades concretas quedan por identificar durante la práctica.** Usa la tabla para registrar únicamente qué pasó al intentar responder. Puedes usar los estados *por practicar*, *con ayuda* y *lo explico solo*.

| Tema | Primera comprobación | Estado inicial | Qué me costó y qué ejemplo me ayudó |
|---|---|---|---|
| Puntuación → umbral → clase | Seguir al cliente 6 sin mirar su etiqueta al principio. | Por practicar | |
| Precisión, recall y falsos positivos | Elegir entre los denominadores 23, 7 y 73 según la pregunta. | Por practicar | |
| Árbol frente a logística | Explicar el AUC de 0,8973 y las cero alertas en dos frases. | Por practicar | |
| Importancia por permutación | Distinguir las 30 repeticiones por año del promedio de dos años. | Por practicar | |
| Etiqueta y corte temporal | Dibujar cómo enero se convierte en una fila con resultado de febrero. | Por practicar | |
| Validación frente a prueba | Indicar en qué celda se ajusta un umbral y en cuál se aplica. | Por practicar | |
| Interpretación de negocio | Distinguir recompra observada y efecto comercial de un contacto. | Por practicar | |

**Instrucción para retomar la tutoría.** Abre esta guía y el notebook. Empieza por el primer tema de Fase III marcado *con ayuda* o *por practicar*. Haz una sola pregunta, deja que Miguel responda y usa una fila real si se atasca. Pídele repetir la explicación con un segundo ejemplo. Anota el punto exacto de dificultad y el último ejercicio resuelto antes de pasar a otro tema.

Puedes retomar la práctica con este mensaje. **«Lee GUIA_DE_ESTUDIO.md y hazme la pregunta 1 del simulacro. Déjame responder antes de explicarla y actualiza mi registro con lo que me costó».**
