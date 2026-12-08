# Validación del notebook contra la rúbrica · MCDI517 Sumativa 1

**Notebook revisado:** `MCDI517/notebooks/MCDI517_S1_Grupo5.ipynb` (revisado en el commit `9e7b7d4`, cuando se llamaba `MCDI517_S1_GrupoX.ipynb`)
**Rúbrica:** `MCDI517/rubricas/f1_s01_instructivo_sumativa1.pdf` (Fase 1, criterios C.1–C.12)
**Fecha de revisión:** 07-12-2026

> Los niveles de esta revisión son **estimaciones** para orientar al grupo. No son una calificación. Cada nivel se apoya en evidencia citada del notebook o de sus salidas; donde no hay evidencia se indica «sin evidencia».

---

## Revisión 3 — 08-12-2026 (descarga automática de los datos)

**Run All en carpeta vacía: APROBADO.** Se copió **solo** `MCDI517_S1_Grupo5.ipynb` a una carpeta nueva y se ejecutó con kernel nuevo. La primera celda descargó el ZIP oficial del DEIS (unos 8 MB), extrajo `EGRESOS_2023.csv` y el diccionario (los dos son idénticos byte a byte a las copias locales, verificado con SHA-256), y el notebook terminó con 0 errores y en orden. Los resultados son idénticos a la revisión 2; solo cambian los tiempos de entrenamiento.

| Punto | Estado | Cambio |
|---|---|---|
| P1-4 Reproducibilidad sin intervención manual | ✅ | Si faltan los datos, se descargan desde `https://repositoriodeis.minsal.cl/DatosAbiertos/EGRESOS/EGRESOS_2023.zip`. La entrega ya no depende de subir el CSV de 278 MB; basta con conexión a internet. |
| Referencia DEIS | ✅ | URL exacta del conjunto de datos. |
| Formato | ✅ | Saltos de línea en la portada, nivel del título de la declaración de IA y una referencia a «la celda siguiente». |
| Coherencia | ✅ | La descripción del `DummyClassifier` ahora coincide con el código (solo la estrategia estratificada). |
| Decisiones del grupo | ◐ | Hay una celda [BORRADOR] con recomendaciones para 8 decisiones. Las 7 primeras coinciden con los valores actuales del código; la 8 (descarga) quedó aplicada. La justificación sigue siendo del grupo. |

---

## Revisión 2 — 08-12-2026 (autocontención, coherencia y referencias)

**Run All:** APROBADO. El notebook se volvió a ejecutar completo con kernel nuevo: 0 errores, `execution_count` 1…33 en orden, todas las celdas comentadas. Las cifras principales no cambian (1.484.159 filas finales, 2,375 % de mortalidad).

| Punto | Estado | Cambio |
|---|---|---|
| Autocontención | ✅ | La portada incluye «Requisitos para ejecutar» (archivos, Python, librerías, salidas y tiempo, unos 10 min). La primera celda verifica que estén los dos archivos de datos e imprime las versiones (Python 3.12.10, pandas 3.0.6, scikit-learn 1.9.1, entre otras). |
| P1-2 Momento de la predicción | ◐ | La sección 6 ya no afirma que el modelo predice «al momento del ingreso»: dice que `DIAG1` se registra al egreso y remite a la sección 10.1. **La decisión sigue siendo del grupo.** |
| P1-4 Datos junto al notebook | ◐ | Si faltan archivos, el error dice cuáles y dónde ponerlos. Sigue siendo necesario entregarlos en el ZIP. |
| P2-1 Indicador de duplicados | ✅ | Ahora es **informativo** y queda fuera del conteo: **17/17 evaluables + 1 informativo** (antes 18/18). |
| P2-2 Significado del `*` | ◐ | La sección 3 lo presenta como **supuesto** (el diccionario no lo explica). La mención a pacientes psiquiátricos crónicos se reemplazó por la evidencia de la sección 7.4. Falta confirmarlo con el DEIS. |
| P2-3 Métrica de selección | ◐ | La sección 10 propone PR-AUC como métrica de selección y deja las demás como complementarias. El grupo debe confirmarla. |
| 5.3 «unos pocos días» | ✅ | Ahora es una cifra calculada: el límite de Tukey en escala original es 13,5 días y marcaría como anómalo al 9,58 % de los egresos. En escala log es 88,2 días. |
| P3-1 Rutas absolutas | ✅ | Las salidas imprimen solo nombres de archivo o rutas relativas. |
| P3-5 Comentarios en el código | ✅ | Todas las celdas de código tienen comentarios. |
| P3-4 / C.10 Referencias | ✅ en el notebook | Se agregó la sección 12 con 10 referencias APA 7. Las 10 tienen cita en el texto (Tukey, Cramér, Kaufman et al., Breiman, Ke et al., Pedregosa et al., Saito y Rehmsmeier, McKinney, OPS y DEIS) y todas las citas tienen referencia. C.10 se evalúa en el informe PDF, que debe incluir las suyas. |

**Para verificar:** la referencia de la CIE-10 (OPS, 2008; Publicación Científica N.º 554) corresponde a la reimpresión de la edición en español; confirmen el año de la edición que consulten. La URL del DEIS apunta al portal general: si descargaron los datos desde una página específica, usen esa URL.

**Sin cambios (siguen pendientes):** P1-1 (uso de IA, consultar al docente), P1-3 (informe PDF), la interpretación de los recuadros «A completar» y las decisiones del grupo. El grupo eliminó el recuadro general «A completar» del inicio del notebook.

---

## Revisión 1 — 07-12-2026

### 1. Resumen

Run All: **APROBADO (con kernel real, en carpeta limpia; 0 errores)**. Hoy el notebook cubre bien la parte de código de la rúbrica: C.5 Excelente, y C.4, C.7 y C.8 con nivel Bueno estimado. **La entrega está incompleta**: falta el informe técnico en PDF, que es donde se evalúan C.1, C.2, C.3, C.6, C.9, C.10 y C.11 y donde deben ir las interpretaciones de C.4, C.7 y C.8. Hay además un riesgo de integridad académica: el notebook lo generó Claude por completo, y el instructivo permite la IA solo para organizar ideas, depurar código y mejorar la redacción (ver P1-1).

| Criterio | Pts máx. | Nivel estimado (hoy) | Puntos estimados |
|---|---|---|---|
| C.1 Objetivo y viabilidad | 9 | Sin evidencia (informe pendiente) | — |
| C.2 Stakeholders | 9 | Sin evidencia (informe pendiente) | — |
| C.3 Requisitos | 9 | Sin evidencia (informe pendiente) | — |
| C.4 Planificación del modelamiento | 9 | Bueno (justificación pendiente) | 6 |
| C.5 Implementación de la preparación | 9 | Excelente (si se entregan los datos junto al notebook) | 9 |
| C.6 Justificación técnica | 9 | Sin evidencia propia del grupo (informe pendiente) | — |
| C.7 EDA | 9 | Bueno | 6 |
| C.8 Integridad y consistencia | 9 | Bueno → Excelente con la conclusión en el informe | 6 |
| C.9 Ortografía y redacción | 3 | Sin evidencia (informe pendiente) | — |
| C.10 APA | 3 | Sin evidencia (sin referencias en ninguna parte) | — |
| C.11 Estructura del informe | 3 | Sin evidencia (informe pendiente) | — |
| C.12 Plazo | 3 | No verificable (lo confirma el grupo) | — |

Con lo disponible hoy, el puntaje verificable es de unos **27 de 102 puntos**. El techo realista con el informe completo y las correcciones P1 está en el rango Bueno-Excelente en todos los criterios.

---

### 2. Tabla por criterio

| Criterio | Nivel estimado | Evidencia citada | Brecha para subir un nivel |
|---|---|---|---|
| **C.1** Definición de objetivo y viabilidad | Sin evidencia | El notebook solo fija la variable objetivo en la sección 1: «`TARGET` · `MUERTE` (desde `CONDICION_EGRESO`: 1 = vivo, 2 = fallecido)». Faltan el problema, el objetivo, la decisión a apoyar, la unidad de análisis y la viabilidad. | En el informe, definir los **seis elementos** y argumentar la viabilidad con **dos** apoyos: pertinencia de los datos y utilidad para la decisión. Datos útiles: 1.484.159 egresos, 2,375 % fallecidos y ROC-AUC ≈ 0,90 en la verificación (celda 52), lo que muestra que hay señal predictiva. Resolver antes la inconsistencia P1-2 (momento de la predicción). |
| **C.2** Stakeholders | Sin evidencia | No aparece en el notebook (no le corresponde). | Tabla en el informe con interés/necesidad, objetivo, decisión o información requerida e implicancia por stakeholder, y un párrafo sobre **cómo** esas necesidades delimitan el problema. |
| **C.3** Requisitos | Sin evidencia | No aparece. Hay insumos en el notebook: datos anonimizados por tramo de edad y sin identificador de paciente (sección 5.2), registros enmascarados (sección 3) y desbalance 41,1 : 1 (celda 29). | Clasificar los requisitos en funcionales, no funcionales y normativos (p. ej. Ley 19.628 y Ley 20.584 sobre datos de salud), vincularlos con los stakeholders y las restricciones de los datos, y **justificar cada prioridad**. |
| **C.4** Planificación del modelamiento | Bueno | Sección 10, tabla: «Regresión logística… Random Forest… `HistGradientBoostingClassifier`», «*hold-out* estratificada 80/20 + validación cruzada estratificada de 5 pliegues», «PR-AUC (*average precision*), ROC-AUC, F1…». Celda 52: PR-AUC 0,206–0,208, ROC-AUC 0,896–0,901. La justificación está marcada como pendiente: «✍️ A completar por el grupo: justificación de cada algoritmo…». | Para Excelente: justificar en el informe cada algoritmo, el esquema y **por qué PR-AUC** con 2,4 % de positivos (la PR-AUC de un clasificador aleatorio es 0,0238, celda 52). También hay que **elegir una sola métrica de selección**: hoy se listan cinco. |
| **C.5** Implementación de la preparación | Excelente | Carga automatizada de dos fuentes (celdas 5–7); unión por clave con `validate="many_to_one"` y respaldo por categoría, 99,995 % de `DIAG1` clasificado (celda 15); nulos: `*` → NaN, 128.108 enmascarados eliminados e imputación `00` para 661 extranjeros (celda 18); duplicados detectados y decididos por parámetro (celda 20); outliers con Tukey en log y umbral de dominio, 537 winsorizados (celda 23); 11 variables derivadas (celda 27); exportación (celda 47). Parámetros centralizados en la sección 1. | Ya está en el nivel máximo. Riesgo: «sin intervención manual» exige que el corrector tenga `EGRESOS_2023.csv` y el Excel **junto al notebook** (ver P1-4). |
| **C.6** Justificación técnica | Sin evidencia propia | El notebook trae texto que indica técnica, criterio y efecto (p. ej. 5.3: «regla de Tukey (1,5 × IQR) sobre `log(DIAS_ESTADA)`, porque la distribución es muy asimétrica…»; tabla de trazabilidad, celda 25). Ese texto **lo escribió la IA**, no el grupo. | El informe debe justificar **cada** decisión con técnica, criterio y efecto, en palabras del grupo. Cifras de efecto disponibles: −7,95 % de filas por enmascarados sin cambio de la tasa objetivo (celda 11: 2,375 % vs. 1,945 % en los eliminados); duplicados: 2,375 % → 3,139 % si se eliminan (celda 20); asimetría de la estada 252,0 → 12,7 tras winsorizar (celda 33). |
| **C.7** EDA | Bueno | Distribuciones (celdas 31–33, con asimetría y curtosis), relaciones con la variable objetivo (celda 35: mortalidad de 0,18 % en 1–9 años a 14,59 % en 90 y más), chi², V de Cramér y Mann-Whitney (celda 36), V de Cramér entre predictores (celda 37), interacción edad × capítulo (celda 38) y atípicos (celdas 23, 24 y 40: 14,711 % de mortalidad en estadías extremas vs. 2,370 %). La interpretación está pendiente: «✍️ A completar por el grupo: interpretación del EDA…». | El descriptor de Excelente pide **interpretar los resultados en el informe**. Basta con que el grupo interprete las figuras clave (edad, capítulo, previsión, estadía) y los atípicos. |
| **C.8** Integridad y consistencia | Bueno | Celda 43: 18 indicadores con umbral (completitud, unicidad, rangos, dominios, consistencia, tipos, integridad referencial, representatividad); celda 44: «Indicadores que cumplen su umbral: 18/18». La conclusión de aptitud del grupo está pendiente (celda 45). | Para Excelente, el grupo debe **concluir la aptitud en el informe a partir de cada indicador**. Ver P2-1: un indicador de unicidad se cumple siempre por construcción y debilita la demostración. |
| **C.9** Ortografía y redacción | Sin evidencia | Se evalúa sobre el informe. | — |
| **C.10** APA | Sin evidencia | Ni el notebook ni la carpeta `docs/` tienen referencias. | Agregar referencias APA 7 en el informe: DEIS (fuente de datos), scikit-learn (Pedregosa et al., 2011), pandas, la CIE-10 (OMS) y las lecturas del curso. |
| **C.11** Estructura del informe | Sin evidencia | `MCDI517/docs/` y `MCDI517/entregas/` están vacías. | Portada, introducción, desarrollo con las 3 secciones del instructivo, conclusiones, bibliografía y el código como anexo. |
| **C.12** Plazo | No verificable | — | Entregar ambos productos antes de las 23:59 del martes de la semana 2. |

---

### 3. Resultado de Run All

**Veredicto: APROBADO.** El notebook corrió en una carpeta nueva con `nbclient` (kernel Python 3 real), con solo el `.ipynb`, `EGRESOS_2023.csv` y el diccionario Excel. Las 32 celdas de código terminaron sin errores, en unos 9 minutos. Las cifras de la celda de resumen (celda 55) son idénticas a las del notebook guardado: 1.612.267 egresos originales, 128.108 enmascarados eliminados, 386.116 duplicados conservados, 537 estadías extremas, 99,995 % de `DIAG1` clasificado, 1.484.159 filas finales, 2,375 % de mortalidad y 18/18 indicadores.

| Condición | Estado | Detalle |
|---|---|---|
| 1. Ejecución limpia | ✅ | 0 errores con kernel nuevo, en una carpeta sin otros archivos |
| 2. Orden y estado guardado | ✅ | `execution_count` = 1…32 sin saltos; todas las celdas que imprimen o grafican tienen su salida; 7 figuras guardadas |
| 3. Portabilidad | ✅ | Rutas relativas a `Path.cwd()`; semilla fija (`SEMILLA = 42`) en muestreos, particiones y modelos |
| 4. Consistencia | ✅ | Las cifras del resumen coinciden entre la ejecución limpia y la versión guardada; N1 solo marcó «1,5», que es el factor de la regla de Tukey y no un resultado |
| 5. Dependencias | ✅ con nota | pandas, numpy, matplotlib, seaborn, scipy, scikit-learn 1.9.1 y **openpyxl** (necesaria para el Excel; agregada a `requirements.txt`) |

Observación: la carpeta limpia incluía los datos. Si el corrector recibe solo el `.ipynb`, la celda 3 falla con `AssertionError` (ver P1-4).

**Verificaciones deterministas (`verify.py`):**

| Regla | Estado | Detalle |
|---|---|---|
| F1 nombre `MCDI517_S1_Grupo<n>` | ✅ Resuelto | Era `MCDI517_S1_GrupoX.ipynb`; renombrado a `MCDI517_S1_Grupo5.ipynb` (P1-5) |
| R1 orden de ejecución | ✅ OK | 1…32 |
| R2 salidas guardadas | ✅ OK | — |
| R3 sin errores guardados | ✅ OK | — |
| R4 rutas relativas | ✅ OK | — |
| R5 semilla fija | ✅ OK | `SEMILLA = 42` |
| R6 advertencias | ⚠️ OBS | `FutureWarning` silenciado (P3-2) |
| C1 código comentado | ❌ FALLA | Celdas 7, 9, 10, 15, 23, 29, 44, 47 y 55 (de más de 3 líneas) sin comentarios `#`; la celda 15 tiene docstring (P3-5) |
| S1 secciones del instructivo | ✅ OK | Carga, integración, nulos, duplicados, outliers, transformaciones, EDA, calidad, conjunto resultante y modelamiento |
| P1 marcadores pendientes | ⚠️ OBS | 8 recuadros «✍️ A completar por el grupo» |
| P2 portada | ⚠️ OBS | Grupo e integrantes sin completar |
| IA1 declaración de uso de IA | ⚠️ OBS | Sección presente pero vacía (P1-1) |
| N1 cifras sin match | ⚠️ OBS | Solo «1,5» (factor de Tukey; no es un resultado) |
| E1 tamaño | ℹ️ | 57 celdas (32 de código, 25 markdown), 7 figuras |

---

### 4. Correcciones priorizadas

#### P1 — Afectan directamente el puntaje o la validez de la entrega

**P1-1. Uso de IA fuera de lo permitido por el instructivo.**
- *Ubicación:* todo el notebook (código y texto explicativo de las secciones 1–10).
- *Problema:* el instructivo dice que la IA podrá usarse «únicamente para organizar ideas, depurar errores de código (debugging) o mejorar la redacción», y que no se permite usarla «para producir respuestas completas». El notebook lo generó Claude por completo a partir del instructivo: el código y también los textos que explican criterios y decisiones (secciones 3, 5.1–5.3, 6 y 10). Escribir el código completo excede «depurar errores de código».
- *Qué hacer:* consultar al docente en el foro «Consultas al docente» si se acepta código generado con IA, siempre que se declare. Si no se acepta, el grupo debe reescribir el código o usar el notebook solo como referencia. En cualquier caso, la «Declaración de uso de IA» debe decir con exactitud que **Claude (Anthropic) generó el notebook completo** (código, estructura y textos explicativos) y que las decisiones de parámetros (`TARGET`, duplicados, umbral de estada) las propuso la IA, salvo que el grupo las revise y las cambie. Los textos explicativos del notebook deberían reescribirse en palabras del grupo antes de entregarlo.

**P1-2. Inconsistencia en el momento de la predicción (fuga de información).**
- *Ubicación:* sección 6, nota «Riesgo de fuga de información», y sección 10 (`NOMINALES` incluye `capitulo_diag` y `grupo_diag`).
- *Problema:* el notebook excluye `DIAS_ESTADA` porque «se conoce recién al egreso» y dice que el modelo debe «estimar el riesgo al momento del ingreso». Pero usa como predictores el capítulo y el grupo de `DIAG1`, que el diccionario define como «diagnóstico principal» del egreso, sin la mención «al momento del ingreso» que sí tienen `GRUPO_EDAD` y `PREVISION`. El diagnóstico principal del egreso puede codificarse al alta. Lo mismo ocurre con `DIAG2` (causa externa).
- *Qué hacer:* el grupo debe definir en el encuadre (C.1) **cuándo** se usa la predicción, por ejemplo: a) al ingreso, con el supuesto explícito y justificado de que el diagnóstico de ingreso aproxima el principal; o b) después del alta, para auditar la calidad hospitalaria con la mortalidad ajustada por riesgo. La redacción de la sección 6 debe quedar coherente con esa decisión. Esto es un supuesto permitido por el instructivo («pueden hacerlo siempre que justifiquen su necesidad»).
- *Evidencia agregada (07-12-2026, sección 10.1 del notebook):* con el mismo modelo, la misma muestra y los mismos pliegues, quitar el diagnóstico principal baja la PR-AUC de 0,2077 a 0,1058 (−49,1 %) y la ROC-AUC de 0,9013 a 0,8335. Con solo los datos del ingreso queda en PR-AUC 0,1000 y ROC-AUC 0,8295. El desempeño depende en gran medida del supuesto sobre el diagnóstico, así que el grupo debe declararlo y justificarlo en C.1 y C.3. La interpretación está pendiente en el recuadro de la sección 10.1.

**P1-3. Falta el informe técnico en PDF.**
- *Ubicación:* `MCDI517/docs/` y `MCDI517/entregas/` están vacías.
- *Problema:* 7 de los 12 criterios se evalúan solo en el informe, y C.4, C.7 y C.8 necesitan su interpretación para llegar a Excelente.
- *Qué hacer:* redactar el informe (5 a 15 páginas, Arial 12, interlineado 1,5, APA, con portada, introducción, desarrollo, conclusiones y bibliografía) con nombre `MCDI517_S1_GrupoN.pdf`. Los recuadros rojos del notebook marcan qué cifras alimentan cada sección.

**P1-4. Reproducibilidad «sin intervención manual» en el equipo del corrector.**
- *Ubicación:* celda 3 (`RUTA_EGRESOS = BASE / "EGRESOS_2023.csv"`) y `.gitignore`.
- *Problema:* el notebook espera el CSV de 278 MB y el Excel en su misma carpeta. Si la entrega incluye solo el `.ipynb`, falla en la celda 3 con `AssertionError`, y C.5 baja a Bueno («requiere intervención manual»).
- *Qué hacer:* entregar un ZIP con el notebook y los dos archivos de datos, o agregar una celda que descargue el CSV desde la fuente oficial del DEIS. Indicar en el informe y en la primera celda qué archivos se necesitan y dónde van.

**P1-5. Portada y nombre del archivo incompletos.** ✅ **Resuelto el 07-12-2026:** notebook renombrado a `MCDI517_S1_Grupo5.ipynb`, con «Grupo: 5» e integrantes en la portada. Falta usar el mismo formato en el PDF (`MCDI517_S1_Grupo5.pdf`).
- *Ubicación:* celda 0 («**Grupo:** X», «**Integrantes:** _(completar)_») y el nombre del archivo `MCDI517_S1_GrupoX.ipynb`.
- *Qué hacer:* reemplazar X por el número del grupo en el nombre del notebook y del PDF (formato `MCDI517_S1_GrupoX`) y completar los integrantes.

#### P2 — Precisión y solidez de la evidencia

**P2-1. Un indicador de unicidad se aprueba por construcción.** En la celda 43, el indicador «% duplicados exactos (decisión documentada en 5.2)» se marca `cumple=True` siempre que `ELIMINAR_DUPLICADOS_EXACTOS = False`, aunque haya 26,02 % de filas idénticas. Un corrector puede leerlo como un indicador sin contenido. Conviene presentarlo como indicador **informativo** (fuera del conteo 18/18) o como una prueba con contenido, por ejemplo el % de duplicados concentrado en perfiles frecuentes. La decisión de conservarlos sigue pendiente del grupo (celda 21).

**P2-2. Afirmaciones de contexto sin fuente.** La sección 3 dice que «el DEIS usa el símbolo `*` para registros cuyos datos demográficos están ocultos», pero el diccionario no lo explica. La sección 5.3 menciona «pacientes de larga estadía (p. ej. psiquiátricos crónicos)». Esto último tiene apoyo parcial en la celda 40, donde 163 de las 537 estadías extremas son «Trastornos mentales y del comportamiento». Hay que citar la nota metodológica del DEIS o presentar ambas cosas como supuestos.

**P2-3. Métrica de selección ambigua.** La sección 10 lista cinco métricas. El instructivo pide «la métrica específica… con la que seleccionarán el modelo». Hay que nombrar una (p. ej. PR-AUC) y dejar las demás como complementarias. Con un umbral de 0,5 y `class_weight="balanced"`, la precisión ronda 0,09 y el recall 0,84–0,86 (celda 52): conviene mencionar que el umbral se ajustará en la siguiente fase.

**P2-4. Discrepancia de nombre en el diccionario.** La `Hoja1` del diccionario dice `DIAS_ESTAD`, pero la columna del CSV es `DIAS_ESTADA`. Es menor, pero sirve como ejemplo de «consistencia» entre fuentes en el informe.

#### P3 — Ajustes menores

- **P3-1.** Las celdas 3 y 47 imprimen rutas absolutas del equipo (`C:\Magister_ciencia_datos\...`). No afecta la ejecución, pero conviene imprimir rutas relativas.
- **P3-2.** El notebook silencia `FutureWarning` (celda 3). Es inocuo aquí, pero conviene decirlo.
- **P3-3.** El README de `MCDI517/` es una copia del de MCDI504 («AI Impact on Jobs 2030») y no describe este proyecto.
- **P3-5.** Faltan comentarios `#` en 9 celdas de código largas (ver C1 en la tabla de verificaciones). La rúbrica de esta asignatura no exige comentarios, pero ayudan a seguir el código.
- **P3-4.** El notebook no tiene una sección de referencias. No es obligatoria (C.10 se evalúa en el informe), pero ayuda a la trazabilidad.

---

### 5. Pendientes que solo el grupo puede confirmar

1. **Uso de IA:** si el docente acepta código generado con IA, y la redacción exacta de la declaración (P1-1).
2. **Decisiones del encuadre:** variable objetivo, momento de la predicción (P1-2), tratamiento de duplicados (celda 21) y umbral de estada (365 días).
3. **Fecha de entrega:** martes de la semana 2 a las 23:59, según la plataforma.
4. ~~Número de grupo e integrantes.~~ Resuelto (Grupo 5).
5. **Significado del `*`** en la fuente DEIS (P2-2).
6. **Ejecución en el equipo de quien entrega**, con los datos en la misma carpeta.

---

### 6. Limitaciones de esta revisión

- Los niveles C.1–C.3, C.6 y C.9–C.11 no se pueden estimar sin el informe.
- La heurística N1 (cifras del texto contra las salidas) solo cubre el texto del notebook; las cifras del futuro informe habrá que verificarlas cuando exista.
- Sugerencia de calibración: comparar este validador con 2 o 3 entregas ya calificadas del curso y ajustar los criterios hasta que los niveles coincidan.
