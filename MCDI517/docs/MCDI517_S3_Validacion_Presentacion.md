# Validación de la presentación S3 (MCDI517) contra la rúbrica

- **Archivo revisado:** `MCDI517/entregas/MCDI517_S3_Presentacion_Apoyo.pptx` (7 diapositivas con notas del orador, versión guardada el 18-12-2026 17:43).
- **Rúbrica:** `MCDI517/rubricas/f2_s02_instructivo_sumativa3_act.pdf` (instructivo actualizado).
- **Fuentes de cifras:** informe S2, reporte ejecutivo y notebook S2 del Grupo 5.
- **Alcance:** se valida el material de apoyo (diapositivas y notas), no el video. Los niveles son **estimaciones**, no una calificación.
- **Método:** lectura del texto, las tablas, los gráficos y las notas de cada diapositiva; render en PowerPoint; conteo de palabras de las notas; contraste de cifras con el informe y el notebook.

## 1. Resumen

El contenido cubre las cuatro secciones pedidas y **las cifras son coherentes con el informe y el notebook** (sin discrepancias). Puntaje estimado: **45 a 51 de 51**.

Respecto de la versión que preparé, el archivo trae cambios hechos después (portada con nombre, notas reescritas, marcas de sección retiradas en cuatro diapositivas). Esos cambios generan los hallazgos más relevantes:

1. Solo las diapositivas 4 y 6 muestran una marca de sección; faltan las secciones 1 y 4 (afecta C.5).
2. La diapositiva 6 conserva una instrucción para el estudiante y no muestra cómo cada elemento acota la recomendación (afecta C.3).
3. Las notas tienen cuatro errores de redacción introducidos en la edición, uno de ellos cambia el sentido de una oración (diapositiva 4).
4. El texto de las notas queda en 1.159 palabras: **8,0 minutos a 145 palabras/min**, justo en el límite inferior del rango pedido.

## 2. Cumplimiento por criterio

| Criterio | Pts. | Nivel estimado | Evidencia | Brecha para el máximo |
|---|---|---|---|---|
| C.1 Recomendación sobre el uso de las predicciones | 12 | Excelente (12) | Diap. 2: problema y decisión (camas, 293.337 egresos, 21 % de los días-cama en estadas > 30 días). Diap. 3: «Planificar las camas con la tabla por diagnóstico… calculen el modelo en paralelo durante un año… nunca para negar o postergar un ingreso», con tabla modelo vs. tabla. | Ninguna de fondo. Unificar la persona gramatical del texto (P2-3). |
| C.2 Modelo que sustenta la recomendación | 12 | Excelente (12) | Diap. 4: Gradient Boosting p67, MAE 4,18 vs. 4,32 y 4,46; sesgo −0,03; R² 0,11. Diap. 5: sobrestima estadas cortas y subestima las largas; «Error menos grave: sobrestimar» con consecuencias de ambos errores. | Corregir la oración rota en las notas de la diap. 4 (P1-3). |
| C.3 Supuestos, limitaciones y riesgos éticos | 12 | Bueno (8) a Excelente (12) | Diap. 6: tres supuestos, tres limitaciones y tres riesgos referidos a este proyecto (90 años y más +0,82; etnia 4,85 vs. 4,17; extranjeros 4,68 vs. 4,18; previsión y territorio). | La diapositiva no explica cómo cada elemento condiciona el alcance (solo lo hace una frase final de las notas) y conserva la instrucción «Para cada punto, explique cómo acota…» (P1-2). |
| C.4 Respuesta a la contingencia | 12 | Excelente (12) | Diap. 7: «Mantengo la tabla como base… Bajo el percentil de la tabla de 70 a 67–68…»; efecto en los errores (reserva de más 0,29 días y 121 camas; subestimación de 15,2 % a 16,5 % en 2023) y consecuencias para la decisión; el ensayo se mide con costo ponderado. | El efecto en 2024 del percentil 67–68 es una estimación (P2-4). |
| C.5 Organización y comunicación oral | 3 | Insuficiente (1) a Excelente (3) | Marca «Sección 2» (diap. 4) y «Sección 3» (diap. 6). Las diap. 2, 3, 5 y 7 no tienen marca. Las notas de la diap. 1 anuncian el orden en voz alta. | Restaurar las marcas de sección (P1-1). Explicar el rol de consultor/a (P2-2). |

**Total estimado: 45 a 51 puntos de 51.**

## 3. Aspectos formales del instructivo

| Requisito | Estado | Comentario |
|---|---|---|
| Video de 8 a 10 minutos | En el límite | Notas: 1.159 palabras → 8,0 min a 145 palabras/min, 8,6 a 135 y 9,7 a 120. Si habla rápido queda bajo 8 minutos (se evaluaría lo presentado). Ver P2-1. |
| Cuatro secciones identificables | Parcial | Ver P1-1. |
| Apoyarse en visualizaciones o notas, sin leer un guion completo | Atención | Las notas están en prosa completa; usarlas como apoyo y no leerlas. |
| Rostro visible y voz propia | No verificable | Depende de la grabación. |
| Nombre del archivo `MCDI517_S3_ApellidoNombre` | Pendiente | La portada ya trae nombre; falta nombrar el archivo de video. |
| Declaración de uso de IA en el comentario de la entrega | Pendiente | Debe describir con exactitud el uso real (herramienta, finalidad y material). Hay un borrador en `MCDI517_S3_Guion.docx`. |
| Autoría de la recomendación y de la contingencia | Atención | Las notas muestran edición propia; mantener la declaración alineada con ello. |
| Plazo de entrega | No verificable | La fecha exacta se publica en Canvas. |

## 4. Cifras contrastadas con el informe y el notebook

Sin discrepancias.

| Dato en la presentación | Fuente |
|---|---|
| 293.337 egresos; estada media 6,2 días (2024) y 6,5 (2023); 2 de 100 pacientes con 21 % de los días-cama | Informe S2, notebook S2 |
| MAE 2024: modelo 4,18; Random Forest 4,32; Ridge 4,46; tabla p70 4,46 | Informe S2, Tabla 3 |
| A igual sesgo: 4,32 de la tabla, mejora de 3,0 %; umbral 5 % | Informe S2, Tabla 4 |
| Días-cama 2024: −0,4 % (modelo) y +4,7 % (+121 camas, tabla) | Informe S2, Tabla 7 |
| Error de reparto entre regiones 3,5 % vs. 6,1 %; grupos fuera de ±0,5 días: 1 vs. 5 | Informe S2, secciones 2.8 y Anexo D |
| Error medio por tramo de estada: +2,0; +3,5; +2,0; −1,7; −10,7; −47,9 | Notebook S2, error por tramo |
| Subestima en más de 2 días: 15,2 % (modelo) y 13,5 % (tabla) | Informe S2, Tabla 3 |
| Percentil 67 vs. 70 en validación 2023: error medio −0,502 vs. −0,083; subestimación de más de 2 días 16,5 % vs. 15,2 % | Notebook S2, reglas simples |
| Error medio 2024 de la tabla p70: +0,29; MAE sin límite de sesgo: 3,75; −28,6 % de días-cama sin prever | Informe S2, Tablas 3 y 7 |

## 5. Hallazgos priorizados

### P1. Afectan directamente el puntaje

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P1-1 | Solo las diapositivas 4 («Sección 2») y 6 («Sección 3») tienen marca de sección. Faltan las secciones 1 (diap. 2 y 3) y 4 (diap. 7), y la 5 no la indica. C.5 exige organizar la presentación en las cuatro secciones. | Diap. 2, 3, 5, 7 | Restaurar las marcas «Sección 1», «Sección 2» y «Sección 4» en esas diapositivas, o nombrar las secciones en voz alta al comenzar cada una. |
| P1-2 | La diapositiva 6 conserva la instrucción «Para cada punto, explique cómo acota el alcance de su recomendación» (se vería en el video) y no muestra cómo cada supuesto, limitación o riesgo condiciona la recomendación. | Diap. 6 | Reemplazar la nota por una línea de alcance en cada columna, por ejemplo: sin gravedad clínica → solo capacidad agregada; región de residencia → sin cifras por establecimiento; sesgo en 90 años y más → revisión caso a caso. |
| P1-3 | Cuatro errores de redacción en las notas, uno con efecto en el sentido: (1) diap. 4: «El modelo que elegido es» (debe ser «El modelo elegido es»); (2) diap. 4: «2024 no se usó para elegir entre los modelos cuyo error promedio…» une dos oraciones y cambia el sentido (debe separarse: «2024 no se usó para elegir. Entre los modelos cuyo error promedio…»); (3) diap. 4: «tabla de diagnostico» (falta la tilde); (4) diap. 7: «el sube de 15,2 %» (sobra «el»). | Notas diap. 4 y 7 | Corregir antes de grabar. |

### P2. Precisión y claridad

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P2-1 | La duración queda en el límite inferior: 1.159 palabras, 8,0 min a 145 palabras/min. La edición retiró contenido (por ejemplo, la definición de «error por paciente» y el cierre de la diap. 5). | Notas | Cronometrar un ensayo. Si queda bajo 8:15, ampliar la diap. 5 o 6 con un ejemplo concreto. |
| P2-2 | La portada ya no indica el rol de consultor/a de datos ni a la gestión de camas como destinataria (queda «Servicios de Salud y MINSAL»). | Diap. 1 | Decirlo en voz alta al inicio, o restaurar «Para quienes deciden: gestión de camas, Servicios de Salud y MINSAL». |
| P2-3 | La recomendación de la diapositiva mezcla persona gramatical: «Planificar… y calculen… Usen…». | Diap. 3 | Unificar: «Planifiquen las camas con la tabla… y calculen el modelo en paralelo…». |
| P2-4 | El efecto del percentil 67–68 en 2024 no está calculado; las notas lo declaran como estimación, pero el texto de la diapositiva 7 no. El percentil 67 quedó fuera de la banda de ±0,5 días en validación (−0,502). | Diap. 7 | Calcular el error medio y la subestimación de los percentiles 67 y 68 en 2024 con el notebook, o agregar «estimado» en la diapositiva. |
| P2-5 | Términos técnicos sin definición en la diapositiva: «MAE» (diap. 3), «sesgo» (diap. 3 y 4). Las notas los explican, pero la audiencia de gestión de camas verá solo la diapositiva. | Diap. 3, 4 | Cambiar el rótulo a «Error por paciente (días)» y definir sesgo en una frase. |

### P3. Ajustes menores

- Diap. 7: «Datos para fundamentar su respuesta» y la cita «el tipo de error que usted identificó…» están redactados para el estudiante; usar rótulos dirigidos a la audiencia, por ejemplo «Datos que sustentan la decisión».
- «121 camas» es un exceso neto (la sobrestimación en estadas cortas se compensa con la subestimación en las largas). Las notas ya lo dicen; las diapositivas 3 y 5 no.
- Nombrar el video `MCDI517_S3_ApellidoNombre`.

## 6. Cambios detectados respecto de la versión preparada

| Elemento | Estado actual |
|---|---|
| Portada | Agrega el nombre; retira el círculo «6,2 días» y su leyenda; el subtítulo pasa a «Presentación Individual / Servicios de Salud y MINSAL». |
| Marcas de sección | Retiradas en diap. 2, 3, 5 y 7. |
| Notas del orador | Reescritas con redacción propia (sin el encabezado «GUION»); retiran la definición de «error por paciente» y el recordatorio de capacidad de reserva en la diap. 5, y la frase de recalibración al final de la diap. 6. |
| Cifras de tablas y gráficos | Sin cambios; verificadas. |

## 7. Pendientes que solo el autor puede confirmar

- Grabación con rostro y voz propios durante toda la presentación, y duración real entre 8 y 10 minutos.
- Declaración de uso de IA en el comentario de la entrega, con la herramienta, la finalidad y el material efectivamente usados.
- Fecha de entrega en Canvas.
