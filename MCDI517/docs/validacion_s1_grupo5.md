# Validación del notebook contra la rúbrica · MCDI517 Sumativa 1

**Notebook revisado:** `MCDI517/notebooks/MCDI517_S1_Grupo5.ipynb` (revisado en el commit `9e7b7d4`, cuando se llamaba `MCDI517_S1_GrupoX.ipynb`)
**Rúbrica:** `MCDI517/rubricas/f1_s01_instructivo_sumativa1.pdf` (Fase 1, criterios C.1–C.12)
**Fecha de revisión:** 07-12-2026 (revisiones 1–3) · 09-12-2026 (revisión 4, commit `0f135e4`; revisión 5, sobre `e957927` y el informe editado por el grupo; revisión 6, sobre `1dc8fac`)

> Los niveles de esta revisión son **estimaciones** para orientar al grupo. No son una calificación. Cada nivel se apoya en evidencia citada del notebook o de sus salidas; donde no hay evidencia se indica «sin evidencia».

---

## Revisión 6 — 09-12-2026 (estado actual, commit `1dc8fac`)

### 6.1 Resumen

**Run All: APROBADO.** Estimación: **Excelente en C.1–C.11**; C.12 no se puede verificar. Quedan dos puntos antes de entregar: la **extensión del informe** (nuevo) y la **declaración de uso de IA**.

### 6.2 Run All

Se copió solo el `.ipynb` a una carpeta vacía y se ejecutó con kernel real: descargó los datos de 2023 y 2024 desde el DEIS y terminó sin errores en 569 s. La única salida distinta de la guardada es el mensaje de descarga (celda 7).

| Condición | Estado |
|---|---|
| Ejecución limpia | ✅ |
| Orden y estado guardado | ✅ `execution_count` 1…27, sin errores guardados |
| Portabilidad | ✅ rutas relativas, semilla fija |
| Consistencia | ✅ salidas iguales; 29 de 29 indicadores |
| Dependencias | ✅ |

Verificaciones automáticas: solo los dos falsos positivos conocidos (R2 en la celda 5, T1 en la celda 11).

### 6.3 Cumplimiento por criterio (estimación, no calificación)

| Criterio | Nivel estimado | Dónde está la evidencia | Pendiente |
|---|---|---|---|
| C.1 Objetivo y viabilidad | Excelente (9) | §1.1–1.2; Tabla 1 | — |
| C.2 Stakeholders | Excelente (9) | §1.3; Tabla 2 | — |
| C.3 Requisitos | Excelente (9) | §1.4; Tabla 3 | — |
| C.4 Planificación del modelamiento | Excelente (9) | §9 / §3; Tablas 8 y 9 | — |
| C.5 Implementación | Excelente (9) | Celdas 7–30; ejecución limpia | — |
| C.6 Justificación | Excelente (9) | §6.2; Tabla 5 | — |
| C.7 EDA | Excelente (9) | §7 / §2.4; Figuras 1–4, Tabla 6 | — |
| C.8 Integridad | Excelente (9) | Celdas 55–56; Tabla 7 | — |
| C.9 Ortografía | Excelente (3) | Informe | — |
| C.10 APA | Excelente (3) | 17 referencias, iguales en notebook e informe | — |
| C.11 Estructura | Excelente (3) | Portada, índice, introducción, desarrollo, conclusiones, referencias, anexo | — |
| C.12 Plazo | No verificable | — | Confirmar fecha |

La extensión y la declaración de IA no son criterios C.1–C.12, pero son exigencias del instructivo.

### 6.4 Correcciones priorizadas

**P1-3 (nuevo). El informe excede la extensión máxima.** Se exportó una copia temporal a PDF con Word: **17 páginas**, con el anexo en la 17. Sin el anexo son **16**, y el instructivo pide «máxima de 15 páginas (sin contabilizar el anexo de código)». Sin contar además portada e índice serían 14, pero el instructivo solo excluye el anexo.
- La página 16 contiene solo el final de la declaración de IA (revisión del equipo y tabla, unas 19 líneas).
- *Qué hacer:* recuperar esa página, por ejemplo reduciendo un poco el tamaño de las figuras 1 a 4 o acortando la declaración. Verificar con una nueva exportación.

**P1-1 (sigue abierto). Declaración de uso de IA** (ver revisión 5):
- las interpretaciones y conclusiones se declaran hechas «de manera independiente», pero provienen del borrador hecho con IA y de ediciones de estas sesiones;
- solo nombra Claude Sonnet 5.5; también se usó Claude Opus 5.5;
- «Partes en que se utilizó» repite la frase de «Finalidad»;
- no cita la autorización del docente, si existe.

**P1-2 (sigue abierto).** Falta entregar el PDF `MCDI517_S1_Grupo5.pdf`. El índice automático se actualiza correctamente.

### 6.5 Pendientes del grupo

1. Reducir el informe a 15 páginas sin el anexo.
2. Dejar la declaración de IA fiel a lo ocurrido.
3. Exportar a PDF (aceptar «Actualizar campos» o actualizar el índice).
4. Confirmar la fecha: la portada dice 13/12/2026 (domingo) y el instructivo, martes de la semana 2 a las 23:59.

---

## Revisión 5 — 09-12-2026 (estado antes de la entrega)

### 5.1 Resumen

**Run All: APROBADO.** El notebook es idéntico al ejecutado en el commit `e957927` (kernel real, carpeta limpia, 0 errores, 688 s, `execution_count` 1…27), por lo que no hizo falta volver a ejecutarlo. Las verificaciones deterministas dan el mismo resultado: solo quedan los dos falsos positivos conocidos (R2 en la celda 5, que solo define `guardar()`, y T1 en la celda 11, que cita a propósito el carácter «�»).

**Cumplimiento de la rúbrica:** se mantiene el nivel estimado Excelente en C.1–C.11; C.12 sigue sin poder verificarse. Todos los hallazgos P2 y P3 de la revisión 4 están resueltos, salvo P2-3 (el *n* = 45), que es una decisión de contenido del grupo.

**Hallazgo principal: la nueva «Declaración de uso de IA» del informe no coincide con el historial del trabajo** (P1-1, abajo). Es el único punto que puede afectar la evaluación completa.

### 5.2 Cambios del grupo en el informe desde la revisión 4

| Cambio | Evaluación |
|---|---|
| Estilos de título renombrados por Word en español (`Heading1/2` → `Título 1/2`) | ✅ Sin efecto: siguen en Arial 14 y 12 con interlineado 1,5; el texto normal sigue en Arial 12 con 1,5 |
| Nueva «Declaración de uso de IA», con finalidad, partes, revisión del equipo y una tabla de contribuciones | ⚠️ Ver P1-1 y P3-6 |
| El título «Anexo. Código fuente» perdió el estilo `Título 1` | ⚠️ Ver P3-6 |

**Correcciones ortográficas aplicadas** (solo mayúsculas, en la declaración): «Finalidad: Apoyo» → «apoyo»; «Partes en que se utilizó: Colaboración» → «colaboración»; «Sección 1», «(Secciones 2 a 6…», «(Sección 7…», «Sección 9» → minúscula después de dos puntos o paréntesis; «formato y Entrega» → «entrega».

### 5.3 Correcciones priorizadas

**P1-1 (actualizado). La declaración de IA no describe con exactitud el uso que consta en el historial.**
- *Qué dice ahora:* «Finalidad: apoyo en la revisión, corrección y ajuste del código Python»; «Partes: … revisión del formato del informe, organización y consolidación final del notebook, revisión ortográfica y de redacción…»; «desarrollamos de manera independiente las interpretaciones y conclusiones del análisis».
- *Qué consta en el historial:*
  1. La versión anterior de la misma declaración (commit `e957927`) decía que Claude se usó para «generar y ejecutar el código, analizar sus resultados, redactar borradores…» y en «el notebook completo (código, gráficos y textos) y el borrador de todas las secciones de este informe».
  2. Los textos de interpretación y de conclusiones del notebook y del informe son los mismos del commit `0f135e4`. Desde entonces solo cambiaron por ediciones que hizo Claude en esta sesión: 47,1 %, las citas APA en el notebook, la redacción de P2-2 y P3 y la Tabla 9.
  3. En esta sesión, Claude (modelo **Claude Opus 5.5**, en Claude Code) validó el notebook contra la rúbrica, lo ejecutó, verificó cifras y referencias, y editó código y texto del notebook y del informe. La declaración solo nombra a «Claude Sonnet 5.5».
- *Riesgo:* el instructivo prohíbe usar la IA «para producir respuestas completas ni redactar el informe» y exige declarar «herramienta, finalidad y partes en que se utilizó». Una declaración que describe menos uso del que hubo es un problema de integridad académica, más grave que el uso mismo.
- *Qué hacer:*
  - Que la declaración describa lo que realmente ocurrió y nombre todos los modelos usados.
  - Si el docente autorizó en el foro un borrador hecho con IA, citar esa autorización.
  - Si el grupo reescribió con sus palabras algunas interpretaciones o conclusiones, decir cuáles. Hoy esos textos son idénticos a los del borrador.
  - Ante cualquier duda, consultar al docente antes de entregar.
  - La redacción de la declaración le corresponde al grupo.
- *Sobre la tabla de contribuciones:* asigna a cada integrante un **área** (A a D), pero el campo pide «qué revisó, verificó y modificó cada integrante». La frase «Revisión cruzada: cada integrante lee además el área de otro (A↔D, B↔C). Así cada sección tiene dos lectores y la declaración queda más sólida» reproduce una sugerencia de planificación de esta sesión y se lee como un plan, no como lo que se hizo. Conviene reemplazarla por lo que cada uno efectivamente verificó.

**P1-2 (sin cambios).** El informe sigue en `.docx`. Hay que exportarlo a PDF y contar las páginas: la declaración creció unas 12 líneas y una tabla, y el cuerpo ya estaba en el límite de 15 páginas sin el anexo.

**P3-6 (nuevo, formato).** ✅ **Resuelto el 09-12-2026:** el título del anexo volvió a `Título 1` con salto de página; el índice es ahora un campo de Word (aceptar «Actualizar campos» al abrir y revisar los números antes de exportar); la tabla tiene los nombres completos y puntuación uniforme. Hallazgo original, tres ajustes de forma en el informe:
- *Título del anexo:* «Anexo. Código fuente» quedó como texto normal. Hay que volver a aplicarle el estilo `Título 1` para que se vea como el resto de las secciones.
- *Índice:* es texto fijo, no un campo de Word, así que no se actualiza solo. Hay que revisar a mano sus números de página después de exportar.
- *Tabla de contribuciones:*
  - los nombres están incompletos («Nicolás Soletic», «Arturo Knopke»), mientras que la portada usa los nombres completos;
  - la puntuación de las filas no es uniforme: las filas B y C tienen paréntesis y punto final, y las filas A y D no.

### 5.4 Pendientes que solo el grupo puede confirmar

1. **Declaración de IA exacta**, con la autorización del foro si existe (P1-1).
2. **Exportar a PDF**, revisar la extensión y actualizar a mano el índice (P1-2, P3-6).
3. **Fecha de entrega:** la portada dice 13/12/2026 (domingo); el instructivo, martes de la semana 2 a las 23:59.
4. ~~**P2-3.**~~ ✅ Resuelto: se indica «solo 45 egresos, por lo que la cifra es inestable» en la celda 47 y en §2.4 del informe.
5. ~~Error de escritura en la declaración de IA.~~ ✅ Corregido: «donde leemos y validamos cada sección».

---

## Revisión 4 — 09-12-2026 (nuevo encuadre: regresión de los días de estada)

> **El proyecto cambió.** Las revisiones 1–3 evaluaron otro notebook: una clasificación de la mortalidad hospitalaria con los datos de 2023. Esta versión (commit `0f135e4`, «notebook para revision») predice los **días de estada** de los egresos respiratorios (J00–J99) de 2023 y 2024. Sus hallazgos reemplazan a los anteriores. También se revisó el informe `MCDI517/entregas/MCDI517_S1_Grupo5.docx`, porque la rúbrica evalúa ahí C.1–C.3, C.6, C.7 y C.9–C.11.

### 4.1 Resumen

**Run All: APROBADO** (kernel real, carpeta vacía, 0 errores, unos 12 minutos). Nivel estimado: **Excelente en C.1 a C.8 y en C.11**; C.9 y C.10, Excelente con ajustes menores; C.12 no se puede verificar. El riesgo principal ya no es técnico: es la **declaración de uso de IA** (P1-1).

### 4.2 Tabla por criterio (estimaciones, no calificación)

| Criterio | Pts | Nivel estimado | Evidencia citada | Brecha o riesgo |
|---|---|---|---|---|
| C.1 Objetivo y viabilidad | 9 | Excelente | Notebook §1.1 y Tabla 1 del informe: los seis elementos («Problema», «Objetivo del proyecto», «Decisión que se apoya», «Variable objetivo · `DIAS_ESTADA`», «Tipo de problema · regresión», «Unidad de análisis · un egreso»). §1.2: viabilidad «por la pertinencia de los datos» y «por la utilidad para la decisión», con límites y tres supuestos. | Ninguna. El supuesto 1 (`DIAG1` al egreso) resuelve la inconsistencia P1-2 de las revisiones anteriores. |
| C.2 Stakeholders | 9 | Excelente | §1.3 / Tabla 2: cinco stakeholders con los cuatro atributos; párrafo «Cómo delimitan el problema». | Ninguna. |
| C.3 Requisitos | 9 | Excelente | §1.4 / Tabla 3: 3 funcionales, 4 no funcionales y 4 normativos, cada uno con stakeholder, restricción de los datos, prioridad y justificación; criterio de prioridad explícito («Alta = sin él la solución no es usable o no es lícita»). | Confirmar las fechas legales de RN1 (ver §4.5). |
| C.4 Planificación | 9 | Excelente | §9 / Tablas 8–9: Ridge, Random Forest y HistGradientBoosting con pertinencia y limitación; prueba temporal 2023→2024 y CV agrupada de 5 pliegues por perfil; MAE ponderado como métrica de selección, con justificación y control del sesgo; prueba de funcionamiento (celda 59). | Ninguna. |
| C.5 Implementación | 9 | Excelente | Descarga automática de ambos años (celda 7, **confirmada en la ejecución limpia**); concatenación 2023+2024 y *left join* `m:1` con el catálogo CIE-10 (celda 13, cobertura 100 % en J); nulos (celda 22), outliers (celda 25), duplicados agregados con peso (celda 30), variables nuevas (celda 28), exportación (celda 62). | Ninguna. |
| C.6 Justificación | 9 | Excelente | §6.2 del notebook y Tabla 5 del informe: decisión, técnica, criterio y **efecto** con cifras (p. ej. «−125 filas; media 6,98 → 6,34; DE 70,2 → 11,3»; «Borrarlas sin ese peso habría elevado la estada media de 6,34 a 7,59 días»). | Ninguna. |
| C.7 EDA | 9 | Excelente | Distribuciones (celdas 34 y 37), atípicos por grupo y edad (celda 40), Kruskal-Wallis con ε², Spearman y V de Cramér (celdas 45–46), interacción (celda 44), estabilidad con PSI (celda 49); interpretación en el notebook y en §2.4 del informe. | Ajustar una cifra (P2-1). |
| C.8 Integridad | 9 | Excelente | Celda 55: 29 indicadores en 9 dimensiones con umbral, «Indicadores cumplidos: 29 de 29»; §8.1 y §2.5 del informe concluyen la aptitud indicador por indicador. | P2-2 (la unicidad se cumple por construcción). |
| C.9 Ortografía | 3 | Excelente (estimado) | Informe con redacción académica y sin errores evidentes en la lectura completa. | Detalles en P3-4. |
| C.10 APA | 3 | Excelente (estimado) | Informe: 17 referencias en orden alfabético, todas citadas en el texto y todas las citas con referencia; títulos en cursiva; DOI cuando existe. Datos verificados el 09-12-2026 contra Crossref y la BCN (§4.6). | Ninguna. |
| C.11 Estructura | 3 | Excelente | Portada, índice, introducción, secciones 1–3 con título, conclusiones, referencias, declaración de IA y anexo de código. | Exportar a PDF (P1-2). |
| C.12 Plazo | 3 | No verificable | La portada dice «Fecha: 13/12/2026», que es **domingo**; el instructivo fija el plazo el **martes de la semana 2 a las 23:59**. | Confirmar la fecha en la plataforma (§4.5). |

### 4.3 Resultado de Run All

**Veredicto: APROBADO.** Motor: `nbclient` con kernel Python 3 real (`.venv`: Python 3.12.10, pandas 3.0.6, scikit-learn 1.9.1, matplotlib 3.11.2, numpy 2.5.3, scipy 1.18.1). Se copió **solo el `.ipynb`** a una carpeta vacía: la celda 7 descargó `EGRESOS_2023.zip` y `EGRESOS_2024.zip` del DEIS y el notebook terminó sin errores en 716 s.

| Condición | Estado | Detalle |
|---|---|---|
| 1. Ejecución limpia | ✅ | 0 errores; sin intervención manual (requiere conexión a internet) |
| 2. Orden y estado guardado | ✅ | `execution_count` 1…27 sin saltos; 6 figuras guardadas; sin salidas de error. `verify.py` marca la celda 5 «sin salida», pero es un falso positivo: solo define `guardar()`, que llama a `plt.show()` |
| 3. Portabilidad | ✅ | Rutas relativas a `Path.cwd()`; semilla fija (`SEED = 517`) |
| 4. Consistencia | ✅ | Las salidas de la ejecución limpia son **idénticas** a las guardadas, salvo tres diferencias esperables: el mensaje de descarga (celda 7), el separador de rutas de Windows (celda 62) y una variación de Random Forest en el tercer decimal (RMSE 11,044 → 11,045; R² 0,061 → 0,060), probablemente por la plataforma (el notebook guardado se ejecutó en macOS). Ninguna cifra del texto cambia |
| 5. Dependencias | ✅ | `requirements.txt` cubre lo importado (`GroupKFold(shuffle=True)` exige scikit-learn ≥ 1.6 y `boxplot(orientation=)` exige matplotlib ≥ 3.10, y ambos mínimos están declarados) |

**Cifras tomadas de gráficos (N1), recalculadas desde el conjunto exportado:** todas coinciden: 25,0 % de estadas de 1 día; 33,6 % menores de 10 años y 39,9 % de 60 o más; 37,4 % influenza y neumonía, 18,9 % otras de vías altas; 79,4 % FONASA; 42,5 % RM; mediana de 14 días en supurativas; medias de 1,61 a 19,0 días por grupo; 5,94 días en menores de un año, de 3,65 a 4,60 entre 1 y 39 años y de 9,42 a 9,46 entre 60 y 79; 17,2 frente a 1,18 en «otras de vías altas»; 7,44 frente a 4,25 según el SNSS; 11,4 → 6,9 %, 17,3 → 20,4 % y 11,1 → 5,1 % entre 2023 y 2024. **La excepción es P2-1.**

### 4.4 Correcciones priorizadas

#### P1 — Afectan directamente el puntaje o la validez de la entrega

**P1-1. Declaración de uso de IA (informe, sección «Declaración de uso de IA»).**
- *Problema:* la declaración dice que Claude generó «el notebook completo (código, gráficos y textos) y el borrador de todas las secciones de este informe». El instructivo solo permite la IA para «organizar ideas, depurar errores de código (debugging) o mejorar la redacción» y prohíbe usarla para «producir respuestas completas ni redactar el informe». El campo «Revisión del equipo» sigue con el marcador «[COMPLETAR ANTES DE ENTREGAR…]».
- *Qué hacer:* (a) completar el campo de revisión con lo que hizo cada integrante; (b) si el docente autorizó en el foro «Consultas al docente» un borrador hecho con IA, **citar esa autorización** en la declaración (fecha y enlace o texto de la respuesta); hoy no aparece; (c) si la autorización era solo para un borrador, el grupo debe poder mostrar qué reescribió con sus palabras; (d) la declaración nombra «Claude Sonnet 5.5»: si se usaron otros modelos o herramientas (por ejemplo, para esta validación se usó Claude Opus 5.5 en Claude Code), hay que declararlos. Ante cualquier duda, consultar al docente antes de entregar.

**P1-2. El informe todavía es `.docx`.** El instructivo pide el informe «en formato PDF», con el nombre `MCDI517_S1_GrupoX`. Hay que exportar `MCDI517_S1_Grupo5.pdf` y confirmar en el PDF que el cuerpo tiene **entre 5 y 15 páginas sin el anexo**. Según el índice, la declaración de IA queda en la página 15 y el anexo en la 16, así que está **justo en el límite**. Arial 12 e interlineado 1,5 sí se cumplen en los estilos `Normal`, `Heading1` y `Heading2`.

#### P2 — Precisión de la evidencia

**P2-1. «50 % de los egresos fuera del SNSS» (notebook, celda 47; informe, §2.4 «Interacciones y colinealidad»).** ✅ **Resuelto el 09-12-2026:** ahora dice «47,1 %» en el notebook y en el informe. El valor «6 %» dentro del SNSS (5,5 % recalculado) no cambió.

**P2-2. El indicador de unicidad se cumple por construcción (celda 55, indicador 2).** ✅ **Resuelto el 09-12-2026:** el indicador ahora muestra el problema de partida y verifica que cada repetición quedó en el peso («Duplicadas tras agregar; repeticiones en n_episodios»: valor «0; 73.915», umbral «0; 73.915 (25.2 %)»). Siguen siendo 29 indicadores. También se actualizaron la conclusión §8.1, la Tabla 7 y el párrafo que la sigue en el informe. «Filas duplicadas = 0» siempre se cumple después del `groupby` de la celda 30. Para que tenga contenido, conviene mostrar también el valor de partida (73.915 repeticiones, el 25,2 % de los 293.337 egresos) y que la suma de pesos lo conserva, que ya se mide en el indicador de conservación.

**P2-3. Una cifra que descansa en pocos casos (celda 47; informe, «Interacciones»).** Los «17,2 días» de los menores de un año en «otras de vías altas» corresponden a **45 egresos** (el mínimo es 30). Conviene indicar el *n* para que no se lea como un patrón robusto.

#### P3 — Ajustes menores

- **P3-1.** ✅ **Resuelto el 09-12-2026 (ver §4.6).** La lista de referencias **del notebook** (celda 64) no coincide con la del informe: no está en orden alfabético (Ley 19.628 aparece después de la 21.855), no incluye a Tukey, Kruskal y Wallis, Cramér, Breiman, Friedman, Hoerl y Kennard, Koenker y Bassett ni Willmott y Matsuura, y tiene referencias sin cita en el texto del notebook (Pedregosa et al., Maidana y Ruete). C.10 se evalúa en el informe, pero conviene copiar en el notebook la lista del informe.
- **P3-2.** ✅ **Resuelto:** se agregó un comentario inicial a las 14 celdas que no tenían. Antes: 15 celdas de código no tenían comentarios `#` (celdas 7, 10, 15, 17, 21, 22, 30, 31, 34, 37, 46, 52, 55, 58 y 62). La rúbrica no lo exige, pero ayuda a seguir el código.
- **P3-3.** ✅ **Resuelto:** se precisó en §9.2 del notebook y en §3.2 del informe. Antes: el tope P99,5 (68 días) y los volúmenes `log_vol_*` se calculan con todo 2023, incluidos los pliegues de validación. No afecta la prueba en 2024 ni usa el objetivo para predecir, pero la frase del informe «se ajustan solo con los datos de entrenamiento de cada pliegue» se refiere solo a la codificación y el escalado: conviene no extenderla al tope.
- **P3-4.** ✅ **Resuelto** en el informe y en la celda 60. Antes: «puntos naranjos» (nota de la Figura 3) debería decir «puntos naranja» o «anaranjados»; «a lo sumo 2 %» corresponde a 2,05 % (3,997 → 3,915), por lo que es más exacto escribir «cerca de 2 %».
- **P3-5.** ✅ **Resuelto:** se quitó el `import re` y se generalizó el comentario de BLAS; la celda 62 imprime las rutas con «/» en cualquier sistema. Antes: la celda 5 importaba `re` sin usarlo, y el comentario de la celda 59 menciona «avisos de BLAS en macOS». Ambos son inocuos.

### 4.6 Referencias: verificación y alineación notebook–informe (09-12-2026)

**Verificación de las 17 referencias del informe:**
- *Artículos:* los datos de Torres et al. (2025; 25[11], 1189–1198), Breiman (2001), Friedman (2001), Hoerl y Kennard (1970), Koenker y Bassett (1978) y Willmott y Matsuura (2005) coinciden con Crossref. En Kruskal y Wallis (1952), Crossref no respondió (límite de consultas); los datos coinciden con la referencia conocida.
- *Leyes:* las cuatro coinciden con la BCN en número, título y fecha de publicación: 19.628 (28-08-1999), 20.584 (24-04-2012), 21.719 (13-12-2024) y 21.855 (23-11-2026). La Ley 21.855 reemplaza en el artículo primero transitorio de la Ley 21.719 la vigencia («día primero del mes vigésimo cuarto…») por el **15 de octubre de 2027**, lo que confirma lo que dice RN1.
- *Sin cambios en el informe.* Detalle opcional: APA 7 sugiere nombrar el modelo de IA como *Claude* (versión Sonnet 5.5).

**Cambios en el notebook** (solo celdas de texto; código y salidas intactos):
- La celda de referencias (64) ahora tiene **las mismas 17 referencias del informe**, con el mismo texto y el mismo orden; se verificó por comparación automática.
- Se agregaron citas donde el notebook ya nombraba el método o la fuente, para que cada referencia tenga su cita:
  - portada (Anthropic, 2026), con remisión a la declaración de IA del informe;
  - RN1 y RN3 (leyes, con su año);
  - §2.1 (DEIS, s. f.; Maidana y Ruete, 2026);
  - §5.4 (Tukey, 1977);
  - §7.4, una línea de métodos (Kruskal y Wallis, 1952; Cramér, 1946);
  - §9.1 (Hoerl y Kennard, 1970; Breiman, 2001; Friedman, 2001);
  - §9.3 (Willmott y Matsuura, 2005; Koenker y Bassett, 1978);
  - prueba de funcionamiento (Pedregosa et al., 2011).
- Resultado: 17 de 17 referencias citadas y todas las citas con su referencia.

**Re-ejecución (09-12-2026, después de P2-2 y P3):** kernel real, carpeta limpia, 0 errores en 688 s; `execution_count` 1…27. Las salidas son iguales a las anteriores salvo el nuevo indicador de unicidad y la fila de Random Forest de la celda 59 (Windows frente a macOS): RMSE 11,045, R² 0,060 y **24,541 %** subestimados. Ese valor redondea a 24,5 %; la Tabla 9 del informe se actualizó de 24,6 % a 24,5 %.

### 4.5 Pendientes que solo el grupo puede confirmar

1. **Autorización del docente para usar IA** y redacción final de la declaración (P1-1).
2. **Fecha de entrega:** la portada dice 13/12/2026 (domingo); el instructivo, martes de la semana 2 a las 23:59. Verificar en la plataforma.
3. ~~**Hechos legales de RN1.**~~ ✅ Verificado en la BCN (§4.6).
4. ~~**Referencia de Torres et al. (2025).**~~ ✅ Verificada en Crossref (§4.6).
5. **Extensión del PDF** (P1-2) y **ejecución en el equipo de quien entrega**, con conexión a internet o con las carpetas `EGRESOS_2023/` y `EGRESOS_2024/` junto al notebook.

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
