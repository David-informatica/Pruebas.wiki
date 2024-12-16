## Descripción de los datos

### Análisis exploratorio de los datos (EDA)
Para realizar el análisis de los datos, se han considerado los siguientes campos clave:
- **Información técnica del vehículo**🚗
  - Edad promedio de los vehículos involucrados en los accidentes.
  - Tipo de combustible más común.
  - Presencia de carga articulada en los vehículos.

- **Información de la carretera**🗺
  - Estado de las carreteras en el Reino Unido.
  - Límites de velocidad por tipo de carretera.
  - Volumen de tráfico promedio anual.
  - Presencia de obstáculos que podrían contribuir a los accidentes.

- **Información del conductor**🚦
  - Rango de edad de los conductores más involucrados en accidentes.

- **Nivel económico y contaminación**🌫
  - Demanda de vehículos y su relación con el número de accidentes.
  - Infraestructuras de tráfico y su actualización.
  - Niveles de CO2 en las áreas de estudio.

### Análisis detallado de los datos
Los conjuntos de datos empleados incluyen:
- **Muertes por accidentes de tráfico:** Proporciona tasas de mortalidad globales (2000-2019).
- **PIB per cápita:** Indicador económico de países entre 1980 y 2029.
- **Densidad de tráfico:** Datos del flujo promedio diario anual en carreteras del Reino Unido.
- **Emisiones de CO2:** Registros de emisiones anuales en kilotoneladas por localidad.
- **Víctimas y vehículos involucrados en accidentes:** Información detallada sobre las víctimas y los vehículos.
- **Colisiones:** Detalles sobre condiciones de las carreteras, meteorología, y más.

## Enriquecimiento de los datos

Para mejorar el análisis, se han incorporado datasets adicionales relacionados con las especificaciones de los vehículos, incluyendo:
- **Fabricante y modelo:** Identificación específica del vehículo.
- **Tipo de transmisión:** Manual, automática, etc.
- **Tamaño del motor y tipo de combustible.**
- **Sistema de propulsión:** Incluye potencia y emisiones de CO2 por kilómetro.

Estos datos complementan los conjuntos principales y permiten evaluar de manera más precisa las hipótesis planteadas.

## Anexo

### Diccionario de datos principal

Los atributos principales usados en los análisis son:
- **Accident_index:** Identificador único del accidente.
- **Accident_year:** Año en que ocurrió el accidente.
- **Vehicle_reference:** Referencia del vehículo involucrado.

#### Dataset de víctimas
- **Casualty_class:** Clasificación de la víctima (conductor, pasajero, peatón).
- **Age_of_casualty:** Edad de la víctima.
- **Casualty_severity:** Severidad de las lesiones.

#### Dataset de vehículos
- **Vehicle_type:** Tipo de vehículo.
- **Engine_capacity_cc:** Capacidad del motor en centímetros cúbicos.
- **Age_of_vehicle:** Edad del vehículo.

#### Dataset de colisiones
- **Location:** Coordenadas del lugar del accidente.
- **Accident_severity:** Nivel de severidad del accidente.
- **Weather_conditions:** Condiciones meteorológicas en el momento del accidente.

Estos diccionarios ofrecen una guía clara para interpretar los datos utilizados en el proyecto.

## Hipotesis 1🚩

### Tarjeta GOLD📀

Para llevar a cabo el prepocesado de los [datos](https://github.com/felipe123456777/Mineria-de-datos-Sistemas-Multiagentes/blob/main/Mineria-de-datos/Preprocesado_de_datos/%5BGOLD%5DLayer/Hipotesis_1/%5BGOLD%5DHIPOTESIS_1.csv) se tienen en cuenta los aquellos que son necesarios para abordar la hipótesis.
Estos datos se procesan utilizando los siguientes métodos:
> Se unen las diferentes partes de los datasets que nos seran utiles a la hora de comprobar la hipótesis.

```python
hipotesis1_dataset = pd.merge(death_rate_dataset, pib_dataset, on=['Countries', 'Year'], how='inner')
hipotesis1_dataset['Countries'] = hipotesis1_dataset['Countries'].replace({"United Kingdom of Great Britain and Northern Ireland": "UK"}) 
hipotesis1_dataset['Countries'] = hipotesis1_dataset['Countries'].replace({"United States of America": "USA"})
```

> Después se reestructuran las columnas y se preparan los datos extraidos para que puedan ser utilizados en la resolución.

```python
final_hipotesis1_dataset = hipotesis1_dataset.pivot(
    index="Countries",
    columns="Year", 
    values=["Estimated road traffic death rate for both sexes (per 100 000 population)","GDP per capita (USD)"]
)
final_hipotesis1_dataset.rename(columns={
       "Estimated road traffic death rate for both sexes (per 100 000 population)": "death_rate",
       "GDP per capita (USD)": "GDP_per_capita"
}, inplace=True)

final_hipotesis1_dataset.columns = [
    f"{metric}_{year}" for metric, year in final_hipotesis1_dataset.columns
]
final_hipotesis1_dataset.reset_index(inplace=True)
final_hipotesis1_dataset.to_csv("[GOLD]HIPOTESIS_1.csv", index=False)
```


## Hipotesis 2🚩

### Tarjeta GOLD📀

Para llevar a cabo el prepocesado de los [datos](https://github.com/felipe123456777/Mineria-de-datos-Sistemas-Multiagentes/blob/main/Mineria-de-datos/Preprocesado_de_datos/%5BGOLD%5DLayer/Hipotesis_2/%5BGOLD%5DHIPOTESIS_2.csv) se tienen en cuenta los aquellos que son necesarios para abordar la hipótesis.
Estos datos se procesan utilizando los siguientes métodos:
> Se dropean los datasets necesarios y después se unen las diferentes partes de los datasets que nos seran utiles a la hora de comprobar la hipótesis.

```python
collision_accidents = collision_accidents.drop( ["Local Authority Code", "road_name", "year"], axis=1)
hipotesis2_dataset = pd.merge(
    casualties_accidents,
    vehicle_accidents,
    on=["vehicle_reference", "accident_index"],
    how="inner"
)
hipotesis2_dataset = pd.merge(
    hipotesis2_dataset, 
    collision_accidents, 
    on = ["accident_index"], 
    how="inner"
)
```

> Después se discretiza la variable age_of_vehicle para poder usarla de manera correcta posteriormente.

```python
# bins = [0, 5, 10, 30, 122]
# labels = [0, 1, 2, 3]
# hipotesis2_dataset['age_of_vehicle'] = pd.cut(hipotesis2_dataset['age_of_vehicle'], bins=bins, labels=labels, right=True)
```

## Hipotesis 3🚩

### Tarjeta GOLD📀

Para llevar a cabo el prepocesado de los [datos](https://github.com/felipe123456777/Mineria-de-datos-Sistemas-Multiagentes/blob/main/Mineria-de-datos/Preprocesado_de_datos/%5BGOLD%5DLayer/Hipotesis_3/%5BGOLD%5DHIPOTESIS_3.csv) se tienen en cuenta los aquellos que son necesarios para abordar la hipótesis.
Estos datos se procesan utilizando los siguientes métodos:
> Se extraen las diferentes partes de los datasets que nos seran utiles a la hora de tratar la hipótesis.

```python
hipotesis3_dataset = pd.merge(collision_accidents, pollution_emissions, on=['year', 'Local Authority Code'], how='inner')
hipotesis3_dataset = hipotesis3_dataset.drop(["road_surface_conditions", "road_name"], axis=1)
hipotesis3_dataset["accident_count"] = hipotesis3_dataset.groupby(["Local Authority Code", "year"])["CO2 emissions"].transform("count")
```

> Después se eliminan los posibles registros duplicados teniendo en cuenta las columnas de local authority, code y year. Despues se obtiene la tasa de accidentes por cada 100 habitantes teniendo en cuenta la población censada de la zona a tratar.

```python
hipotesis3_dataset = hipotesis3_dataset.drop_duplicates(subset=["year", "Local Authority Code"])
hipotesis3_dataset["accident_rate_per_100k"] = round(hipotesis3_dataset["accident_count"] / hipotesis3_dataset["Population (thousands)"] * 100, 3)
hipotesis3_dataset["CO2 emissions"] = round(hipotesis3_dataset["CO2 emissions"], 3)
```
> Por último se extrae toda la información y se prepara para evaluar dicha hipótesis.

```python
hipotesis3_dataset = hipotesis3_dataset.drop(["accident_index"], axis=1)
final_hipotesis3_dataset = hipotesis3_dataset.pivot(
    index="Local Authority", 
    columns="year", 
    values=["CO2 emissions", "accident_rate_per_100k"]
)
final_hipotesis3_dataset.rename(columns={
    "CO2 emissions": "CO2_emissions"
}, inplace=True)

final_hipotesis3_dataset.columns = [
    f"{metric}_{year}" for metric, year in final_hipotesis3_dataset.columns
]
final_hipotesis3_dataset.reset_index(inplace=True)
```

## Hipotesis 4🚩

### Tarjeta GOLD📀

Para llevar a cabo el prepocesado de los [datos](https://github.com/felipe123456777/Mineria-de-datos-Sistemas-Multiagentes/blob/main/Mineria-de-datos/Preprocesado_de_datos/%5BGOLD%5DLayer/Hipotesis_4/%5BGOLD%5DHIPOTESIS_4.csv) se tienen en cuenta los aquellos que son necesarios para abordar la hipótesis.
Estos datos se procesan utilizando los siguientes métodos:
> Se extraen las diferentes partes de los datasets que nos seran utiles a la hora de tratar la hipótesis y se añade una nueva columna que nos permitirá contar los accidentes por carretera y por año.

```python
hipotesis4_dataset = pd.merge(collision_accidents_information, traffic_density, on=["year", "road_name", "Local Authority Code"], how="inner")
hipotesis4_dataset["accident_count"] = hipotesis4_dataset.groupby(["year", "road_name","Local Authority Code"]).transform("count")
hipotesis4_dataset = hipotesis4_dataset.drop_duplicates(subset=["year", "Local Authority Code", "road_name"])
```

> Después de añadir los accidentes del año anterior y reordenar las columnas resultantes, se eliminan tanto los valores de las carreteras que no tuvieron acciedentes el año anterior (son valores nulos), y también se elimina el año 2023 (por decisión del grupo).

```python
final_hipotisis4_dataset = final_hipotisis4_dataset.dropna(subset=['accident_count_last_year'])
final_hipotisis4_dataset["accident_count_last_year"] = final_hipotisis4_dataset[ "accident_count_last_year"].astype(int)
final_hipotisis4_dataset = final_hipotisis4_dataset[final_hipotisis4_dataset['year'] != 2023]
```