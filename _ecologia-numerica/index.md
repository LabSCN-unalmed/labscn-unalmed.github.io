---
layout: curso
title: 'Ecología Numérica'
curso: 'ecologia-numerica'
order: 0
---

Los tutoriales de las 28 sesiones están en la página de [Tutoriales](/ecologia-numerica/tutoriales.html).

## Descripción del curso

Curso de posgrado de un semestre de 16 semanas, con dos sesiones de 2 horas por semana: 28 sesiones de clase, que combinan teoría y taller en R, y 4 de exposición (64 horas en total), que enseña a describir, comparar y explicar comunidades y ambientes con métodos multivariados. Sigue el orden de *Numerical Ecology* (Legendre y Legendre, 2012) y lo lleva a la práctica con *Numerical Ecology with R* (Borcard, Gillet y Legendre, 2018) y Multivariate Analysis of Ecological Data with ade4 (Thioulouse et al., 2018).

**Público.** Estudiantes de maestría y doctorado en Ingeniería Forestal, Bosques y Conservación, Biología, Geomorfología y Suelos. Los grupos suelen ser de hasta diez estudiantes.

**Prerrequisitos.** Ninguno en estadística más allá de un curso de pregrado. El curso dedica las primeras 7 sesiones (semanas 1 a 4) a nivelar: R desde cero, estadística descriptiva, pruebas por permutación y una introducción visual al álgebra de matrices.

**Idea central.** Cada método se presenta como respuesta a una pregunta ecológica (¿qué tan distintos son estos sitios?, ¿qué gradiente ordena estas especies?, ¿cuánto explica el suelo y cuánto el espacio?), no como una fórmula aislada.

## Objetivos de aprendizaje

Al terminar el curso, cada estudiante podrá:

1. Organizar datos de campo en matrices de sitios × especies y sitios × variables ambientales, y explorarlos en R dentro de Positron.
2. Elegir una transformación y un coeficiente de semejanza adecuados al tipo de dato (abundancias, presencia-ausencia, variables de suelo o de relieve) y justificar la elección.
3. Calcular e interpretar diversidad alfa, beta y gamma.
4. Agrupar sitios con análisis de conglomerados y decidir cuántos grupos sostienen los datos.
5. Ordenar sitios y especies (PCA, CA, PCoA, NMDS) e interpretar los gráficos sin sobreinterpretarlos.
6. Relacionar comunidades con el ambiente mediante RDA, CCA, PERMANOVA y partición de la variación.
7. Detectar y modelar estructura temporal y espacial con correlogramas, periodogramas y mapas de eigenvectores de Moran (dbMEM).
8. Redactar resultados y decisiones analíticas de forma reproducible en Quarto.

## Metodología

Cada sesión tiene un tutorial en Quarto (`.qmd`) que se abre y ejecuta en Positron. El tutorial sigue siempre la misma secuencia: pregunta ecológica, intuición con un dibujo o un ejemplo de 5 sitios, código comentado, salida, e interpretación guiada.

**Ejercicios resistentes a la IA.** El objetivo no es prohibir la IA sino exigir lo que ella no puede hacer por el estudiante: conocer sus datos, decidir y defender.

- **Datos propios o personalizados.** Cada estudiante trabaja con datos de su tesis o con un subconjunto generado a partir de su número de documento (`set.seed()`), de modo que no hay dos respuestas iguales.
- **Predecir antes de ejecutar.** Antes de correr una celda, el estudiante escribe qué espera ver (por ejemplo, qué sitios quedarán juntos en el dendrograma) y después explica la diferencia.
- **Bitácora de decisiones.** Cada análisis registra por qué se eligió esa transformación, esa distancia o ese número de grupos, y qué pasa si se cambia.
- **Análisis con errores.** Se entregan análisis hechos mal a propósito (Euclidiana sobre abundancias, NMDS con estrés alto) para que el estudiante los detecte y corrija.
- **Defensa oral corta.** Cinco minutos por entrega, en los que el estudiante explica un gráfico propio y responde una pregunta sobre un cambio de parámetro.
- **Conexión con el terreno.** Las preguntas de interpretación piden vincular el resultado con lo que el estudiante sabe del bosque, la cuenca o el suelo que estudia.

## Cronograma

El semestre tiene 16 semanas y 32 sesiones: 28 de clase (1 a 28) y 4 de exposición (E1 a E4). Las de exposición van justo después de cada entrega grande, para que el grupo presente con el trabajo reciente.

Las 28 sesiones de clase forman siete módulos: herramientas y estadística de base (1 a 7), diversidad y semejanza (8 a 11), clasificación (12 y 13), ordenación (14 a 17), análisis canónico (18 a 23), series de tiempo (24 y 25) y espacio (26 y 27). La sesión 28 es la sustentación del proyecto final. El tema de cada sesión enlaza a su tutorial. L&L es la sección de Legendre y Legendre (2012); NEwR, la de Borcard, Gillet y Legendre (2018, 2.ª ed.); TEA, la de Thioulouse et al. (2018), el libro de `ade4`.

<div class="table-responsive" markdown="1">

| Sem. | Ses. | Tema | L&L | NEwR | TEA | Tutorial y datos | Entrega |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | [R, Positron y Quarto; proyectos reproducibles](/ecologia-numerica/tutoriales/sesion01-r-positron-quarto.html) | 1.7 | 1 | 1 | Primer proyecto en Positron con `peces.csv` (Doubs) | — |
| 1 | 2 | [La matriz ecológica: sitios, especies, ambiente; exploración](/ecologia-numerica/tutoriales/sesion02-matriz-ecologica.html) | 1.0, 2.1 | 2.2.1 a 2.2.3 | 2 | Explorar peces, ambientales y localidades del Doubs | — |
| 2 | 3 | [Distribuciones, descriptivos y datos faltantes](/ecologia-numerica/tutoriales/sesion03-descriptivos-faltantes.html) | 1.6, 4.1 | 2.2.5 | 2.4.7 | Variables ambientales del Doubs y química de suelos (`varechem`) | — |
| 2 | 4 | [Transformaciones y estandarización](/ecologia-numerica/tutoriales/sesion04-transformaciones.html) | 1.5 | 2.2.4, 3.5 | 2.4.8 | Log, raíz y Hellinger sobre los peces del Doubs | Taller 1 |
| 3 | 5 | [Media, varianza y pruebas de hipótesis por permutación](/ecologia-numerica/tutoriales/sesion05-permutacion.html) | 1.2 | — | A.3 a A.5 | Escribir una prueba por permutación a mano | — |
| 3 | 6 | [Correlación, regresión simple y múltiple](/ecologia-numerica/tutoriales/sesion06-correlacion-regresion.html) | 4.2, 10.3 | — | A.5, A.6, A.8 | Oxígeno contra distancia a la fuente (Doubs) | — |
| 4 | 7 | [Álgebra de matrices visual: distancias, valores y vectores propios; el esquema de dualidad](/ecologia-numerica/tutoriales/sesion07-algebra-matrices.html) | 2.2 a 2.11 | 5.2, 5.7 | 3, A.1, A.2 | Eigen en 2D con cinco sitios del Doubs; anatomía de un objeto `dudi` | — |
| 4 | 8 | [Diversidad alfa y números de Hill](/ecologia-numerica/tutoriales/sesion08-diversidad-alfa-hill.html) | 6.5 | 8.2 | — | Árboles de Barro Colorado (`BCI`) | — |
| 5 | 9 | [Rarefacción; diversidad beta y gamma; LCBD y partición de la beta](/ecologia-numerica/tutoriales/sesion09-rarefaccion-beta-lcbd.html) | 6.5, 14.6 | 8.3, 8.4 | 14 | `BCI` con `iNEXT`; LCBD a lo largo del Doubs | Taller 2 |
| 5 | 10 | [Semejanza entre comunidades: el problema del doble cero; Jaccard, Bray-Curtis, Hellinger](/ecologia-numerica/tutoriales/sesion10-semejanza-doble-cero.html) | 7 | 3.2, 3.3.1, 3.3.2 | — | Doubs y dunas (`dune`) | — |
| 6 | 11 | [Semejanza con variables ambientales y mixtas: Euclidiana, Gower; modo R](/ecologia-numerica/tutoriales/sesion11-semejanza-ambiental-gower.html) | 7 | 3.3.3 a 3.3.5, 3.4 | — | `varechem` y `dune.env` | Trabajo 1 |
| 6 | **E1** | **Exposición del Trabajo 1** | — | — | — | Individual o en grupos de 2 o 3; unos 100 min en total | — |
| 7 | 12 | [Agrupamiento jerárquico y correlación cofenética](/ecologia-numerica/tutoriales/sesion12-agrupamiento-jerarquico.html) | 8.1 a 8.5 | 4.3 a 4.7 | — | Dendrogramas de los sitios del Doubs | — |
| 7 | 13 | [k-medias, PAM, número de grupos y especies indicadoras](/ecologia-numerica/tutoriales/sesion13-kmedias-especies-indicadoras.html) | 8.8, 8.12 a 8.14 | 4.8, 4.9, 4.11 | — | Doubs con `cluster` e `indicspecies` | Taller 3 |
| 8 | 14 | [PCA normado sobre variables ambientales; ACM y Hill-Smith para variables mixtas](/ecologia-numerica/tutoriales/sesion14-pca-acm-hillsmith.html) | 9.1 | 5.3, 5.4.5 | 5 | Ambientales del Doubs con `dudi.pca`; `dune.env` con `dudi.hillsmith` | — |
| 8 | 15 | [CA, efecto arco y DCA](/ecologia-numerica/tutoriales/sesion15-ca-arco-dca.html) | 9.2 | 5.4 | 6.2 | Peces del Doubs con `cca` y `dudi.coa` | — |
| 9 | 16 | [PCA centrado y PCoA sobre especies](/ecologia-numerica/tutoriales/sesion16-pca-centrado-pcoa.html) | 9.3 | 5.3.3, 5.5 | 6.3 a 6.5 | Doubs con Bray-Curtis | Taller 4 |
| 9 | 17 | [NMDS y evaluación del estrés; PCoA o NMDS](/ecologia-numerica/tutoriales/sesion17-nmds-estres.html) | 9.4 | 5.6 | — | `dune` y Doubs con `metaMDS` | Trabajo 2 |
| 10 | **E2** | **Exposición del Trabajo 2** | — | — | — | Individual o en grupos de 2 o 3; unos 100 min en total | — |
| 10 | 18 | [Análisis de redundancia (RDA) y pruebas por permutación](/ecologia-numerica/tutoriales/sesion18-rda.html) | 11.1 | 6.2, 6.3.1 a 6.3.2.4 | 8.4.1 | Doubs con `rda` y `anova.cca` | — |
| 11 | 19 | [RDA parcial, selección de variables y partición de la variación](/ecologia-numerica/tutoriales/sesion19-rda-parcial-particion.html) | 10.3, 11.1 | 6.3.2.5, 6.3.2.6, 6.3.2.8 | — | Doubs: química del agua contra fisiografía con `ordiR2step` y `varpart` | Propuesta del proyecto |
| 11 | 20 | [db-RDA y relaciones no lineales en RDA](/ecologia-numerica/tutoriales/sesion20-db-rda.html) | 11.1, 11.6 | 6.3.2.10, 6.3.3 | — | Líquenes y suelos (`varespec`, `varechem`) | — |
| 12 | 21 | [Análisis de correspondencias canónicas (CCA)](/ecologia-numerica/tutoriales/sesion21-cca.html) | 11.2 | 6.4 | 8.2, 8.4.2 | Doubs: comparación con la RDA | — |
| 12 | 22 | [Grupos de sitios: análisis inter e intraclases, PERMANOVA y dispersión](/ecologia-numerica/tutoriales/sesion22-grupos-permanova.html) | 11.6 | 6.3.2.9 | 7 | `meaudret` (sitios × estaciones) con `bca` y `wca`; `dune` con `adonis2` y `betadisper` | Taller 5 |
| 13 | 23 | [Análisis simétricos (co-inercia, Procrustes) y rasgos de especies (cuarta esquina, RLQ)](/ecologia-numerica/tutoriales/sesion23-coinercia-rlq.html) | 10.6, 11.5 | 6.9, 6.11 | 8.3, 11 | Doubs con `coinertia`; plantas alpinas (`aravo`) con `rlq` y `fourthcorner` | — |
| 13 | 24 | [Series ecológicas: tendencia, filtros y autocorrelación temporal](/ecologia-numerica/tutoriales/sesion24-tendencia-autocorrelacion.html) | 12.1 a 12.3 | — | — | Índice ONI del ENSO, 1950 a 2016 (`ENSO.xlsx`) | — |
| 14 | 25 | [Periodicidad y discontinuidades: periodograma, espectro, agrupamiento secuencial](/ecologia-numerica/tutoriales/sesion25-periodicidad-discontinuidades.html) | 12.4 a 12.6 | 4.14 | — | Oferta hídrica diaria de cuencas de Manizales | Avance del proyecto |
| 14 | **E3** | **Defensas orales de los talleres 1 a 5** | — | — | — | Cada estudiante o grupo defiende dos talleres elegidos por sorteo; unos 50 min por taller | — |
| 15 | 26 | [Pesos espaciales, autocorrelación, correlogramas (Moran y Mantel) y superficies de tendencia](/ecologia-numerica/tutoriales/sesion26-autocorrelacion-espacial.html) | 13.1 | 7.2, 7.3 | 12.2 a 12.4 | Ácaros oribátidos (`mite`) | — |
| 15 | 27 | [dbMEM, MULTISPATI y partición espacio-ambiente](/ecologia-numerica/tutoriales/sesion27-dbmem-multispati-particion.html) | 14.1, 14.6 | 7.4 | 12.5 | `mite` y Doubs con `adespatial` | Taller 6 |
| 16 | **E4** | **Defensa oral del taller 6 y ensayo de la sustentación** | — | — | — | 50 min de defensas; el resto, ensayo con retroalimentación | — |
| 16 | 28 | [Sustentación del proyecto final](/ecologia-numerica/tutoriales/sesion28-sustentacion-proyecto.html) | — | — | — | Datos propios, individual o en grupos de 2 o 3; 11 min por persona (unos 110 min con diez estudiantes) | Entrega final |
{: .table .table-condensed .table-striped .text-left}

</div>

Los tiempos suponen diez estudiantes. Defender un trabajo o la entrega final toma una sesión entera, y en una sesión caben dos defensas de taller. Con cuatro sesiones de exposición no alcanza para defender los seis talleres por separado, así que E3 usa un sorteo: cada estudiante defiende dos de los talleres 1 a 5, y el docente decide cuáles al empezar la sesión. La sustentación final va en la sesión 28, la última del semestre.

Mantel y Procrustes no tienen sesión propia. NEwR (2018) solo usa la prueba de Mantel en forma de correlograma (sesión 26), y Legendre, Fortin y Borcard (2015) recomiendan no usarla para relacionar datos con el espacio. Procrustes se ve en la sesión 23, junto a la co-inercia.

El apéndice A de TEA (“A Euclidean Viewpoint on Statistics”) sirve de puente para la nivelación. Presenta media, varianza, correlación y regresión como longitudes, ángulos y proyecciones, justo la geometría que después usan la PCA y la RDA.

Quedan como lecturas opcionales los árboles de regresión multivariada (NEwR 4.12), el agrupamiento difuso (NEwR 4.15), la diversidad funcional (NEwR 8.5) y los métodos de k-tablas de TEA (caps. 9 y 10: análisis triádico parcial, STATIS, STATICO). Las k-tablas son útiles para proyectos con monitoreo repetido, por ejemplo parcelas medidas en varios años.

## Evaluación

Los pesos son: talleres 20 %, trabajos 30 % y proyecto final 50 %. Las entregas quedan ubicadas en el cronograma.

<div class="table-responsive" markdown="1">

| Componente | Peso | Entrega | Exposición | Modalidad | Qué se evalúa |
| --- | --- | --- | --- | --- | --- |
| Talleres 1 a 6 | 20 % | Sesiones 4, 9, 13, 16, 22 y 27 | E3 (dos de los talleres 1 a 5, por sorteo) y E4 (taller 6) | Individual o en grupos de 2 o 3 | Uso de la técnica (40 %), interpretación ecológica (40 %), reproducibilidad (20 %) |
| Trabajo 1 | 15 % | Sesión 11 | E1 | Individual o en grupos de 2 o 3 | Exploración, transformaciones y justificación metodológica |
| Trabajo 2 | 15 % | Sesión 17 | E2 | Individual o en grupos de 2 o 3 | Agrupamiento y ordenación no restringida, con comparación e interpretación |
| Propuesta del proyecto | 10 % | Sesión 19 | — | Individual o en grupos de 2 o 3 | Pregunta ecológica, datos, plan y decisiones iniciales |
| Avance del proyecto | 15 % | Sesión 25 | Ensayo en E4 | Individual o en grupos de 2 o 3 | Exploración, elección de transformaciones y distancias, resultados preliminares |
| Entrega final y sustentación | 25 % | Sesión 28 | Sesión 28 | Individual o en grupos de 2 o 3 | Análisis completo (canónico, temporal o espacial si aplica), discusión, limitaciones, reproducibilidad |
{: .table .table-condensed .table-striped .text-left}

</div>

En los trabajos en grupo, cada integrante responde preguntas durante la exposición, y esa parte de la nota es individual. En los trabajos 1 y 2, el 80 % de la nota corresponde al informe y el 20 % a la defensa. En la entrega final, el 70 % corresponde al informe y el 30 % a la sustentación.

Los elementos resistentes a la IA van dentro de estos componentes y no suman peso aparte. La predicción previa y la bitácora de decisiones entran en la nota de cada taller. Además rige la [política de uso de IA](#politica-ia): un anexo de IA en cada entrega, y la posibilidad de pedir defensa oral o replicación en vivo.

## Política de reproducibilidad (obligatoria)

Toda entrega debe incluir:

1. Archivo `.qmd` o `.Rmd` (ejecutable) con narrativa.
2. Script(s) `.R` (si aplica) con funciones y flujo limpio.
3. Carpeta `/data` (o link) y descripción de origen de datos.
4. Semilla cuando aplique, y reporte de `sessionInfo()`.
5. Informe en formato HTML o pdf de acuerdo a los requerimientos específicos de la tarea o trabajo.

## Política de uso de IA (permitido con declaración y trazabilidad)
{: #politica-ia}

Se permite el uso de herramientas de IA **solo** como apoyo (sintaxis, explicación de errores, sugerencias de visualización), bajo estas reglas:

- Debe incluirse un **Anexo de IA** al final del reporte con:
  - herramienta usada,
  - prompts relevantes,
  - qué partes influyó y cómo verificaste el resultado.
- Está prohibido entregar resultados sin entendimiento: el docente puede solicitar **defensa oral** o **replicación en vivo** de cualquier sección.

## Software, paquetes y datos

**Entorno.** R (versión 4.4 o posterior) en Positron, con tutoriales en Quarto publicados en el sitio del laboratorio.

<div class="table-responsive" markdown="1">

| Uso | Paquetes |
| --- | --- |
| Manejo y gráficos | `tidyverse`, `ggplot2`, `patchwork` |
| Diversidad, distancias, ordenación y análisis canónico | `vegan` como eje; `ade4` y `adegraphics` para el esquema de dualidad, Hill-Smith, análisis inter e intraclases, co-inercia y RLQ; `iNEXT` |
| Clasificación | `cluster`, `indicspecies`, `NbClust` |
| Análisis espacial | `adespatial`, `spdep`, `sf` |
| Reproducibilidad | `quarto`, `renv` |
{: .table .table-condensed .table-striped .text-left}

</div>

**Datos.** La recomendación es usar un conjunto como hilo conductor y conjuntos específicos solo donde el Doubs no alcanza. Repetir el mismo río en casi todo el curso deja que el estudiante vea cómo cada método cuenta una parte distinta de la misma historia.

<div class="table-responsive" markdown="1">

| Tema | Conjunto | Por qué este |
| --- | --- | --- |
| Hilo conductor (sesiones 1 a 22) | Río Doubs: `peces.csv`, `ambientales.csv`, `localidades.csv`, ya publicados en el sitio | 30 sitios con peces, ambiente y coordenadas; es el ejemplo de NEwR, así que las lecturas coinciden con las clases |
| Diversidad | `BCI` (vegan): 50 parcelas de bosque tropical en Barro Colorado | Bosque neotropical, cercano a los intereses de Ingeniería Forestal |
| Suelos y variables mixtas | `varespec` y `varechem` (vegan); `dune` y `dune.env` | Química de suelos real y variables categóricas de manejo para Gower y PERMANOVA |
| Series de tiempo | `ENSO.xlsx` (índice ONI 1950 a 2016) y oferta hídrica diaria de cuencas de Manizales, ambos ya en el sitio | Ciclos conocidos para el periodograma y una serie local con cambios bruscos |
| Espacio | `mite` (vegan): 70 núcleos de musgo con ácaros, ambiente y coordenadas | Es el ejemplo estándar de dbMEM y partición espacio-ambiente |
| Proyecto final | Datos propios del estudiante | Pregunta y contexto que ninguna IA conoce |
{: .table .table-condensed .table-striped .text-left}

</div>

Como el Doubs está resuelto en NEwR y en internet, los talleres usan un subconjunto distinto por estudiante (sitios o especies elegidos con `set.seed()` y su número de documento) y preguntas de interpretación sobre ese subconjunto.

Dos conjuntos de `ade4` completan la lista. `meaudret` (sitios × estaciones en un río) se usa para el análisis inter e intraclases en la sesión 22, y `aravo` (plantas alpinas con rasgos) para RLQ y cuarta esquina en la sesión 23. TEA también trabaja con el Doubs, así que los tres libros comparten el hilo conductor.

**Instalación.**

- Lenguaje estadístico [R](https://cran.r-project.org/bin/windows/base/).
- Interfaz de usuario [Positrón](https://positron.posit.co/download.html).
- Sistema de publicación técnica y científica [Quarto](https://quarto.org/docs/get-started/).
- Interfaz tradicional de R - [RStudio](https://posit.co/download/rstudio-desktop/).

## Bibliografía

**Básica**

- Legendre, P. y Legendre, L. (2012). *Numerical Ecology*, 3.ª ed. Developments in Environmental Modelling 24. Elsevier.
- Borcard, D., Gillet, F. y Legendre, P. (2018). *Numerical Ecology with R*, 2.ª ed. Springer.
- Thioulouse, J., Dray, S., Dufour, A.-B., Siberchicot, A., Jombart, T. y Pavoine, S. (2018). *Multivariate Analysis of Ecological Data with ade4*. Springer. [doi:10.1007/978-1-4939-8850-1](https://doi.org/10.1007/978-1-4939-8850-1)

**Complementaria**

- Oksanen, J. et al. Documentación y viñetas del paquete `vegan` (CRAN).
- Anderson, M. J. (2001). A new method for non-parametric multivariate analysis of variance. *Austral Ecology* 26: 32–46.
- Legendre, P. y De Cáceres, M. (2013). Beta diversity as the variance of community data: dissimilarity coefficients and partitioning. *Ecology Letters* 16: 951–963.
- Chao, A. et al. (2014). Rarefaction and extrapolation with Hill numbers. *Ecological Monographs* 84: 45–67.

## Lecturas por sesión

Cada sesión tiene una lectura principal, que se asigna antes de clase, y lecturas complementarias para quien quiera profundizar. Son trabajos posteriores a Legendre y Legendre (2012) que actualizan la práctica. NEwR se refiere a Borcard, Gillet y Legendre (2018).

<div class="table-responsive" markdown="1">

| Ses. | Tema | Lectura principal | Complementarias |
| --- | --- | --- | --- |
| 1 | R, Positron y Quarto | [Alston y Rick 2021](https://doi.org/10.1002/bes2.1801) | — |
| 2 | La matriz ecológica y su exploración | [Zuur, Ieno y Elphick 2010](https://doi.org/10.1111/j.2041-210X.2009.00001.x) | NEwR cap. 2 |
| 3 | Distribuciones y descriptivos | [Warton 2022](https://doi.org/10.1007/978-3-030-88443-7), caps. 1 y 2 | Zuur et al. 2010 |
| 4 | Transformaciones y estandarización | NEwR cap. 3 | [Gloor et al. 2017](https://doi.org/10.3389/fmicb.2017.02224), datos composicionales |
| 5 | Media, varianza y pruebas por permutación | [Wasserstein y Lazar 2016](https://doi.org/10.1080/00031305.2016.1154108) | [Muff et al. 2022](https://doi.org/10.1016/j.tree.2021.10.009) |
| 6 | Correlación, regresión simple y múltiple | Warton 2022, caps. 2 a 4 | Muff et al. 2022; [Harrison et al. 2018](https://doi.org/10.7717/peerj.4794) |
| 7 | Álgebra de matrices visual y esquema de dualidad | Greenacre y Primicerio 2013, apéndice A | — |
| 8 | Diversidad alfa y números de Hill | [Roswell, Dushoff y Winfree 2021](https://doi.org/10.1111/oik.07202) | [Chao, Chiu y Jost 2014](https://doi.org/10.1146/annurev-ecolsys-120213-091540) |
| 9 | Rarefacción; beta y gamma | [Chao et al. 2014](https://doi.org/10.1890/13-0133.1) | [Hsieh et al. 2016](https://doi.org/10.1111/2041-210X.12613); [Chao et al. 2020](https://doi.org/10.1111/1440-1703.12102); [Legendre 2014](https://doi.org/10.1111/geb.12207); [Baselga 2026](https://doi.org/10.1002/ecog.08657) |
| 10 | Semejanza entre comunidades | [Legendre y De Cáceres 2013](https://doi.org/10.1111/ele.12141) | [Baselga y Orme 2012](https://doi.org/10.1111/j.2041-210X.2012.00224.x) |
| 11 | Semejanza con variables ambientales y mixtas | NEwR cap. 3 | Gloor et al. 2017 |
| 12 | Agrupamiento jerárquico | [Murtagh y Legendre 2014](https://doi.org/10.1007/s00357-014-9161-z) | NEwR cap. 4 |
| 13 | k-medias y especies indicadoras | [De Cáceres, Legendre y Moretti 2010](https://doi.org/10.1111/j.1600-0706.2010.18334.x) | NEwR cap. 4 |
| 14 | PCA normado, ACM y Hill-Smith | NEwR cap. 5 | Greenacre y Primicerio 2013; Thioulouse et al. 2018 |
| 15 | CA | NEwR cap. 5 | [Thioulouse et al. 2018](https://doi.org/10.1007/978-1-4939-8850-1) |
| 16 | PCA centrado y PCoA | [Jupke y Schäfer 2020](https://doi.org/10.1002/ece3.6059) | NEwR cap. 5 |
| 17 | NMDS y estrés | [Dexter et al. 2018](https://doi.org/10.1002/lom3.10257) | [Hui et al. 2015](https://doi.org/10.1111/2041-210X.12236); [Niku et al. 2019](https://doi.org/10.1111/2041-210X.13303) |
| 18 | RDA y pruebas por permutación | NEwR cap. 6 | [Legendre, Oksanen y ter Braak 2011](https://doi.org/10.1111/j.2041-210X.2010.00078.x) |
| 19 | RDA parcial, selección de variables y partición de la variación | [Blanchet, Legendre y Borcard 2008](https://doi.org/10.1890/07-0986.1) | [Lai et al. 2022](https://doi.org/10.1111/2041-210X.13800) |
| 20 | db-RDA y relaciones no lineales en RDA | NEwR cap. 6 | [Warton, Wright y Wang 2012](https://doi.org/10.1111/j.2041-210X.2011.00127.x) |
| 21 | CCA | NEwR cap. 6 | [Warton et al. 2015](https://doi.org/10.1016/j.tree.2015.09.007) |
| 22 | Grupos de sitios: análisis inter e intraclases, PERMANOVA y dispersión | [Anderson y Walsh 2013](https://doi.org/10.1890/12-2010.1) | [Anderson 2017](https://doi.org/10.1002/9781118445112.stat07841); Warton, Wright y Wang 2012; Thioulouse et al. 2018 |
| 23 | Co-inercia, Procrustes y rasgos de especies (cuarta esquina, RLQ) | [Dray et al. 2014](https://doi.org/10.1890/13-0196.1) | [Brown et al. 2014](https://doi.org/10.1111/2041-210X.12163); Thioulouse et al. 2018 |
| 24 | Series: tendencia, filtros y autocorrelación | [Simpson 2018](https://doi.org/10.3389/fevo.2018.00149) | Hyndman y Athanasopoulos 2021, *Forecasting: Principles and Practice* (3.ª ed., libre en otexts.com/fpp3) |
| 25 | Periodicidad y discontinuidades | [Legendre y Gauthier 2014](https://doi.org/10.1098/rspb.2013.2728) | [Dakos et al. 2012](https://doi.org/10.1371/journal.pone.0041010); [Holmes, Ward y Wills 2012](https://doi.org/10.32614/RJ-2012-002) |
| 26 | Pesos espaciales, autocorrelación y correlogramas (incluye Mantel) | [Fletcher y Fortin 2018](https://doi.org/10.1007/978-3-030-01989-1), caps. 1 a 5 | [Legendre, Fortin y Borcard 2015](https://doi.org/10.1111/2041-210X.12425); [Guillot y Rousset 2013](https://doi.org/10.1111/2041-210x.12018) |
| 27 | dbMEM, MULTISPATI y partición espacio-ambiente | [Dray et al. 2012](https://doi.org/10.1890/11-1183.1) | [Bauman et al. 2018a](https://doi.org/10.1111/ecog.03380); [Bauman et al. 2018b](https://doi.org/10.1002/ecy.2469); Thioulouse et al. 2018 |
| 28 | Sustentación del proyecto | Muff et al. 2022 | Alston y Rick 2021 |
{: .table .table-condensed .table-striped .text-left}

</div>

Greenacre y Primicerio (2013), *Multivariate Analysis of Ecological Data*, Fundación BBVA, es de acceso libre y no tiene DOI.
