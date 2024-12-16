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