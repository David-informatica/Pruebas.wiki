> [!IMPORTANT]
> El objetivo de este análisis es evaluar si, en los accidentes ocurridos en el Reino Unido, la gravedad tiende a aumentar bajo ciertas condiciones específicas:
> - **Antigüedad elevada del vehículo involucrado.**
> - **Condiciones deficientes de la carretera.**
> - **El vehículo involucrado es una motocicleta.**

En primer lugar, se investigará si existe una relación significativa entre estas variables mediante análisis exploratorio y estadístico. Posteriormente, se aplicará un modelo de clustering para identificar patrones relevantes, como la concentración de casos en los que estas características se combinan, contribuyendo a accidentes más graves.

### Análisis exploratorio y visualización de datos
A continuación, se describe el análisis realizado para entender los datos y explorar su relación:

#### Visualización de la gravedad por antigüedad del vehículo
> Se generan gráficos para observar la antiguedad del vehiculo y su relación con el grado de gravedad.
```python
# Visualización de la antigüedad del vehículo y gravedad del accidente
sns.boxplot(x="Gravedad", y="Antigüedad_vehículo", data=df)
plt.title("Relación entre la gravedad del accidente y la antigüedad del vehículo")
plt.show()
```

#### Evaluación del impacto de las condiciones de la carretera
> Se observa mediante graficos que muestran las condiciones de las carreteras en las zonas donde se estan analizando los accidentes.
```python
sns.countplot(x="Condiciones_carretera", hue="Gravedad", data=df)
plt.title("Impacto de las condiciones de la carretera en la gravedad del accidente")
plt.show()
```
> Después se realiza la misma acción con la relación entre el tipo de vehículo y la severidad.
```python
sns.barplot(x="Tipo_vehículo", y="Gravedad", data=df)
plt.title("Gravedad de accidentes según el tipo de vehículo")
plt.show()
```
#### Clustering de datos
> Se utiliza el algoritmo K-Modes para realizar agrupamientos en función de las características mencionadas, como el tipo de vehículo, las condiciones de la carretera y la antigüedad del vehículo.
```python
from kmodes.kmodes import KModes

km = KModes(n_clusters=3, init="Huang", n_init=5, verbose=1)
clusters = km.fit_predict(df[["Antigüedad_vehículo", "Condiciones_carretera", "Tipo_vehículo"]])
df["Cluster"] = clusters
```

#### Conclusiones preliminares
Los análisis muestran que:
- Antigüedad del vehículo: Los vehículos más antiguos tienden a estar involucrados en accidentes más graves.
- Condiciones de la carretera: Las carreteras en mal estado contribuyen significativamente a la gravedad de los accidentes.
- Tipo de vehículo: Las motocicletas están asociadas con una mayor proporción de accidentes fatales.