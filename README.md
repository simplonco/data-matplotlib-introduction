---
title: "Matplotlib introduction"
description: "Réalise tes premiers graphiques en Python avec Matplotlib et son module PyPlot."
show_toc: true
---

## Introduction

Matplotlib est une bibliothèque de traçage de graphiques. Pyplot est un module de Matplotlib qui fournit une interface de type MATLAB. Matplotlib est conçu pour être utilisable comme MATLAB, avec la possibilité d'utiliser Python, et l'avantage d'être libre et gratuit.

## Objectifs

- ✅ Apprendre à utiliser MatPlotLib
- ✅ Réaliser ses premiers graphiques avec Python

## Connaissances théoriques

### Premier graphique

MatPlotLib fonctionne avec Python. Tu pourrais tracer des graphiques à partir de listes, de dictionnaires, ou d'arrays NumPy. Dans la pratique, tu utiliseras souvent des DataFrames Pandas.  
PyPlot est un module de MatPlotLib. Tu utiliseras exclusivement PyPlot. La convention est de renommer PyPlot avec l'alias `plt`.

```python
import matplotlib.pyplot as plt
```

Le principe de la syntaxe de MatPlotLib est le suivant :

1. Tu choisis la fonction correspondant au graphique que tu veux réaliser. Par exemple `scatter` pour un nuage de points, ou `bar` pour un graphique en barres.
2. Tu définis les abscisses (x) et les ordonnées (y)
3. Tu indiques à PyPlot d'afficher le graphique avec `plt.show()`

Ici, nous traçons un graphique avec la colonne 1 en abscisse et la colonne 2 en ordonnée.

```python
plt.scatter(x = df["column1"], y = df["column2"] )
plt.show()
```

![](images/premier-graphique.png)

### Formes et couleurs

Tu peux modifier les couleurs en utilisant le paramètre `color` ou `c` suivant les graphiques. Tu peux aussi modifier le type de marqueur avec le paramètre `marker`.

```python
plt.scatter(x = df["column1"], y = df["column2"], color = "green", marker = "*" )
plt.show()
```

![](images/formes-et-couleurs.png)

Dans MatPlotLib, **tout est paramétrable**. Ça fait un énorme nombre de fonctions et paramètres. Ça ne sert donc à rien de tout retenir, il vaut mieux aller lire la documentation suivant les besoins. Voici quelques ressources utiles :

**Liste des marqueurs**

[https://matplotlib.org/stable/api/markers_api.html](https://matplotlib.org/stable/api/markers_api.html)
{:.alert-info}

**Liste des couleurs**

[https://matplotlib.org/stable/gallery/color/named_colors.html](https://matplotlib.org/stable/gallery/color/named_colors.html)
{:.alert-info}

**Des dizaines d'exemples de graphiques**

Tu peux réutiliser le code de chaque graphique. Attention, ce site référence aussi des graphiques tracés avec Seaborn, une autre bibliothèque que tu verras bientôt. Pour l'instant, reste concentré sur MatPlotLib.

[https://python-graph-gallery.com/](https://python-graph-gallery.com/)
{:.alert-info}

### Graphiques empilés

Tu peux superposer deux graphiques, simplement en définissant deux graphiques avant d'indiquer `plt.show()`.

```python
plt.scatter(x = df["column1"], y = df["column2"], color = "red", marker = "*" )
plt.scatter(x = df["column1"], y = df["column3"])
plt.show()
```

![](images/graphiques-empiles.png)

Tu peux aussi superposer des graphiques différents :

```python
plt.scatter(x = df["column1"], y = df["column2"])
plt.bar(x = df["column1"], height = df["column3"], color = "red")
plt.show()
```

![](images/graphiques-differents-empiles.png)

### Graphiques côte à côte

Pour afficher plusieurs graphiques côte à côte, voici les étapes :

1. Tu définis une **figure** avec la fonction `figure`, qui contiendra plusieurs graphiques
2. Tu définis ensuite chacun des graphiques, comme dans le chapitre précédent. Chaque graphique est un `subplot` au singulier.
3. Tu affiches la figure

```python
# Définition de la figure
# Le paramètre figsize permet de définir la largeur et la hauteur de la figure
plt.figure(figsize = (10,5))

# Définition du premier graphique
plt.subplot(121)
plt.scatter(x = df["column1"], y = df["column2"])

# Définition du second graphique
plt.subplot(122)
plt.bar(x = df["column1"], height = df["column3"], color = "green")

plt.show()
```

![](images/subplots-cote-a-cote.png)

**Comment sait-on quel subplot est celui de gauche ?**  
À chaque définition de subplot, tu indiques un numéro à 3 chiffres :

- le nombre de lignes
- le nombre de colonnes
- la position du graphique, en comptant de gauche à droite puis de haut en bas

Ainsi si on change en 2 lignes et une colonne, nous obtenons cela :

```python
# Définition de la figure
# Le paramètre figsize permet de définir la largeur et la hauteur de la figure
plt.figure(figsize = (10,5))

# Définition du premier graphique
plt.subplot(211)
plt.scatter(x = df["column1"], y = df["column2"])

# Définition du second graphique
plt.subplot(212)
plt.bar(x = df["column1"], height = df["column3"], color = "green")

plt.show()
```

![](images/subplots-deux-lignes.png)

Voici un rappel du fonctionnement :

![](images/rappel-subplots.png)

**Tu trouveras parfois cette seconde syntaxe, équivalente**

La fonction `subplots`, au pluriel, crée en une seule fois la figure et tous ses graphiques.

```python
# Définition de la figure en indiquant le nombre de lignes et de colonnes
fig, ax = plt.subplots(figsize = (10,5), nrows= 2, ncols = 1)

# Définition du premier graphique
ax[0].scatter(x = df["column1"], y = df["column2"])

# Définition du second graphique
ax[1].bar(x = df["column1"], height = df["column3"], color = "green")

plt.show()
```

### Titre, axes et légendes

Tout est personnalisable avec MatPlotLib, donc la syntaxe est immense. Quelques précisions en commentaire dans le code.

```python
fig, ax = plt.subplots(1, 2, figsize = (10,5))
# On peut ajouter un titre à la figure
# Il existe énormément de paramètres (police, couleur, italique, etc...)
# Ici nous utilisons "size" pour la taille
fig.suptitle("Figure title", size = 22)

# Définition du premier graphique
ax[0].scatter(x = df["column1"], y = df["column2"])
# On peut ajouter un titre à chacun des graphiques
ax[0].set_title("title of viz 1")

# Définition du second graphique
ax[1].bar(x = df["column1"], height = df["column3"], color = "green")
# On peut définir la fréquence des "ticks" sur chacun des axes
ax[1].set_xticks(range(0,400, 100))
# Et ajouter une légende
ax[1].legend(['column2'])

plt.show()
```

![](images/titre-axes-legendes.png)

## Ressources

Quelques excellents cheatsheets :

- [https://github.com/matplotlib/cheatsheets](https://github.com/matplotlib/cheatsheets)
- [https://www.kaggle.com/code/themlphdstudent/cheatsheet-matplotlib-charts](https://www.kaggle.com/code/themlphdstudent/cheatsheet-matplotlib-charts)
- [https://github.com/rougier/scientific-visualization-book](https://github.com/rougier/scientific-visualization-book)

## Challenge

Crée une copie de [Matplotlib introduction](https://colab.research.google.com/github/simplonco/data-matplotlib-introduction/blob/main/challenge.ipynb).

Il ne te reste plus qu'à remplir toutes les missions qu'il contient.

Tu trouveras aussi toutes les missions du notebook ci-dessous. Les consignes sont en anglais.

Commence par exécuter ce code, qui charge des données météo de 2019 dans un DataFrame `df_weather` (colonnes `DATE`, `MAX_TEMPERATURE_C`, `MIN_TEMPERATURE_C` et `OPINION`) :

```python
import matplotlib.pyplot as plt
import pandas as pd

link = "https://raw.githubusercontent.com/simplonco/data-matplotlib-introduction/main/data/weather2019.csv"
df_weather = pd.read_csv(link).iloc[:, [0, 1, 2, -3]]

df_weather['DATE'] = pd.to_datetime(df_weather['DATE'])
df_weather.head()
```

### ScatterPlot with 2 variables, title and legend

First of all, you have to create a scatterplot with MAX (in red) and MIN (in blue) Temperatures on the same graph.

X-axis stay "DATE" for both values.

You have to add title and legend.

```python
# Complete the code below :

plt.scatter(x = df_weather["DATE"], y = df_weather["MAX_TEMPERATURE_C"], c = 'green')
plt.scatter(    ) # You have to complete this code. You could probably try to copy the previous line, and change max temperature by min temperature ?
plt.show()
```

Here is an example of what is expected :

![](images/sortie-attendue-scatterplot-min-max.png)

### 2 charts on the same figure

Now, complete this code to have MAX and MIN Temperature in 2 charts, MAX on the left side and MIN on the right side.

The X axis have to be the date of the year.

Each graph must have a title, a legend for the colors, and of course, readable axis (ticks).

Here is an example of what is expected :

![](images/sortie-attendue-deux-graphiques.png)

### Critères de réussite

- Toutes les missions sont effectuées.

---

[Voir la solution](solution){:.alert-info}
