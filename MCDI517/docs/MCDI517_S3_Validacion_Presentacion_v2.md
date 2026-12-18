# Validación 2 de la presentación S3 (MCDI517): puntuación según rúbrica

- **Archivo revisado:** `MCDI517/entregas/MCDI517_S3_Presentacion_Apoyo.pptx` (7 diapositivas con notas; versión guardada el 18-12-2026 17:54).
- **Rúbrica:** `MCDI517/rubricas/f2_s02_instructivo_sumativa3_act.pdf` (C.1 a C.5; 51 puntos).
- **Fuentes de cifras:** informe S2, reporte ejecutivo y notebook S2 del Grupo 5.
- **Alcance:** se valida el material de apoyo (diapositivas y notas), no el video. La puntuación es una **estimación** para anticipar la evaluación, no una calificación.

## 1. Puntuación estimada

| Criterio | Máx. | Puntaje estimado | Nivel | Rango posible |
|---|---|---|---|---|
| C.1 Recomendación sobre el uso de las predicciones | 12 | **12** | Excelente | 12 |
| C.2 Modelo que sustenta la recomendación | 12 | **12** | Excelente | 12 |
| C.3 Supuestos, limitaciones y riesgos éticos | 12 | **12** | Excelente | 8–12 |
| C.4 Respuesta a la contingencia | 12 | **12** | Excelente | 12 |
| C.5 Organización y comunicación oral | 3 | **2** | Bueno | 2–3 |
| **Total** | **51** | **50** | | **46–51** |

Los puntajes consideran el contenido de diapositivas y notas. Los rangos reflejan lo que dependerá de cómo se exponga en el video.

## 2. Evidencia por criterio

| Criterio | Evidencia (literal) | Qué define el nivel |
|---|---|---|
| **C.1** (12) | Diap. 2: «Cuántas camas comprometer… reprogramar ingresos electivos»; 293.337 egresos; «2 de 100 pacientes usan 21 de cada 100 días-cama». Diap. 3: «Planificar las camas con la tabla por diagnóstico (reservar el percentil 70…) y calculen el modelo en paralelo durante un año… nunca para negar o postergar un ingreso», con tabla de evidencia. | Recomendación argumentada, vinculada al problema (diap. 2), a los datos y al desempeño del modelo (diap. 3 y 4). |
| **C.2** (12) | Diap. 4: Gradient Boosting p67, MAE 4,18 frente a 4,32 y 4,46; sesgo −0,03; R² 0,11. Diap. 5: «sobrestima estadas cortas y subestima las largas»; «Error menos grave: sobrestimar. Reservar de más deja camas ociosas… Subestimar deja pacientes sin cama y altas tardías». | Justifica con métricas, explica los errores, compara sus consecuencias e indica el menos grave. |
| **C.3** (12; rango 8–12) | Diap. 6: tres supuestos, tres limitaciones y tres riesgos éticos del proyecto (90 años y más +0,82; etnia 4,85 vs. 4,17; extranjeros 4,68 vs. 4,18; previsión y territorio). Notas: «limitaciones que acotan hasta dónde llega la recomendación… todavía no sirve para cifras por establecimiento»; «Por todo eso, la recomendación se limita a planificar capacidad agregada, con revisión caso a caso… y sin usar la previsión ni el territorio para decidir el acceso». | Las limitaciones y los riesgos quedan vinculados al alcance. Los supuestos no tienen un efecto explícito sobre la recomendación; si se omite al exponer, el evaluador podría ubicarlo en Bueno (8). |
| **C.4** (12) | Diap. 7: «Mantengo la tabla como base… Bajo el percentil de la tabla de 70 a 67–68»; reserva de más de 0,29 días y 121 camas; subestimación de 15,2 % a 16,5 %; «mido el ensayo con el costo ponderado». Notas: «modificaría mi recomendación, pero solo en parte». | Decide y fundamenta en el efecto sobre los errores del modelo y en las consecuencias para la decisión. |
| **C.5** (3; rango 2–3) | Notas de la diap. 1: «Voy a partir con el problema y mi recomendación, después el modelo que la respalda, sus límites y riesgos, y al final qué haría si cambia el costo de los errores». Se explican en las notas día-cama, percentil 70, árboles de decisión, sesgo, R² y costo ponderado. | Las cuatro secciones son identificables por el anuncio oral y por los títulos, pero ya no hay marcas de sección en las diapositivas, y términos como «MAE», «p70» y «percentil 67» aparecen en pantalla sin definirse. |

## 3. Aspectos formales

| Requisito | Estado | Comentario |
|---|---|---|
| Duración de 8 a 10 minutos | En el límite | Las notas suman 1.157 palabras: 8,0 min a 145 palabras/min, 8,6 a 135 y 9,6 a 120. Si habla rápido queda bajo 8 minutos. |
| Cuatro secciones | Parcial | Sin marcas en pantalla; depende de anunciarlas en voz alta (ver P1-1). |
| Apoyarse en visualizaciones o notas, sin leer un guion completo | Atención | Las notas están en prosa completa; úselas como apoyo. |
| Rostro visible y voz propia | No verificable | Depende de la grabación. |
| Nombre del archivo `MCDI517_S3_ApellidoNombre` | Pendiente | Nombrar el archivo del video. |
| Declaración de uso de IA en el comentario de la entrega | Pendiente | Debe describir el uso real: herramienta, finalidad y material. |
| Plazo de entrega | No verificable | La fecha exacta se publica en Canvas. |

## 4. Cifras contrastadas con el informe y el notebook

Sin discrepancias. Verificadas: 293.337 egresos; estada media 6,2 días (2024) y 6,5 (2023); MAE 4,18, 4,32, 4,46 y 4,46; 3,0 % de mejora a igual sesgo frente al umbral de 5 %; −0,4 % y +4,7 % (+121 camas); 3,5 % frente a 6,1 % de error de reparto; 1 grupo frente a 5 fuera del margen; error por tramo de estada (+2,0; +3,5; +2,0; −1,7; −10,7; −47,9); 15,2 % y 13,5 % de subestimación en más de 2 días; error medio 2024 de la tabla +0,29; percentil 67 y 70 en validación 2023 (−0,502 y −0,083; 16,5 % y 15,2 %); MAE sin límite 3,75 y −28,6 % de días-cama sin prever.

## 5. Cambios frente a la validación anterior

| Hallazgo anterior | Estado ahora |
|---|---|
| P1-2: instrucción «Para cada punto, explique cómo acota…» en la diap. 6 | **Resuelto**: ya no aparece. Sigue sin mostrarse en pantalla cómo cada elemento acota el alcance. |
| P1-3: cuatro errores de redacción en las notas | **Resuelto en tres**: «El modelo elegido es…», oración separada y «sube». Queda «diagnostico» sin tilde (diap. 4). |
| P1-1: marcas de sección faltantes | **Empeoró**: ya no hay marcas en ninguna diapositiva (antes quedaban en las diap. 4 y 6). |
| P2-1: duración en el límite | Sin cambio: 1.157 palabras, 8,0 min a 145 palabras/min. |
| P2-3: persona gramatical en la recomendación | Sin cambio: «Planificar… y calculen… Usen…». |

## 6. Hallazgos pendientes

### P1. Afectan el puntaje

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P1-1 | No hay marcas de sección en las diapositivas. C.5 exige organizar la presentación en las cuatro secciones y bajar de 3 a 2 o 1 puntos si no se identifican. | Diap. 2 a 7 | Restaurar «Sección 1» (diap. 2 y 3), «Sección 2» (diap. 4 y 5), «Sección 3» (diap. 6) y «Sección 4» (diap. 7), o anunciar cada sección en voz alta. |
| P1-2 | Los supuestos no se vinculan con el alcance de la recomendación, ni en pantalla ni en las notas (la frase sobre recalibrar si un supuesto deja de cumplirse fue retirada). Es la diferencia entre 12 y 8 puntos en C.3. | Diap. 6 | Agregar una frase, por ejemplo: «Si el patrón de 2023 deja de servir, la tabla y el modelo se recalibran antes de volver a usarse». |

### P2. Precisión y claridad

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P2-1 | Duración en el límite inferior (8,0 min a 145 palabras/min). | Notas | Cronometrar un ensayo; si queda bajo 8:15, ampliar la diap. 5 o 6 con un ejemplo concreto. |
| P2-2 | Términos sin definir en pantalla: «MAE» (diap. 3 y 7), «p70» y «percentil 67». | Diap. 3, 4, 7 | Cambiar «MAE» por «error por paciente (días)» y decir qué significa el percentil. |
| P2-3 | La recomendación mezcla persona gramatical. | Diap. 3 | Unificar: «Planifiquen las camas… y calculen el modelo…». |
| P2-4 | El efecto del percentil 67–68 en 2024 no está calculado. Las notas lo declaran como estimación, pero la diap. 7 no. El percentil 67 quedó fuera de la banda de ±0,5 días en validación (−0,502). | Diap. 7 | Calcularlo en el notebook, o agregar «estimado» en la diapositiva. |
| P2-5 | La portada no menciona el rol de consultor/a ni la gestión de camas como destinataria. | Diap. 1 | Decirlo en voz alta al comenzar. |

### P3. Ajustes menores

- Ortografía: «diagnostico» → «diagnóstico» (notas de la diap. 4).
- Diap. 7: «Datos para fundamentar su respuesta» está dirigido al estudiante; usar «Datos que sustentan la decisión».
- «121 camas» es un exceso neto; la diap. 3 y la diap. 5 no lo indican (las notas sí).

## 7. Pendientes que solo el autor puede confirmar

- Grabación con rostro y voz propios, y duración real entre 8 y 10 minutos.
- Declaración de uso de IA en el comentario de la entrega, con la herramienta, la finalidad y el material efectivamente usados.
- Fecha de entrega en Canvas.
