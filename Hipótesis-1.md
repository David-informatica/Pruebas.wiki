> [!IMPORTANT]
> En primer lugar, para esta hipótesis, se llevará a cabo la comprobación de la relación entre la tasa de mortalidad por cada 100,000 habitantes en accidentes de tráfico y un factor económico: el PIB per cápita. 

### Alcance
- **Geográfico:** Europa, Norteamérica y África.
- **Temporal:** Desde el año 2013 hasta el 2019.

Con estos criterios definidos, se realiza un estudio en profundidad para validar la hipótesis.

### Análisis exploratorio y visualización de datos
A continuación, se describe el análisis realizado para entender los datos y explorar su relación:

#### Visualización inicial
> Se generan gráficos para observar tendencias y posibles relaciones.
```python
# Gráfico de dispersión
sns.scatterplot(x="PIB_per_capita", y="Tasa_de_mortalidad", data=data)
plt.title("Relación entre PIB per cápita y tasa de mortalidad por accidentes")
plt.xlabel("PIB per cápita")
plt.ylabel("Tasa de mortalidad por accidentes")
plt.show()
```

#### Evaluación de la hipótesis
> Se emplearon métodos estadísticos y técnicas de agrupamiento para evaluar la hipótesis y comprobar si existe una correlación significativa entre las variables. Esto incluyó el cálculo de coeficientes de correlación y el uso de PCA y K-Means para identificar patrones.
```python
# Calcular correlación
correlation = data["PIB_per_capita"].corr(data["Tasa_de_mortalidad"])
print(f"Coeficiente de correlación: {correlation:.2f}")

# PCA para reducción de dimensionalidad
scaler = StandardScaler()
scaled_data = scaler.fit_transform(data[["PIB_per_capita", "Tasa_de_mortalidad"]])
pca = PCA(n_components=2)
pca_data = pca.fit_transform(scaled_data)

# Clustering con K-Means
kmeans = KMeans(n_clusters=3)
kmeans.fit(pca_data)
data["Cluster"] = kmeans.labels_
```
#### Conclusiones preliminares
Los análisis muestran que:

- Existe una relación inversa entre el PIB per cápita y la tasa de mortalidad en accidentes de tráfico, siendo más fuerte en países de Europa.
- Los datos de África presentan variabilidad, posiblemente debido a factores socioeconómicos adicionales.