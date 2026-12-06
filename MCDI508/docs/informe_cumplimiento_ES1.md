# Informe de cumplimiento — MCDI508 Evaluación Sumativa 1 (Equipo 5)

**Archivos revisados:** `notebooks/MCDI508_ES1_Notebook_Equipo05.ipynb` (versión con la retroalimentación docente incorporada) y `entregas/MCDI508_ES1_Informe_Equipo05.docx`.
**Rúbrica:** `rubricas/f2_s02_instructivo_sumativa1.pdf` (8 criterios × 9 puntos = 72 puntos).
**Fecha de revisión:** 6 de diciembre de 2026.

> Los niveles de este informe son **estimaciones** basadas en evidencia citada, no una calificación. Se recomienda calibrar el validador con 2 o 3 entregas ya corregidas.

## 1. Resumen

El notebook **corre de inicio a fin sin errores** en una carpeta limpia con kernel real. Veredicto Run All: **APROBADO CON OBSERVACIONES**. El análisis alcanza el nivel Excelente en los seis criterios técnicos. Los riesgos están en la **reproducibilidad de cifras de UMAP y t-SNE entre sistemas operativos**, en los **borradores de IA y las correcciones pendientes del informe**, y en la **declaración de uso de IA**, que no describe el apoyo recibido en esta revisión.

| # | Criterio | Nivel estimado | Puntos |
|---|---|---|---|
| 1 | Retroalimentación, problema y datos finales | Excelente | 9 |
| 2 | Preparación y análisis completo de los datos (ID1.1) | Excelente | 9 |
| 3 | Implementación y comparación de clustering (ID1.1) | Excelente | 9 |
| 4 | Validación y selección de la solución (ID1.2) | Excelente | 9 |
| 5 | Reducción de dimensionalidad (ID2.1) | Excelente | 9 |
| 6 | Representaciones e interpretación integrada (ID2.2) | Excelente, con riesgo → Bueno | 6–9 |
| 7 | Notebook definitivo y reproducibilidad | Bueno (Excelente si se corrigen P1) | 6 |
| 8 | Informe técnico, conclusiones, limitaciones y continuidad | Bueno (Excelente si se corrigen P1) | 6 |
| | **Total estimado** | | **63–66 de 72** (72 con las correcciones P1) |

## 2. Evaluación por criterio

| Criterio | Evidencia citada | Brecha para subir o asegurar el nivel |
|---|---|---|
| **1. Retroalimentación, problema y datos** | §1, tabla de trazabilidad con 13 observaciones (Fase 1, plan de la F2, rúbrica y tres filas «Docente, Sumativa 1»). Introducción: «**Pregunta.** ¿Qué perfiles de uso… pueden identificarse de forma **estable e interpretable**…?», con objetivo, utilidad y alcance. §2: fuente, licencia CC0, versión, «descargado el **30-11-2026**», huella SHA-256 y «**Mismo archivo** (sin cambios en los datos)». §2.3 Sesgos y ética. | El instructivo pide cuatro columnas: *observación recibida, decisión adoptada, evidencia de mejora y ubicación*. La tabla une «decisión adoptada / evidencia» y no **clasifica** las observaciones (problema y datos, implementación, validación, reducción, interpretación, comunicación). Conviene separar la columna y agregar la categoría. |
| **2. Preparación (ID1.1)** | §3.1, tabla «Decisión | Justificación | Efecto esperado» (p. ej., «`log(1+x)` en montos… Reduce el peso de las colas en distancias y covarianzas»). Clase `Preparador` con `ajustar`/`transformar`. §3.3, reparto de varianza en cinco escalados. §5.6, 14 variantes y nuevas `tabla25c`–`tabla25e` (z-score frente a robusto). | Ninguna relevante. La justificación del z-score ya se apoya en evidencia; falta que el equipo reescriba con su redacción el borrador de §5.6. |
| **3. Clustering (ID1.1)** | §4: k-Means (k 2–12, inicializaciones, 1–50 reinicios), jerárquico (4 enlaces, 3 distancias, cofenética), GMM (4 covarianzas, `reg_covar`), DBSCAN/HDBSCAN. `tabla14` costo y convergencia; `tabla16` geometría. «**Por qué difieren los métodos.**». Nuevas `tabla15b`/`tabla15c`: retención por perfil y consenso por cliente. | Ninguna relevante. Asegurar que la lectura de §4.5 quede con redacción propia. |
| **4. Validación (ID1.2)** | §5.1, silhouette con IC 95 %, Davies–Bouldin, Calinski–Harabasz, codo, *gap* y BIC. §5.2, estabilidad (semillas, submuestreo, Jaccard *bootstrap*, *prediction strength*). §5.5, matriz de decisión y tabla de señales: «Davies–Bouldin… **Contradice**: favorece k = 6–8». Reserva: «una silhouette ≈ 0,24 indica estructura **débil o continua**». | Ninguna. |
| **5. Reducción (ID2.1)** | §6: tabla de técnicas con «Por qué para estos datos» y parámetros. PCA con Kaiser, análisis paralelo, umbrales, cargas con IC *bootstrap* y congruencia de Tucker. ICA justificada como exclusión (§6.2). Rejillas de t-SNE/UMAP con 3 semillas. Transformación de datos nuevos (§6.3). | Ninguna. |
| **6. Representaciones e interpretación (ID2.2)** | §7.1, trustworthiness, continuity y diagramas de Shepard. §7.3, «Islas ≠ clusters». §7.4, incertidumbre por cliente. §7.5, perfiles con IC y acción a probar. §7.6, espacio original frente a reducido. §7.7, integración con la nota de la submuestra de 2.500 clientes. | **Riesgo:** varias cifras de §7.7 ya no coinciden con las salidas guardadas (ver P1-1). Si el docente re-ejecuta y compara, la trazabilidad falla. |
| **7. Notebook y reproducibilidad** | Run All limpio (sección 3). Semilla `SEED`, parámetros en una celda, versiones registradas, rutas relativas, SHA-256 y verificación final de las 64 salidas. | P1-1 (cifras dependientes de la plataforma), P1-2 (borradores de IA visibles), P2-1 (archivos obsoletos en `salidas/`), P2-2 (comentarios de código). |
| **8. Informe técnico** | Secciones I–XII alineadas con la estructura mínima. Normal Arial 12, interlineado 1,5; tablas y leyendas en Arial 10. Hallazgos, interpretaciones e hipótesis distinguidos. Limitaciones, próximos pasos y referencias APA 7. Tabla 9 de contribuciones y declaración de IA. | P1-3 (correcciones B1–B4 no aplicadas al .docx), P1-4 (declaración de IA desactualizada), P2-3 (extensión por confirmar). |

## 3. Resultado de Run All

| Regla | Estado | Detalle |
|---|---|---|
| Ejecución limpia (carpeta vacía con notebook + `CC GENERAL.csv`) | **OK** | Motor `nbclient`, kernel real; 67 celdas; 0 errores; 24,2 min |
| Orden y estado guardado | OK | `execution_count` 1..67 sin saltos; sin salidas de error; todas las celdas con `display`/`print` tienen salida |
| Portabilidad | OK | Sin rutas absolutas; dataset por ruta relativa con alternativas; `SEED = 42` |
| Consistencia de cifras | **OBS** | Las cifras de UMAP y t-SNE difieren entre macOS y Windows (P1-1) |
| Dependencias | OK | Ejecutado con Python 3.12.10, numpy 2.5.3, pandas 3.0.6, scikit-learn 1.9.1, umap-learn 0.6.0 |
| Advertencias silenciadas | OBS | Solo tres avisos conocidos e inocuos, documentados en el código |
| Nombre de archivo | OK | `MCDI508_ES1_Notebook_Equipo05.ipynb` |

**Veredicto: APROBADO CON OBSERVACIONES.** El notebook es ejecutable. La observación es de consistencia, no de ejecución.

## 4. Correcciones priorizadas

### P1 — Afectan directamente el puntaje

**P1-1. Cifras de UMAP y t-SNE de §7.7 (y del informe) no coinciden con las salidas guardadas.**
Las salidas originales se generaron en **macOS arm64** (Python 3.12.16, numpy 2.5.5, pandas 3.1.2). La versión actual del notebook se re-ejecutó en **Windows** (Python 3.12.10, numpy 2.5.3, pandas 3.0.6). k-Means, PCA y todas las métricas de clustering son idénticas, pero UMAP y t-SNE cambian:

| Cifra citada en §7.7 o en el informe | Salida macOS (original) | Salida actual (Windows) |
|---|---|---|
| Número de islas de UMAP | 8 | 9 |
| NMI islas–patrón de uso | 0,91 | 0,90 |
| NMI islas–k-Means | 0,43 | 0,44 |
| ρ de distancias UMAP (`tabla32`) | 0,56 | 0,58 |
| Continuity UMAP con 100 vecinos | 0,92 | 0,91 |
| Silhouette interna al re-agrupar en UMAP 2D | 0,61 | 0,65 |
| Vecinos repetidos con t-SNE de inicio aleatorio | 94 % | 93 % |
| Acierto kNN de UMAP en clientes nuevos (informe) | 91,4 % | 91,8 % |

**Opción recomendada:** re-ejecutar la versión final (**Restart & Run All**) en el Mac del equipo, el mismo entorno de las cifras citadas, y comprobar que vuelven los valores originales. La alternativa es actualizar el texto de §7.7 y del informe con los valores de Windows. En ambos casos conviene una nota: «t-SNE y UMAP pueden variar levemente entre sistemas operativos» (ya está en «Cómo ejecutar»).

**P1-2. Borradores generados con IA visibles en §4.5 y §5.6.**
Las celdas comienzan con «*Borrador generado con IA: revisar, reescribir con redacción propia y declarar antes de entregar.*». El instructivo indica que la IA «no [debe] reemplazar el análisis ni producir la solución completa». Deben reescribirse con redacción del equipo y retirar el aviso.

**P1-3. Informe .docx sin las correcciones de la retroalimentación.**
Pendientes de aplicar:
- **B1.** Tabla 7, fila PCA 7D: ARI 0,97 → 0,95, más una nota sobre la submuestra de 2.500 clientes.
- **B2.** Lectura de la Tabla 7: aclarar que 0,96 y 0,97 corresponden a los 8.950 clientes.
- **B3.** Justificación del z-score frente al robusto tras la Tabla 4.
- **B4.** Acuerdo por perfil en «Selección: k-Means, k = 4».

Sin ellas, la retroalimentación queda incorporada en el notebook pero no en el informe.

**P1-4. Declaración de uso de IA desactualizada (informe, sección X).**
Hoy dice: «Apoyo en la revisión, corrección y ajuste del código Python… La elaboración del trabajo, del informe, de los análisis y de las conclusiones fue realizada por el equipo».
En esta revisión la IA también **escribió celdas de análisis nuevas** (`tabla15b`, `tabla15c`, `tabla25c`–`tabla25e`, `tabla39b`), **propuso correcciones de redacción** aplicadas en 8 celdas markdown y **redactó borradores de lectura** en §4.5 y §5.6. La declaración debe describir eso con exactitud: herramienta, propósito, secciones y verificación realizada. Si hay duda sobre si este apoyo está permitido, conviene consultarlo con el docente.

### P2 — Precisión y completitud

**P2-1. Archivos obsoletos en `salidas/`.**
Hay 18 archivos de versiones anteriores que el notebook ya no genera: `fig1_eda.png`, `fig2_validacion.png`, `fig3_pca.png`, `fig4_representaciones.png`, `figA2_centroides.png` y 13 `tabla_*.csv` sin número. El instructivo pide eliminar «salidas innecesarias». `figA2_centroides.png` además se confunde con `figA2_kdistancia.png`.

**P2-2. Código comentado.**
33 de 67 celdas de código no tienen ningún comentario `#`, entre ellas varias de cálculo central (p. ej., la rejilla de k-Means en §4.1, los enlaces jerárquicos en §4.2, DBSCAN/HDBSCAN en §4.4 y la comparación de escalados en §3.3). El aspecto formal exige «código comentado». Basta una línea de propósito por celda.

**P2-3. Extensión del informe.**
El .docx tiene 23 páginas en total. La rúbrica pide 8 a 12 páginas de desarrollo, sin contar portada, referencias, declaración de IA ni anexos. Conviene confirmar en Word que las secciones I–IX no superan 12 páginas.

**P2-4. Tabla de trazabilidad.**
Separar «decisión adoptada» de «evidencia de mejora» y agregar la categoría de cada observación (ver criterio 1).

**P2-5. §1 del informe.**
El título «I. Síntesis de mejoras y trazabilidad de la Formativa 2» debería incluir las observaciones de la Sumativa 1 si el informe se vuelve a entregar.

### P3 — Ajustes menores

- **P3-1.** La duración de referencia del notebook («entre ~8 y ~30 minutos») es coherente con lo medido: 24 min en carpeta limpia en Windows.
- **P3-2.** La alerta de APA por guiones en rangos es un falso positivo: corresponde a DOI (p. ej., `0377-0427`). Los rangos de páginas usan raya.
- **P3-3.** `MCDI508/README.md` describe otro proyecto (dataset `AI_Impact_on_Jobs_2030.csv`). No forma parte de la entrega, pero conviene corregirlo si se comparte el repositorio.

## 5. Pendientes que solo el equipo puede confirmar

1. La re-ejecución en el Mac del equipo y si recupera las cifras de UMAP y t-SNE citadas (P1-1).
2. El conteo de páginas de desarrollo del informe en Word (P2-3).
3. Si esta es una re-entrega, y la fecha y el formato que el docente espera para incorporar la retroalimentación.
4. El texto final de la declaración de IA y su conformidad con la política del curso (P1-4).
5. Que la versión entregada sea la descargada y ejecutada desde Canvas, como pide el instructivo.

---
*Verificación realizada con un script de reglas deterministas (nombre, orden de ejecución, salidas, rutas, semillas, referencias y cifras) y una ejecución completa con `nbclient` en una carpeta temporal limpia. La asignación de niveles es juicio del revisor y debe tomarse como orientación.*
