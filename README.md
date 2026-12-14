# REESS Ecuador | Análisis del empleo registrado (oct–dic 2025)

Proyecto de análisis de datos con Python sobre el Registro Estadístico de Empleo en la Seguridad Social (REESS) del INEC de Ecuador. Transforma registros administrativos de empleo en indicadores comparables por actividad económica, tamaño empresarial y provincia.

**11.742.721 registros originales · 8.973.206 conservados · lotes de 50.000 filas · 6 indicadores derivados**

El proyecto aborda dos desafíos principales:

- **Procesamiento de datos a gran escala:** limpieza, enriquecimiento y consolidación incremental de más de 11,7 millones de registros, mediante procesamiento por lotes y acumuladores que evitan cargar los archivos completos en memoria.
- **Construcción de métricas derivadas para responder preguntas de negocio:** diseño y cálculo de indicadores de remuneración diaria, intensidad laboral, variación y estabilidad salarial, especialización territorial y desigualdad; aplicación a comparaciones por actividad, tamaño empresarial y provincia.

El proyecto es descriptivo y exploratorio; no utiliza modelos de machine learning. Los resultados agregados y las visualizaciones pueden consultarse sin volver a procesar los microdatos.

## 1. Datos y alcance

| Característica | Detalle |
|---|---|
| Fuente | [INEC – REESS 2025](https://anda.inec.gob.ec/anda5/index.php/catalog/1281), archivos mensuales y diccionario de variables (descarga local) |
| Período | Octubre, noviembre y diciembre de 2025 |
| Registros originales | 11.742.721 |
| Registros conservados | 8.973.206 (76,42 %) |
| Registros excluidos | 2.769.515 (23,58 %) |
| Variables en el CSV limpio | 28 |
| Población analizada | Registros de afiliación privada y pública con mes, sueldo y días válidos |

Las exclusiones responden al alcance poblacional o a datos esenciales inválidos, no necesariamente a errores del registro.

## 2. Ingeniería y transformación de datos

El flujo de trabajo está diseñado para procesar millones de filas sin cargar los CSV completos en memoria:

1. **Extracción y validación:** lectura de los tres CSV con `read_csv(chunksize=50_000)` y comprobación de que tienen las mismas columnas y orden.
2. **Limpieza y normalización:** conversión de tipos, estandarización de códigos, validación de remuneraciones no negativas y días registrados entre 0 y 30; delimitación de los sectores de afiliación público y privado.
3. **Enriquecimiento:** uso de catálogos del diccionario Excel y `map()` para convertir códigos de actividad económica (CIIU), provincia, cantón y otras categorías en etiquetas descriptivas.
4. **Consolidación incremental:** escritura de cada lote limpio mediante `to_csv()` en un único archivo trimestral, con encabezado solo en la primera escritura y reporte de registros leídos, conservados y excluidos.
5. **Feature engineering:** cálculo de RDL e IID por registro durante la lectura del CSV limpio. Estas métricas se calculan en memoria para el análisis, no se añaden al CSV limpio almacenado.
6. **Agregación por lotes:** `groupby()` y `agg()` calculan sumas y conteos por mes, actividad, tamaño empresarial, provincia y combinación actividad–tamaño. Diccionarios acumuladores (`defaultdict`) consolidan resultados entre lotes.
7. **Transformaciones analíticas:** `pivot_table()` reorganiza series mensuales; `merge()` integra métricas y volúmenes; `melt()` convierte datos a formato largo; `transform()` calcula totales de referencia para el LQ. Se construyen variaciones porcentuales e índices con octubre = 100.

## 3. Métricas derivadas

| Indicador | Cálculo implementado | Utilidad analítica |
|---|---|---|
| **RDL** – Remuneración por día laborado | Sueldo / días registrados, si días > 0. Se promedian los RDL válidos por grupo. | Comparar remuneración diaria (USD/día). |
| **IID** – Intensidad de días laborados | Días registrados / 30 × 100. | Comparar la proporción del máximo de días que admite el registro. |
| **VPR** – Variación porcentual de la remuneración | (Sueldo promedio de diciembre − sueldo promedio de octubre) / sueldo promedio de octubre × 100. | Identificar incrementos y disminuciones salariales por grupo. |
| **IER** – Índice de estabilidad de remuneraciones | 100 / (1 + CV), donde CV = desviación estándar poblacional / media de los tres sueldos promedio mensuales. | Comparar la estabilidad de los promedios salariales; valores próximos a 100 indican menor variabilidad. |
| **LQ** – Cociente de localización | Participación de una actividad en los registros de una provincia / participación de esa actividad en los registros nacionales del mismo mes. | Identificar especialización relativa (LQ > 1). |
| **Gini aproximado** | 1 − 2 × área bajo la curva de Lorenz estimada mediante histogramas e integración trapezoidal. | Comparar desigualdad salarial entre provincias y meses. |

RDL e IID se calculan a nivel de registro y luego se agregan. VPR e IER se construyen a partir de promedios mensuales de cada grupo con los tres meses disponibles. LQ y Gini se calculan sobre distribuciones agrupadas. Son indicadores analíticos del proyecto; no todos corresponden a indicadores oficiales del INEC.

## 4. Preguntas de negocio y visualizaciones

El notebook aplica la metodología **What–Why–How** para seleccionar las variables, justificar el análisis y elegir las visualizaciones.

| Pregunta | Enfoque y visualización |
|---|---|
| ¿Cómo cambiaron los sueldos y los días trabajados en los diferentes sectores económicos durante los últimos tres meses de 2025? | Mapas de calor divergentes: variaciones respecto a octubre en los diez sectores con más registros. |
| ¿Qué sectores ofrecen mejores condiciones laborales? | Dispersión de burbujas: IID en X, RDL en Y, IER en color y volumen de registros en tamaño; diez sectores con mayor volumen entre los que tienen indicadores disponibles. |
| ¿Las empresas grandes ofrecen condiciones laborales más estables que las pequeñas? | Paneles de series temporales por tamaño empresarial, normalizadas con octubre = 100. |
| ¿Qué sectores cambiaron más al llegar diciembre? | Barras horizontales de los diez mayores cambios absolutos de VPR, entre sectores con al menos 1.000 registros. |
| ¿En qué provincias del Ecuador existe mayor desigualdad salarial? | Mapa de calor de Gini aproximado por provincia y mes. |

### Visualizaciones del proyecto

#### ¿Cómo cambiaron los sueldos y los días trabajados en los diferentes sectores económicos durante los últimos tres meses de 2025?
![Cambios laborales por actividad económica](viz/cambios_laborales_actividad.png)
**Resultados observados:** En diciembre predominó el crecimiento de las remuneraciones y de los días laborados respecto a octubre. Sin embargo, en la mayoría de las actividades analizadas, las remuneraciones aumentaron proporcionalmente más que los días laborados. 

**Métricas utilizadas:** VPR y variación porcentual de los días laborados promedio respecto a octubre.

#### ¿Qué sectores ofrecen mejores condiciones laborales?
![Remuneración e intensidad laboral por sector](viz/remuneracion_intensidad_sector.png)
**Resultados observados:** se observa una asociación positiva entre la intensidad laboral y la remuneración diaria. Los sectores de enseñanza, salud, administración pública y manufactura se sitúan por encima de las medianas de ambos indicadores. Sin embargo, el gráfico no demuestra causalidad ni significancia estadística de dicha asociación.

**Métricas utilizadas:** RDL, IID, IER y numero de registros.

#### ¿Las empresas grandes ofrecen condiciones laborales más estables que las pequeñas?
![Cambios laborales según tamaño empresarial](viz/cambios_laborales_tamano.png)

**Resultados observados:** Las grandes empresas y las microempresas presentaron las menores variaciones en sus remuneraciones promedio, mientras que las empresas medianas A y pequeñas registraron los mayores incrementos salariales. Los días laborados permanecieron relativamente estables en todas las categorías. No se observa una relación directa entre el tamaño empresarial y la estabilidad salarial.

**Métricas utilizadas:** Sueldo promedio y días laborados promedio (base 100).

#### ¿Qué sectores cambiaron más al llegar diciembre?
![Cambios salariales entre octubre y diciembre](viz/cambios_salariales_oct-dic.png)

**Resultados observados:** Las actividades financieras y de seguros registraron el mayor incremento salarial (6,27 %), seguidas del comercio (5,59 %), las actividades inmobiliarias (4,76 %) y la construcción (4,50 %). Los diez sectores con mayores variaciones absolutas presentaron incrementos salariales.

**Métricas utilizadas:** VPR.

#### ¿En qué provincias del Ecuador existe mayor desigualdad salarial?
![Desigualdad salarial por provincia](viz/desigualdad_salarial_prov_oct-dic.png)

**Resultados observados:** En diciembre, Pichincha presentó la mayor desigualdad salarial (0,397), seguida de Zamora Chinchipe (0,395), mientras que Orellana registró la menor (0,268). Tungurahua presentó el mayor incremento de desigualdad entre octubre y diciembre. En general, la desigualdad salarial permaneció relativamente estable durante el trimestre.

**Métricas utilizadas:** Coeficiente de Gini.

## 5. Herramientas y competencias técnicas

- **Python y Jupyter Notebook:** flujo reproducible de procesamiento y análisis.
- **Pandas:** limpieza, mapeo de categorías, agregaciones, cruces y reestructuración de tablas.
- **NumPy:** cálculo vectorizado de indicadores, histogramas e integración numérica.
- **Matplotlib y Seaborn:** visualización de datos multivariados, series temporales y desigualdad.
- **Pathlib, collections y gc:** gestión de rutas, acumuladores y liberación de memoria.
- **Openpyxl:** lectura de los catálogos Excel a través de Pandas.

## 6. Estructura del proyecto

```text
ecuador-employment-analysis/
├── README.md
├── .gitignore
├── requirements.txt
├── inputs/
│   └── README.md                  # Fuente y archivos necesarios; microdatos locales
├── notebooks/
│   └── REESS_2025_limpieza_por_lotes.ipynb
├── outputs/                       # Resultados agregados en CSV
│   ├── REESS_2025_resumen_limpieza.csv
│   ├── Métricas_mensuales.csv
│   ├── ...                        # Otras tablas agregadas
│   ├── detalle_local/             # Generado localmente; excluido de Git
│   └── REESS_2025_10_11_12_limpio.csv  # Generado localmente; excluido de Git
└── viz/                           # Cinco gráficos PNG incluidos
```

Las tablas incluidas en el repositorio contienen el reporte de limpieza y las métricas agregadas de las dimensiones generales y del cruce actividad–tamaño. El resto de las tablas se incluye en `outputs/`. 

## 7. Cómo ejecutar el proyecto

1. Clonar o descomprimir el repositorio. Los microdatos y el diccionario no están incluidos: consulta `inputs/README.md` para obtener los cuatro archivos exactos. Se recomienda disponer de al menos 6 GB de espacio libre.
2. Desde la raíz del proyecto, instalar las dependencias en un entorno Python (se recomienda Python 3.11 o superior y NumPy 2.x por el uso de `np.trapezoid`).

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Desde la raíz del proyecto, iniciar Jupyter:

   ```bash
   jupyter notebook notebooks/REESS_2025_limpieza_por_lotes.ipynb
   ```

4. Ejecutar las celdas en orden. La limpieza vuelve a generar el CSV consolidado en `outputs/`; las etapas siguientes calculan los indicadores y exportan las tablas y gráficos. El notebook acepta ejecución desde la raíz o desde `notebooks/`.
5. Para consultar los resultados sin ejecutar el notebook, abrir los CSV incluidos en `outputs/`, las visualizaciones de `viz/` o las salidas agregadas guardadas en el notebook.

**Uso de datos:** no se incluyen ni redistribuyen los microdatos originales, el diccionario ni el CSV consolidado. Consulta las [condiciones de acceso del INEC](https://anda.inec.gob.ec/anda5/index.php/catalog/1281/get-microdata). Los conteos y resultados corresponden a la versión de los datos utilizada originalmente en el proyecto.

## 8. Alcance y limitaciones

El análisis cubre únicamente registros de afiliación pública y privada durante tres meses; no representa todo el empleo ecuatoriano ni permite identificar tendencias de largo plazo o causalidad. El IER mide estabilidad de promedios grupales, no estabilidad salarial individual. RDL e IID no capturan todas las dimensiones de calidad laboral. El Gini es una aproximación basada en intervalos de remuneración, no un cálculo exacto sobre observaciones ordenadas. La cobertura de las agregaciones puede variar por valores faltantes en las dimensiones analizadas.
