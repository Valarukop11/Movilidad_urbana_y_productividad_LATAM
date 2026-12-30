# 🚦 Movilidad Urbana y Productividad Económica: Priorización de Inversión en Infraestructura (2024)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=flat&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)

## 📌 Resumen Ejecutivo

Este proyecto analiza la relación entre la eficiencia de la movilidad urbana (niveles de congestión, tiempos de traslado y retrasos) y el desempeño económico (PIB per cápita, desempleo y tamaño poblacional) en las principales ciudades del mundo durante el año **2024**.

Desde la perspectiva de un analista de datos del **American Development Bank**, el objetivo es construir un dataset unificado y auditable que permita identificar **en qué ciudades resulta prioritario invertir en infraestructura de transporte** para impulsar la productividad económica y el bienestar ciudadano.

---

## 🎯 Preguntas de Negocio

El análisis está diseñado para responder tres preguntas estratégicas:
1. **Zonas críticas de inversión:** ¿Qué ciudades presentan simultáneamente alta congestión vehicular y baja productividad económica?
2. **Casos de éxito (Benchmarks):** ¿Qué ciudades combinan una movilidad eficiente con indicadores económicos sólidos?
3. **Factores clave:** ¿Qué variables de tráfico y contexto urbano muestran la correlación más fuerte con el desarrollo económico?

---

## 🗂️ Fuentes de Datos

Se integraron dos fuentes con distinta granularidad temporal, lo que requirió un proceso de estandarización y agregación previo al cruce:

| Dataset | Fuente | Granularidad Original | Variables Principales |
| :--- | :--- | :--- | :--- |
| `tomtom_traffic.csv` | TomTom Traffic Index | Registros puntuales en tiempo real (UTC) por ciudad | `TrafficIndexLive`, `JamsDelay`, `JamsLengthInKms`, `TravelTimeLivePer10KmsMins`, `MinsDelay` |
| `oecd_city_economy.csv` | OECD Cities | Anual por ciudad | `City GDP/capita`, `Unemployment %`, `PM2.5 (μg/m³)`, `Population (M)` |

---

## ⚙️ Metodología y Pipeline de Datos

El flujo de trabajo completo está documentado en el Jupyter Notebook siguiendo un enfoque reproducible:

1. **Exploración y diagnóstico inicial:** Inspección de tipos de datos, valores nulos, duplicados y consistencia de claves geográficas.
2. **Limpieza y estandarización:** Normalización de nombres de columnas (`snake_case`), conversión de fechas (`datetime`) y homologación de nombres de ciudades y códigos de país entre ambas fuentes.
3. **Filtrado temporal:** Extracción del año desde `UpdateTimeUTC` y acotamiento estricto al periodo **2024**.
4. **Agregación (Granularidad Ciudad–Año):** Transformación de la cardinalidad de *muchos a uno* en el dataset de tráfico calculando promedios anuales por ciudad.
5. **Integración (Merge):** Unión de métricas de movilidad y economía a nivel ciudad–año, validando integridad referencial y ausencia de pérdida crítica de registros.
6. **Análisis Exploratorio (EDA) y Visualización:** Evaluación de distribuciones, correlaciones y segmentación por cuadrantes (congestión vs. PIB per cápita).
7. **Exportación:** Generación del dataset final depurado (`dataset_movilidad_economia_2024.csv`), listo para consumo en herramientas de BI o modelado posterior.

---

## 💡 Hallazgos Principales (Key Insights)

### 1. Relación no lineal: cuatro perfiles urbanos diferenciados
El análisis visual muestra que no existe una relación lineal simple entre congestión y productividad económica; en su lugar, las ciudades se agrupan en **cuatro segmentos estratégicos**:
| Segmento | Perfil (Congestión vs. PIB per cápita) | Ciudades | Lectura de Negocio |
| :--- | :--- | :--- | :--- |
| **Motores congestionados** | Alta congestión / PIB alto | Ciudad de México, São Paulo | Economías consolidadas donde la congestión extrema representa un riesgo de fricción para su productividad. |
| **Prioridad de infraestructura** | Alta congestión / PIB medio-bajo | Bogotá, Lima | Candidatas prioritarias para inversión en transporte orientada a destrabar el crecimiento económico. |
| **Rezago no vial** | Baja congestión / PIB bajo | Recife, Fortaleza, Salvador | Su bajo PIB per cápita no parece explicarse por problemas de movilidad; requieren intervenciones en otros sectores. |
| **Benchmarks regionales** | Baja o moderada congestión / PIB alto | Montevideo, Brasilia, Buenos Aires | Referentes con mejor equilibrio entre eficiencia vial y desempeño económico. |

### 2. Alta concentración de la congestión (sesgo por valores extremos)
La distribución del tiempo perdido en tráfico presenta un fuerte sesgo positivo: mientras la **mediana** de `jams_delay` es de **263 minutos**, el **promedio** se dispara a **630 minutos** (más del doble). Esta brecha se explica por dos metrópolis que dominan la carga vehicular de la muestra:
* **Ciudad de México:** `2,833 minutos` (único *outlier* estadístico detectado en el boxplot).
* **São Paulo:** `1,729 minutos`.

### ⚠️ Calidad de Datos y Anomalías Detectadas
* **Santiago de Chile (`city_gdp_capita = $2,277`):** El registro presenta un valor atípico inconsistente con la realidad económica del país, lo que sugiere un posible error de captura o truncamiento de un dígito en la fuente original. Se mantuvo documentado sin imputación arbitraria para preservar la trazabilidad, marcándolo como pendiente de validación antes de su uso en modelos financieros.

---

## 🧭 Recomendaciones Estratégicas

* ** La ciudad que combina la congestión más alta con la productividad más baja es Bogota, por lo que se recomendaría invertir en transporte masivo y gestión de corredores.
* ** Lima es la segunda en prioridad ya que tiene el mayor tiempo de viaje (25.7 min por 10 km), una congestión de 31.0% y un PIB cercano al promedio.
* ** La Ciudad de México y São Paulo presentan productividades altas o medias-altas, pero su escala superior a 22 millones de habitantes genera los mayores volúmenes absolutos de congestión;
* por lo que ameritan inversión enfocada en proteger su competitividad
---

## 📁 Estructura del Repositorio

```text
├── data/
│   ├── raw/
│   │   ├── tomtom_traffic.csv
│   │   └── oecd_city_economy.csv
│   └── processed/
│       └── movilidad_economia_2024_clean.csv
├── images/
│   ├── congestion_vs_pib_2024.png
│   └── matriz_correlacion.png
├── notebooks/
│   └── analisis_movilidad_productividad_2024.ipynb
├── requirements.txt
└── README.md
