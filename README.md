# Scouting Shortlist Engine - Extremos Ofensivos

## Descripción

Este proyecto desarrolla una **V1 de un motor de shortlist para scouting de extremos ofensivos**, utilizando datos de jugadores exportados desde **Wyscout** y procesados con **Python**.

El objetivo no es sustituir el scouting tradicional, sino construir una herramienta de apoyo que permita:

- reducir un mercado amplio de jugadores
- comparar perfiles dentro de un rol concreto
- priorizar candidatos para una revisión posterior en vídeo

La lógica del proyecto combina **definición de rol**, **selección de métricas**, **normalización mediante percentiles**, **scoring por dimensiones** y una **shortlist final aplicada a un contexto más realista de scouting**.

---

## Objetivo del proyecto

El objetivo de esta V1 es construir una metodología simple, explicable y reproducible para identificar extremos ofensivos interesantes a partir de un conjunto de métricas relacionadas con:

- amenaza ofensiva
- creatividad
- progresión
- participación ofensiva

A partir de estas métricas, el proyecto genera un `role_score` que permite ordenar jugadores dentro del mercado seleccionado y producir una shortlist final razonable para revisión posterior.

---

## Enfoque del proyecto

El proyecto sigue una lógica de scouting aplicada:

1. **Definir el rol**
   - Extremo ofensivo con impacto en último tercio

2. **Construir el universo de comparación**
   - Jugadores de banda ofensiva
   - Export manual desde Wyscout
   - Mercado inicial basado en las 5 grandes ligas
   - Filtrado por posición y por minutos

3. **Seleccionar métricas relevantes**
   - Métricas ofensivas agrupadas en dimensiones del rol

4. **Normalizar métricas**
   - Uso de percentiles para hacer comparables métricas en escalas distintas

5. **Construir un score por rol**
   - Scoring por bloques
   - Ponderación final para obtener un `role_score`

6. **Generar una shortlist**
   - Primero validando el modelo con el mercado completo
   - Después aplicándolo fuera de la superélite para obtener perfiles más útiles desde el punto de vista de scouting

7. **Preparar validación posterior en vídeo**
   - El modelo no sustituye el análisis visual
   - La siguiente fase natural sería revisar la shortlist en Wyscout

---

## Fuente de datos

El proyecto utiliza un **export manual de Wyscout** como fuente principal de datos.

La V1 trabaja con estadísticas agregadas por jugador, no con eventos individuales. Esto permite construir un modelo claro y manejable, centrado en el rendimiento general del jugador dentro del rol definido.

---

## Métricas utilizadas

Las métricas del modelo se agrupan en cuatro dimensiones principales:

### 1. Amenaza ofensiva
- `goles_per90`
- `xg_per90`
- `toques_en_el_área_de_penalti_per_90`

### 2. Creatividad
- `xa_per_90`
- `asistencias_per_90`
- `jugadas_claves_per_90`

### 3. Progresión
- `regates_per_90`
- `regates_realizados_pct`
- `carreras_en_progresión_per_90`
- `aceleraciones_per_90`

### 4. Participación ofensiva
- `acciones_de_ataque_exitosas_per_90`
- `centros_per_90`

---

## Metodología de scoring

Cada métrica se transforma en **percentiles** dentro del universo filtrado de jugadores.

Después, se calcula un score por dimensión:

- `score_amenaza`
- `score_creatividad`
- `score_progresion`
- `score_participacion`

A partir de esos subscores se construye un `role_score` final mediante pesos definidos para el rol.

### Pesos utilizados en la V1
- Amenaza ofensiva: `30%`
- Creatividad: `25%`
- Progresión: `30%`
- Participación ofensiva: `15%`

Esto permite que el modelo no dependa de una sola métrica ni de una sola dimensión del rendimiento.

---

## Estructura del proyecto

```text
scouting-shortlist-engine/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_scoring_and_ranking.ipynb
│   └── 03_visual_analysis.ipynb
│
├── outputs/
│   ├── tables/
│   └── figures/
│
├── README.md
└── requirements.txt
```

## Notebooks

### `01_data_preparation.ipynb`
Prepara el dataset a partir del export de Wyscout:

- carga del archivo bruto
- limpieza de columnas
- clasificación de variables
- filtrado de posiciones
- validación del universo de jugadores
- export del dataset procesado

### `02_scoring_and_ranking.ipynb`
Construye el modelo de scoring:

- definición de métricas
- cálculo de percentiles
- creación de subscores por dimensión
- cálculo del `role_score`
- ranking general
- shortlist scouting fuera de la superélite
- selección final de perfiles prioritarios

### `03_visual_analysis.ipynb`
Apoya la interpretación visual del modelo:

- revisión del ranking
- radar comparativo de perfiles
- apoyo visual a la shortlist final

---

## Resultados principales

El modelo permite:

- generar un ranking de extremos ofensivos dentro del mercado definido
- identificar perfiles coherentes con el rol
- validar que el scoring produce resultados razonables
- aplicar una capa adicional de contexto scouting para obtener una shortlist más útil

Una vez validado con el mercado completo, el modelo se aplica a un subconjunto **fuera de la superélite**, con el objetivo de obtener nombres menos obvios y más útiles para una posible revisión en vídeo.

---

## Shortlist final

La shortlist final no se obtiene simplemente tomando los primeros nombres del ranking global.

El proceso final es:

1. validar el modelo con el mercado completo
2. excluir la superélite para trabajar sobre un contexto más realista
3. generar una `shortlist_scouting`
4. seleccionar manualmente varios perfiles interesantes dentro de esa shortlist
5. interpretar su perfil dominante y preparar la siguiente fase de revisión

Esto hace que la salida del proyecto sea más cercana a una lógica real de scouting y menos a una simple comparación entre estrellas conocidas.

---

## Visualización

La V1 incluye visualizaciones orientadas a interpretar el modelo, especialmente:

- tablas de ranking
- shortlist final
- radar comparativo entre perfiles seleccionados

El radar se utiliza como herramienta visual para comparar jugadores en varias métricas del modelo y reforzar la lectura de sus perfiles.

---

## Validación posterior en vídeo

Este proyecto no pretende tomar decisiones finales solo con datos.

La shortlist final debe interpretarse como una herramienta de **priorización**, no como una conclusión definitiva.

La fase posterior natural sería revisar en **Wyscout** aspectos como:

- ocupación real de zonas de banda ofensiva
- calidad del regate y la progresión
- sostenibilidad de las acciones ofensivas
- toma de decisiones en último tercio
- encaje real con el rol definido

En otras palabras:

> los datos ayudan a filtrar y priorizar; el vídeo ayuda a validar.

---

## Limitaciones

Esta V1 tiene varias limitaciones reconocidas:

- depende de las métricas disponibles en el export manual de Wyscout
- no ajusta todavía por contexto táctico o nivel competitivo
- no incorpora eventos, tracking ni vídeo dentro del pipeline
- el filtrado del mercado condiciona fuertemente la shortlist
- los pesos del modelo son razonables, pero discutibles y mejorables

Estas limitaciones son asumidas como parte del diseño de una primera versión simple y explicable.

---

## Próximos pasos / mejoras futuras

Posibles mejoras para una V2:

- añadir nuevas métricas ofensivas relevantes
- incorporar más ligas o distintos segmentos de mercado
- ajustar por contexto competitivo o de equipo
- añadir más roles además del extremo ofensivo
- integrar una capa más profunda de validación visual
- construir una visualización más completa tipo dashboard

---

## Tecnologías utilizadas

- Python
- pandas
- numpy
- matplotlib
- mplsoccer
- Jupyter Notebook
- Wyscout (export manual)

---

## Conclusión

Este proyecto muestra una primera versión de un modelo de scoring orientado a scouting para extremos ofensivos.

Más que buscar una respuesta definitiva sobre qué jugador es “mejor”, el objetivo es construir una metodología clara para:

- definir un rol
- transformar rendimiento en métricas comparables
- ordenar el mercado
- generar shortlists razonables
- y apoyar la revisión posterior en vídeo

La V1 no sustituye el scouting tradicional, pero sí ofrece una base sólida para trabajar de forma más estructurada y reproducible.