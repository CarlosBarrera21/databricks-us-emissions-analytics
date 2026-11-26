# databricks-us-emissions-analytics

#  US Greenhouse Gas (GHG) Emissions Breakdown — Databricks AI/BI

Dashboard interactivo y análisis exploratorio desarrollado en Databricks AI/BI Dashboards y Databricks SQL utilizando datos de emisiones de gases de efecto invernadero reportados por la EPA (Environmental Protection Agency) en Estados Unidos (2023).

---

##  Vista Previa del Dashboard

<img width="1585" height="747" alt="image" src="https://github.com/user-attachments/assets/d7fdebe5-a4bb-46cf-96e4-5aba24ca6cf6" />

---

##  Hallazgos Clave y Visualizaciones

El tablero está compuesto por cuatro visualizaciones conectadas a consultas SQL sobre la tabla `emissions.default.emissions_data`:

1. **Mapa Geoespacial (`Emissions for Continental US`):**
   * *Tipo:* Symbol Map (`latitude`, `longitude`).
   * *Objetivo:* Distribución geográfica de los puntos de emisión en Estados Unidos continental, mostrando la concentración en corredores industriales y centros urbanos.
2. **Emisiones vs. Población (`Emission vs Population`):**
   * *Tipo:* Scatter Plot (`Emissions_per_person` vs. `Population` por condado).
   * *Insight:* Los condados con mayor densidad poblacional tienden a registrar menores emisiones per cápita en comparación con condados menos poblados con alta actividad industrial o energética.
3. **Concentración por Estado (`Total Emissions per State`):**
   * *Tipo:* Pie Chart.
   * *Insight:* Los 10 estados con mayores emisiones (encabezados por Texas, Florida y Ohio) concentran el 51% de todas las emisiones de gases de efecto invernadero de Estados Unidos.
4. **Top 10 Condados Emisores (`Total Emissions by mTon of CO2`):**
   * *Tipo:* Horizontal Bar Chart.
   * *Insight:* Ranking de los 10 condados con mayor volumen absoluto de emisiones (liderado por Maricopa County, AZ, Harris County, TX y Cook County, IL).

---

##  Consultas SQL y Transformaciones Aplicadas

En la capa de datos del dashboard se aplicó limpieza de tipos al vuelo para convertir cadenas de texto formateadas con comas en valores numéricos (`DOUBLE`) mediante `CAST(REPLACE(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE)`:

* **`Location Data`:** Extracción de coordenadas geográficas (`latitude`, `longitude`) y volumen de emisiones por registro.
* **`Emissions Per Person`:** Cálculo de intensidad de emisiones per cápita (`CAST(...) / population`) ordenado de mayor a menor.
* **`Total Emissions per State`:** Agregación (`SUM`) y agrupación por estado (`state_abbr`) filtrando el Top 10 nacional.
* **`Top Emitting Counties`:** Ranking de los 10 condados con mayor volumen total de toneladas métricas de $CO_2e$.

---


##  Cómo Importar y Reproducir en Databricks

1. Descarga o clona el archivo `Emissions Dashboard.lvdash.json` de este repositorio.
2. En tu workspace de Databricks, dirígete a Dashboards, Import dashboard from file.
3. Selecciona `Emissions Dashboard.lvdash.json` y asegúrate de tener disponible el catálogo/tabla `emissions.default.emissions_data`.
