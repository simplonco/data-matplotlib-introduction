---
title: "Matplotlib introduction - Solution"
description: "Réalise tes premiers graphiques en Python avec Matplotlib et son module PyPlot."
show_toc: true
parent: "Matplotlib introduction"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-matplotlib-introduction/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si tu obtiens des graphiques équivalents, ton code est tout aussi valable !

On part du DataFrame `df_weather` chargé au début du notebook :

```python
import matplotlib.pyplot as plt
import pandas as pd

link = "https://raw.githubusercontent.com/simplonco/data-matplotlib-introduction/main/data/weather2019.csv"
df_weather = pd.read_csv(link).iloc[:, [0, 1, 2, -3]]

df_weather['DATE'] = pd.to_datetime(df_weather['DATE'])
```

## ScatterPlot with 2 variables, title and legend

> Create a scatterplot with MAX (in red) and MIN (in blue) Temperatures on the same graph. X-axis stay "DATE" for both values. You have to add title and legend.

```python
plt.scatter(x = df_weather["DATE"], y = df_weather["MAX_TEMPERATURE_C"], c = 'red')
plt.scatter(x = df_weather["DATE"], y = df_weather["MIN_TEMPERATURE_C"], c = 'blue')
plt.title("MIN and MAX Temperatures")
plt.ylabel("Températures")
plt.legend(["Max", "Min"], title = "Températures", loc = "upper left")
plt.show()
```

Les deux `scatter` sont dessinés sur le même graphique, car ils sont définis avant le même `plt.show()`. La légende reprend les graphiques dans l'ordre où ils ont été tracés : d'abord `Max`, puis `Min`.

## 2 charts on the same figure

> Complete this code to have MAX and MIN Temperature in 2 charts, MAX on the left side and MIN on the right side. The X axis have to be the date of the year. Each graph must have a title, a legend for the colors, and of course, readable axis (ticks).

```python
fig, ax = plt.subplots(1, 2, figsize = (13, 4))

ax[0].scatter(x = df_weather["DATE"], y = df_weather["MAX_TEMPERATURE_C"], c = 'red')
ax[0].set_title("Temperature MAX")
ax[0].set_ylabel("Temperature MAX")
ax[0].set_yticks(range(-5, 41, 5))
ax[0].legend(["Max"])

ax[1].scatter(x = df_weather["DATE"], y = df_weather["MIN_TEMPERATURE_C"], c = 'blue')
ax[1].set_title("Temperature MIN")
ax[1].set_ylabel("Temperature MIN")
ax[1].set_yticks(range(-5, 41, 5))
ax[1].legend(["Min"])

plt.show()
```

`plt.subplots(1, 2)` crée une figure d'une ligne et deux colonnes : `ax[0]` est le graphique de gauche, `ax[1]` celui de droite.

Les températures vont de -1 °C à 39 °C. En donnant les mêmes graduations (`set_yticks`) aux deux graphiques, on peut comparer leurs hauteurs d'un coup d'œil : sans cela, chaque graphique aurait sa propre échelle.
