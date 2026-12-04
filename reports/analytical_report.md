# Informe analítico: La Liga

**Proyecto:** La Liga (análisis histórico de la Primera División española)
**Aprendiz:** Kevin
**Ficha:** [PENDIENTE: número de ficha]
**Código de la evidencia:** [PENDIENTE: código de esta evidencia]
**Fecha:** 02/12/2026

---

## 1. Resumen ejecutivo

**Pregunta:** ¿Qué relación tienen los goles a favor, los goles en contra y el rendimiento como local y como visitante con los puntos por partido y la posición final de los equipos en cada temporada, y qué equipos han dominado históricamente La Liga y en qué épocas?

**Respuesta:** la diferencia de goles por partido es la variable más asociada al rendimiento (correlación de 0,924 con los puntos por partido y de -0,809 con la posición final). Jugar de local aporta en promedio 1,033 puntos por partido más que jugar de visitante, y en el 97,0 % de las temporadas de cada equipo el rendimiento como local fue superior. En el dominio histórico, Real Madrid encabeza la clasificación calculada con 35 temporadas en la primera posición. [PENDIENTE: completar con las épocas de dominio de otros equipos, según la tabla por década.]

**Recomendaciones principales:** comparar equipos con puntos por partido y diferencia de goles por partido, analizar siempre por separado el rendimiento de local y de visitante, y enriquecer el dataset con variables explicativas antes de buscar causas.

## 2. Contexto y pregunta analítica

La Primera División española acumula casi un siglo de resultados. El propósito del proyecto es describir qué características de rendimiento deportivo se asocian con la puntuación y la posición final de los equipos, e identificar a los equipos dominantes por época.

**Subpreguntas:**

1. ¿Qué tan fuerte es la ventaja de jugar como local?
2. ¿Cómo se asocian los goles a favor, los goles en contra y la diferencia de goles con los puntos por partido y la posición final?
3. ¿Qué equipos han dominado La Liga y en qué épocas?

**Tipo de análisis:** descriptivo y exploratorio, con relaciones bivariadas. Los resultados son **asociaciones**, no relaciones causales, porque el dataset solo contiene variables de rendimiento deportivo.

## 3. Datos

**Fuente:** `data/raw/la_liga.csv`. [PENDIENTE: indicar la fuente de descarga (sitio y URL) y evaluar su confiabilidad.]

**Estructura:** un registro por partido de la Primera División, de 1929 a 2023, con 26.558 filas y 11 columnas, sin valores nulos ni duplicados. El archivo está codificado en UTF-16.

**Diccionario de datos:**

| Variable | Descripción |
|---|---|
| `Season` | Temporada (año numérico) |
| `Game` | Número de jornada |
| `Score` | Marcador en texto (por ejemplo `2-3`) |
| `Teams` | Enfrentamiento en texto (`Local - Visitante`) |
| `Home Team` / `Away Team` | Equipo local y equipo visitante |
| `Home Goals` / `Away Goals` | Goles del local y del visitante |
| `Home Points` / `Away Points` | Puntos obtenidos por cada equipo en el partido |
| `Pools` | Resultado de quiniela: `1` gana local, `X` empate, `2` gana visitante |

**Preparación y limpieza** (a partir del diagnóstico de calidad de la actividad anterior):

- Carga con `encoding="utf-16"`.
- Recalculo de `Pools` desde los goles, lo que corrigió 3 registros inconsistentes.
- Unificación de `Deportivo Alavés` con `Alavés` y de `Real Sociedad` con `R. Sociedad`, que quedan en 63 equipos únicos.
- Construcción de una tabla de clasificación por temporada y equipo (partidos, puntos, goles a favor y en contra, diferencia de goles, puntos por partido y posición).
- Homogeneización a 3 puntos por victoria (`PPP3`) para comparar épocas, ya que hasta 1995 la victoria valía 2 puntos.
- Se documentan las temporadas 1937, 1938 y 1939 como ausentes, sin imputar valores.

## 4. Metodología

- **Herramientas:** Python, pandas (agrupaciones, tablas dinámicas y estadísticas descriptivas), Matplotlib y Seaborn (visualizaciones), SciPy [PENDIENTE: solo si realizó la prueba de hipótesis].
- **Medidas estadísticas:** media, mediana, desviación estándar, rango y cuartiles; frecuencias absolutas y relativas; correlación de Pearson; método del rango intercuartílico para valores atípicos.
- **Posición final:** se ordenó cada temporada por puntos oficiales de la época, diferencia de goles y goles a favor. No se aplicó el desempate por enfrentamiento directo.
- **Uso de la inteligencia artificial:** se utilizó Claude (Anthropic) como asistente para estructurar el flujo de trabajo, proponer código en pandas y Matplotlib, y redactar interpretaciones a partir de los resultados reales del notebook. Las salidas del código fueron ejecutadas y verificadas por el aprendiz, y cada interacción quedó registrada en la bitácora `prompts.md`.

## 5. Resultados

### 5.1 Análisis univariado

[PENDIENTE: insertar las cifras de `describe()` de goles y puntos (Momento 4) y la interpretación de cada una.]

La distribución de resultados de los partidos fue: gana local 54,5 %, empate 23,9 % y gana visitante 21,5 %.

![Figura 1. Distribución de goles del local y del visitante por partido](figures/goals_distribution_home_away.png)

*Figura 1. Distribución de goles por partido.* [PENDIENTE: interpretación.]

![Figura 2. Distribución de resultados de los partidos](figures/match_results_distribution.png)

*Figura 2. Resultados de los partidos (1929-2023).* El local gana más de la mitad de los partidos, más del doble que el visitante.

![Figura 3. Equipos con más partidos como local](figures/top_home_teams.png)

*Figura 3. Equipos con más partidos como local.* [PENDIENTE: interpretación.]

### 5.2 Análisis bivariado y por segmentos

**Ventaja de local.** Los equipos obtuvieron en promedio 1,900 puntos por partido como locales (mediana 1,895; desviación estándar 0,472) y 0,867 como visitantes (mediana 0,800; desviación estándar 0,458). La diferencia media por equipo y temporada es de 1,033 puntos por partido, y en el 97,0 % de los casos el equipo sumó más puntos por partido de local que de visitante.

![Figura 4. Puntos por partido según localía](figures/points_per_game_by_venue.png)

*Figura 4. Puntos por partido según localía.* [PENDIENTE: interpretación a partir del boxplot.]

**Correlaciones (Pearson)** entre variables por partido, a nivel de equipo y temporada:

| | GF_pp | GA_pp | DG_pp | PPP3 | Posición |
|---|---|---|---|---|---|
| GF_pp | 1,000 | 0,101 | 0,723 | 0,705 | -0,692 |
| GA_pp | 0,101 | 1,000 | -0,614 | -0,525 | 0,375 |
| DG_pp | 0,723 | -0,614 | 1,000 | 0,924 | -0,809 |
| PPP3 | 0,705 | -0,525 | 0,924 | 1,000 | -0,894 |
| Posición | -0,692 | 0,375 | -0,809 | -0,894 | 1,000 |

![Figura 5. Diferencia de goles y puntos por partido](figures/goal_diff_vs_points_per_game.png)

*Figura 5. Diagrama de dispersión de la diferencia de goles por partido contra los puntos por partido.* [PENDIENTE: interpretación.]

**Evolución en el tiempo.**

![Figura 6. Goles promedio por partido por temporada](figures/avg_goals_by_season.png)

*Figura 6. Goles promedio por partido en cada temporada.* [PENDIENTE: pegar los valores de la salida "Goles por época" e interpretar. Nota: la línea une 1936 con 1940 por la ausencia de 1937 a 1939.]

**Dominio histórico.** Real Madrid acumula 35 temporadas en la primera posición de la clasificación calculada. [PENDIENTE: pegar la lista completa de títulos por equipo y la tabla por década, e interpretar las épocas.]

**Valores atípicos.** [PENDIENTE: cantidad de atípicos y su efecto en los resultados.]

## 6. Respuesta a la pregunta analítica y hallazgos clave

**Respuesta (borrador, a completar con el dominio histórico).** Los datos muestran que el rendimiento de un equipo en una temporada se asocia sobre todo con su diferencia de goles. La correlación de la diferencia de goles por partido con los puntos por partido es de 0,924 y con la posición final de -0,809; los goles a favor (0,705 con los puntos) y los goles en contra (-0,525) también se asocian, pero con menos fuerza. Además, jugar de local se asocia con 1,900 puntos por partido frente a 0,867 de visitante. [PENDIENTE: cerrar con la respuesta sobre qué equipos dominaron y en qué épocas.]

**Hallazgo 1: la localía pesa mucho.**
- *Qué se encontró:* los equipos suman 1,900 puntos por partido como locales y 0,867 como visitantes.
- *Evidencia:* diferencia media de 1,033 puntos por partido, a favor del local en el 97,0 % de los equipos-temporada; el local gana el 54,5 % de los partidos y el visitante el 21,5 %.
- *Implicación:* cualquier comparación entre equipos debe considerar cuántos partidos se jugaron de local y de visitante, y conviene analizar ambos contextos por separado.

**Hallazgo 2: la diferencia de goles es el indicador más asociado al rendimiento.**
- *Qué se encontró:* la diferencia de goles por partido tiene la correlación más alta con los puntos por partido.
- *Evidencia:* 0,924 con los puntos por partido y -0,809 con la posición (el signo negativo indica que a mayor diferencia de goles, mejor posición, que es un número menor).
- *Implicación:* es una métrica resumen útil para comparar equipos y temporadas.

**Hallazgo 3: atacar y defender aportan por separado.**
- *Qué se encontró:* los goles a favor y los goles en contra casi no están correlacionados entre sí (0,101), pero ambos se asocian con los puntos.
- *Evidencia:* 0,705 de los goles a favor y -0,525 de los goles en contra con los puntos por partido.
- *Implicación:* en los datos, el ataque se asocia algo más con los puntos que la defensa, aunque ambos contribuyen. No implica causalidad.

**Hallazgo 4: dominio histórico.** [PENDIENTE: redactar con los resultados de campeones por equipo y década.]

## 7. Recomendaciones

1. **Comparar equipos con puntos por partido (`PPP3`) y diferencia de goles por partido**, y no con puntos totales, porque los torneos tienen tamaños distintos y el sistema de puntos cambió en 1996 (Hallazgo 2).
2. **Analizar el rendimiento de local y de visitante por separado** en cualquier evaluación de equipos, dada la brecha de 1,033 puntos por partido (Hallazgo 1).
3. **Usar la diferencia de goles como indicador resumen** en tableros o informes de seguimiento, complementada con goles a favor y en contra para distinguir el perfil ofensivo del defensivo (Hallazgos 2 y 3).
4. **Ampliar el dataset con variables explicativas** (por ejemplo, plantilla, presupuesto o resultados del enfrentamiento directo) antes de intentar explicar causas del rendimiento.

## 8. Limitaciones y próximos pasos

**Limitaciones:**

- **Cobertura y período:** no hay datos de 1937, 1938 y 1939, y el análisis solo cubre hasta 2023.
- **Variables faltantes:** solo hay goles, puntos, equipos, temporada y jornada; no se pueden estudiar causas, solo asociaciones.
- **Posición final calculada:** se obtuvo de los partidos, sin el desempate por enfrentamiento directo, por lo que puede diferir de la tabla oficial en casos de empate a puntos. Además, la posición depende del número de equipos de cada torneo, que cambió con el tiempo, y no se normalizó.
- **Correlaciones:** la alta correlación entre diferencia de goles y puntos es esperable, porque ambas se derivan de los mismos resultados; no es una relación independiente.
- **Calidad de datos:** persisten por verificar los pares de nombres posiblemente distintos (`Almería`/`Almeria AD`, `Málaga`/`CD Málaga`, `Burgos`/`Real Burgos CF`) frente a una fuente externa.

**Próximos pasos:** validar la tabla de posiciones con una fuente externa, incorporar variables explicativas, normalizar la posición por tamaño del torneo y probar modelos que controlen la localía y la época.

## 9. Referencias

Anthropic. (2026). *Claude* [Modelo de lenguaje de gran tamaño]. https://claude.ai

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*, 56-61.

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021

[PENDIENTE: referencia APA 7 de la fuente del dataset `la_liga.csv` y de la guía didáctica o material «Análisis estadístico de datos» si lo consultó.]
