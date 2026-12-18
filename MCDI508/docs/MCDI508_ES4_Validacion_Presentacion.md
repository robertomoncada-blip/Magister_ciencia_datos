# Validación de la presentación ES4 (MCDI508): cumplimiento y hallazgos

- **Archivo revisado:** `MCDI508/entregas/MCDI508_ES4_Presentacion_MoncadaRoberto.pptx` (6 diapositivas con guion en las notas; guardado el 18-12-2026 19:14).
- **Rúbrica:** `MCDI508/rubricas/f3_s04_instructivo_sumativa4.pdf` (8 criterios de 9 puntos; total 72).
- **Fuentes de cifras:** informe técnico ES3 y notebook S2 del Equipo 5.
- **Alcance:** se valida el apoyo visual y el guion, no el video. Los puntajes son **estimaciones**, no una calificación. Los criterios que dependen de la grabación (comunicación oral, tiempo) se estiman con las notas del orador.

## 1. Resumen

Las cifras son coherentes con el informe y el notebook (sin discrepancias), las fuentes están citadas bajo cada figura y el apoyo visual es predominantemente gráfico. El riesgo principal está en el **criterio C.1**: la presentación expone el proyecto completo y no identifica una sección asignada ni la responsabilidad individual, que el instructivo pide «desde el inicio». Eso, más la cantidad de figuras (5 gráficos y 2 esquemas frente a «una o dos» pedidas), limita la profundidad de interpretación.

**Puntaje estimado: 54 de 72 (75 %).** Con la parte asignada identificada y el foco en una o dos evidencias, el potencial es de 66 a 72.

## 2. Puntuación por criterio

| Criterio | Máx. | Estimado | Nivel | Rango posible |
|---|---|---|---|---|
| Contexto y delimitación de la parte | 9 | **3** | Insuficiente | 0–6 |
| Dominio conceptual y técnico | 9 | **6** | Bueno | 6–9 |
| Fundamentación de la metodología | 9 | **6** | Bueno | 6–9 |
| Interpretación de resultados | 9 | **6** | Bueno | 6–9 |
| Análisis crítico y decisiones | 9 | **9** | Excelente | 6–9 |
| Organización y apoyo visual | 9 | **9** | Excelente | 6–9 |
| Comunicación oral y manejo del tiempo | 9 | **9** (condicional) | Excelente si el video dura ≤ 5:00 | 6–9 |
| Autoría y responsabilidad académica | 9 | **6** | Bueno | 6–9 |
| **Total** | **72** | **54** | | **42–69** |

## 3. Evidencia por criterio

| Criterio | Evidencia | Qué define el nivel |
|---|---|---|
| **Contexto y delimitación** (3) | Diap. 1: «Proyecto Integrador… Clustering, reducción de dimensionalidad y aprendizaje por refuerzo». Diap. 2: problema, dos rutas y la conexión (recuadro rojo). Notas diap. 1: «Les voy a presentar nuestro proyecto integrador completo». | El problema, el objetivo y el aporte del perfil al agente están claros. **Falta identificar la sección presentada y la responsabilidad individual** dentro del equipo (instructivo, sección 1). |
| **Dominio conceptual** (6) | Diap. 3: silhouette y ARI con su significado entre paréntesis; diap. 4: estado, acciones, recompensa, Q-Learning (off-policy) y SARSA (on-policy). Notas: definen silhouette, ARI, regret. | Terminología pertinente, pero sin definir en voz o pantalla: «off-policy/on-policy», «λ · pérdida esperada» y «prediction strength». |
| **Fundamentación** (6) | Elige k-Means por silhouette 0,236 y ARI 0,99; k = 4 por prediction strength; menciona R1 (PD 12 m ≤ 5 %), R2 (pérdida ≤ 3,82 %) y parámetros (α = 0,005; γ = 0,95; ε de 1 a 0,05; 200.000 episodios). | Justifica la elección del algoritmo de clustering; los parámetros del agente y los umbrales R1/R2 se enuncian sin su razón (calibración con el castigo neto de 3,82 % de bancos de EE. UU.). |
| **Interpretación** (6) | Diap. 5: «98 % del margen de la política óptima; 2,7 veces el de la regla experta»; 29 vs 23 corridas; 6 de 7 escenarios. Diap. 6: 8–15 % de acciones cambian; valor perdido ≤ 1,65 %. | Interpreta y compara con línea base y alternativas. Hay demasiadas evidencias para explicar cada una a fondo en 5 minutos, y la integración (diap. 6) no tiene figura. |
| **Análisis crítico** (9) | Diap. 6: «Dinámica simulada: los resultados valen dentro del simulador»; «Segmentación débil (silhouette 0,24) y sensible a la transformación»; ética («No usar para negar crédito… supervisión humana»); pregunta técnica SARSA vs Q-Learning: «Es una tendencia: el cumplimiento no es concluyente (p = 0,052)». | Compara alternativas, reconoce limitaciones y riesgos, y responde con evidencia. |
| **Organización y visual** (9) | Secuencia: problema → ruta 1 → ruta 2 → resultados → integración y cierre. Seis diapositivas (rango sugerido: 4–6). Letra ≥ 11 pt (fuentes), ≥ 14 pt en el cuerpo; recuadro rojo destaca la conexión; fuente bajo cada figura. | Secuencia clara y recursos legibles. Formato 4:3 de la plantilla institucional (el instructivo sugiere 16:9). |
| **Comunicación y tiempo** (9, condicional) | Guion de 597 palabras: 4,1 min a 145 palabras/min, 4,4 a 135 y 5,0 a 120. | Depende de la grabación. A ritmo lento el guion queda justo en los 5 minutos. |
| **Autoría y responsabilidad** (6) | Fuentes citadas bajo cada figura. Borrador de declaración de IA en `MCDI508_ES4_Guion_MoncadaRoberto.docx` (no está en la presentación). | La declaración debe ir en el comentario de la entrega, y el guion debe reflejar autoría y comprensión propias. |

## 4. Aspectos formales del instructivo

| Requisito | Estado | Comentario |
|---|---|---|
| Video individual de máximo 5 minutos | En el límite | Ver P2-1. |
| Contexto de 20–30 s y anuncio de la parte asignada | Parcial | La diap. 1 contextualiza, pero no anuncia una parte (P1-1). |
| Cierre con interpretación, una limitación y una conclusión breve | Cumple | Diap. 6. |
| Una o dos evidencias principales | No cumple | 5 gráficos en las diap. 3 a 5 (P1-2). |
| 4 a 6 diapositivas | Cumple | 6. |
| Fuente bajo figuras, tablas y datos | Cumple | Todas las diapositivas con evidencia. |
| 16:9 y alto contraste | Parcial | 4:3 de la plantilla; alto contraste. |
| Declaración de uso de IA en el comentario de la entrega | Pendiente | Ver P1-3. |
| Nombre `MCDI508_ES4_Video_ApellidoNombre.mp4` | Pendiente | Sugerido: `MCDI508_ES4_Video_MoncadaRoberto.mp4`. |
| Rostro y voz propios, audio claro | No verificable | Depende de la grabación. |
| Plazo en Canvas | No verificable | La fecha se publica en Canvas. |

## 5. Cifras contrastadas con el informe y el notebook

Sin discrepancias.

| Dato en la presentación | Fuente |
|---|---|
| Silhouette k-Means 0,236; Ward 0,177; GMM esférico 0,198; GMM full 0,159 | Informe ES3, Tabla 3 |
| ARI ante submuestreo 0,99; 0,56; 0,92; 0,91 | Informe ES3, Tabla 3 |
| Perfiles: 32,9 %; 29,1 %; 23,4 %; 14,6 % | Informe ES3, Tabla 5 |
| J margen: óptima 4,79; Q-Learning 4,72; SARSA 4,69; regla experta 1,77; aleatoria 1,25 | Informe ES3, Tabla 6 y texto V.2 |
| 98 % del margen óptimo; 2,7 veces la regla experta | Informe ES3, resumen y V.2 |
| 29 vs 23 corridas de 30; regret 0,059 vs 0,135; Fisher p = 0,052 | Informe ES3, Tabla 6 |
| SARSA con menor regret en 6 de 7 escenarios | Informe ES3, V.2 (Tabla 7) |
| Estado 108 + IMPAGO y FUGA; R1 ≤ 5 %; R2 ≤ 3,82 %; α = 0,005; γ = 0,95; ε 1 a 0,05; 200.000 episodios; 30 semillas | Informe ES3, Tabla 1 |
| Acción cambia en 15,1; 13,9; 8,5 y 1,4 % por perfil; pérdida de valor 0,73 % y máx. 1,65 % | Notebook S2, §6.4 (tabla 19) |

## 6. Hallazgos priorizados

### P1. Afectan el puntaje

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P1-1 | **No se identifica la parte asignada ni la responsabilidad individual.** El instructivo pide identificar la sección presentada, su responsabilidad en el trabajo grupal y profundizar en ella; indica que no es necesario exponer todo el informe. La presentación cubre ambos componentes con el mismo peso. Riesgo: C.1 en Insuficiente o Deficiente. | Diap. 1 y 2; notas diap. 1 | Confirmar con el docente si se acepta una presentación general. Si no, declarar en la diap. 1 la parte presentada (por ejemplo, «Mi parte: estabilidad del perfil e integración entre rutas») y su responsabilidad, y profundizar en ella. |
| P1-2 | **Demasiadas evidencias para 5 minutos.** Hay 5 gráficos y 2 esquemas; el instructivo pide «una o dos figuras, tablas o métricas» y que se explique qué mide cada resultado y cómo se interpreta. Riesgo: interpretación descriptiva (C.4) y comunicación apresurada. | Diap. 3 a 5 | Elegir las dos evidencias principales (por ejemplo, ARI ante submuestreo y J margen/cumplimiento de R2) y dejar el resto como apoyo breve. |
| P1-3 | **Autoría y declaración de IA.** El guion es un borrador elaborado con IA; el instructivo exige que el guion y la exposición reflejen comprensión y autoría individual, y una declaración breve de uso de IA en la entrega. La presentación no la incluye. | Guion; entrega en Canvas | Adaptar el guion con tus palabras y pegar la declaración (borrador en el docx del guion) en el comentario de la entrega, con el uso real. |

### P2. Precisión y claridad

| # | Hallazgo | Ubicación | Qué hacer |
|---|---|---|---|
| P2-1 | Duración en el límite: 597 palabras equivalen a 5,0 min a 120 palabras/min. | Notas | Cronometrar. Recortar a ≤ 550 palabras o acelerar el cierre (diap. 6). |
| P2-2 | Términos sin explicar: «off-policy / on-policy», «λ · pérdida esperada», «prediction strength». | Diap. 4; notas | Definir en una frase cada uno o eliminarlos de la pantalla. |
| P2-3 | La conclusión dice «cuatro perfiles **estables**» y la limitación dice «segmentación **débil**»; la audiencia puede ver una contradicción. | Diap. 6 | Reformular: «cuatro perfiles repetibles (ARI 0,99), aunque con estructura débil (silhouette 0,24)». |
| P2-4 | «La acción cambia en 8–15 % de los clientes» omite que en Baja actividad es 1,4 %; la integración no tiene figura ni fuente de la tabla (notebook S2 §6.4). | Diap. 6 | Precisar: «8–15 % en tres de los cuatro perfiles (1,4 % en Baja actividad)». |
| P2-5 | Los parámetros del agente y los umbrales R1/R2 se enuncian sin su razón. | Diap. 4 | Agregar en voz alta: «R2 usa el castigo neto de 3,82 % de tarjetas de bancos de EE. UU. como referencia». |

### P3. Ajustes menores

- Formato 4:3 de la plantilla institucional; el instructivo sugiere 16:9.
- Las notas de las diap. 2 a 6 conservan el guion, pero ya no incluyen el tiempo sugerido ni los datos de apoyo de la versión anterior.
- Nombrar el video `MCDI508_ES4_Video_MoncadaRoberto.mp4`.

## 7. Pendientes que solo el autor puede confirmar

- La parte asignada por el equipo y validada por el docente (P1-1).
- Grabación con rostro y voz propios, audio claro y duración ≤ 5 minutos.
- Declaración de uso de IA, adjuntar el video o enlace con acceso del docente, y comprobar el registro del envío en Canvas.
