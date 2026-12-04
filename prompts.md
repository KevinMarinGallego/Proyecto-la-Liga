Bitácora: apartado 3 (Carga y validación)

Apartado: 3. Carga y validación
Momento: 3. Preparar la rama, el notebook y cargar los datos
Fecha: 02/12/2026
Herramienta de IA: Claude (Anthropic)

Estoy desarrollando el proyecto "La Liga" (análisis histórico de la Primera
División española) para la evidencia de análisis y reporte analítico. Ya tengo
un informe de diagnóstico de calidad de datos (informe_diagnostico.md) con los
hallazgos del dataset la_liga.csv: 26.558 partidos, 11 columnas, codificación
UTF-16, 3 registros de Pools inconsistentes y nombres de equipos con variantes.

Necesito completar el Momento 3: actualizar develop y crear la rama
feature/analytical-report, crear el notebook notebooks/analytical_report.ipynb
con encabezados Markdown por momento, importar pandas, matplotlib y seaborn,
cargar el dataset procesado con rutas relativas y validarlo con shape, dtypes
e info() contra el diccionario de datos.
Trabajo en Windows con PowerShell. Dame los pasos y el código.


Bitácora: apartado 4 (Análisis univariado)

Apartado: 4. Análisis univariado
Momento: 4
Fecha: 02/12/2026
Herramienta de IA: Claude (Anthropic)

Continúo el proyecto "La Liga" con el dataset procesado la_liga_clean.csv
(26.558 partidos, 11 columnas, cargado en df_liga). Para el Momento 4
(análisis univariado) necesito: medidas de tendencia central y dispersión
(describe, mediana, rango, cuartiles) para Home Goals, Away Goals,
Home Points y Away Points; frecuencias absolutas y relativas con
value_counts() y value_counts(normalize=True) para Pools y Home Team;
y una gráfica por variable según su tipo (histograma, barras), con título,
ejes con unidad y guardado con plt.savefig en reports/figures/ con nombres
en inglés. Dame el código y una plantilla de interpretación, sin inventar cifras.

Estos son los resultados reales de mi notebook:
Ayúdame a redactar una interpretación breve para cada resultado: qué muestra
el dato y por qué importa para mi pregunta analítica. Usa solo estas cifras.

MOMENTO #5
Subpreguntas

Las propongo derivadas de tu pregunta principal (ajústalas si ya tienes otras definidas):

¿Qué tan fuerte es la ventaja de local? (puntos por partido como local vs. visitante)
¿Cómo se asocian los goles a favor, en contra y la diferencia de goles con los puntos por partido y la posición final?
¿Qué equipos han dominado La Liga y en qué épocas?


Bitácora: apartados 5, 6 y 11

Apartado 5. Análisis bivariado
Momento: 5 | Fecha: 02/12/2026 | Herramienta de IA: Claude (Anthropic)

Prompt utilizado:

Continúo el proyecto "La Liga" con el dataset procesado la_liga_clean.csv
(26.558 partidos, 1929-2023, cargado en df_liga) y ya hice el análisis
univariado. Mi pregunta analítica es: ¿qué relación tienen los goles a favor,
los goles en contra y el rendimiento como local y visitante con los puntos
por partido y la posición final de los equipos en cada temporada, y qué
equipos han dominado históricamente y en qué épocas?
Para el Momento 5 necesito: construir una tabla de clasificación por temporada
y equipo (puntos, goles, diferencia de goles, puntos por partido y posición,
homogeneizando el sistema de 2 a 3 puntos), responder subpreguntas con
groupby/agg/pivot_table, calcular correlaciones, y hacer diagrama de dispersión,
boxplot por categoría y gráfico de líneas en el tiempo, guardados en
reports/figures/ con nombres en inglés. También identificar valores atípicos y,
opcionalmente, una prueba de hipótesis. Dame el código sin inventar cifras.

Revisa mi plan de visualizaciones: tengo 6 figuras de 3 tipos (histograma,
barras, dispersión, boxplot y líneas). Cada una debe tener título, ejes con
etiqueta y unidad, leyenda cuando aplique y guardado con plt.savefig.
Dime si alguna incumple los requisitos y cómo corregirla. Aquí está el código:
[pega tu código de las figuras]

Bitácora: apartado 7 (Hallazgos)

Apartado: 7. Hallazgos
Momento: 6
Fecha: 02/12/2026
Herramienta de IA: Claude (Anthropic)

Prompt utilizado (ejecútalo con tus salidas pegadas, no con texto de relleno):


Estos son los resultados reales de mi notebook del proyecto "La Liga":
[pega aquí la salida de la celda de cifras clave]
Mi pregunta analítica es: ¿qué relación tienen los goles a favor, los goles en
contra y el rendimiento como local y visitante con los puntos por partido y la
posición final de los equipos en cada temporada, y qué equipos han dominado
históricamente y en qué épocas?
Mis subpreguntas son: [pega las 3 subpreguntas]
Con base SOLO en estas cifras: (1) responde cada subpregunta, (2) responde la
pregunta principal en un párrafo citando los valores, (3) redacta 3 a 5
hallazgos con qué se encontró, evidencia e implicación, (4) propón al menos 3
recomendaciones accionables derivadas de los hallazgos, y (5) lista las
limitaciones y próximos pasos. No inventes cifras ni uses datos que no te di.
Si algo no se puede concluir con estos resultados, dímelo.