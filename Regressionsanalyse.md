# Use Case 4 - Regressionsanalyse:

Der vierte Auftrag bestand darin, die Anzahl jährlicher Käufe der Kunden anhand ihres jährlichen Einkommens und ihre Alters zu prognostizieren. Auch hier setzte sich das Zielgruppenalter aus 18- bis 34-jährigen Kunden zusammen.
Hierfür wurde die abhängige Variable 'YearlyPurchases' gewählt, die anhand der unabhängigen Variablen 'Age' und 'YearlyIncome' mittels Lasso-Regression vorhergesagt werden sollte. 

### Was ist eine Regressionsanalyse? (Stimmt das so? Es wird eine Funktion berechnet? Bitte nochmal checken.)

Die Regressionsanalyse wird verwendet, um Zusammenhänge zwischen mehreren Variablen anzugeben. Dabei ist zu beachten, dass mindestens eine der Variablen abhängig sein muss und eine unabhängig, weshalb auch von der "linearen Regression" gesprochen wird. 
Bei der Regressionsanalyse wird eine Funktion berechnet, welche anhand einer Geraden die Abhängigkeit der Variablen darstellt. Mit dieser Geraden können Vorhersagen für die abhängige Variable getroffen werden, indem bestimmte Werte für die unabhängige Variable eingesetzt werden, um einen statistischen Zusammenhang darzustellen (vgl. Statista, o. D.). 

### Datenbeschaffung
Die Daten der Regressionsanalyse basieren ebenfalls auf dem bereinigten Datensatz der Clusteranalyse und wurden für den vierten Auftrag mit weiteren Spalten und generierten Werten angepasst. Die Werte von 'Total' eigneten sich dabei gut, um ein fiktives Jahreseinkommen von Kunden bilden zu können. Das Geschlecht und das Alter der Kunden konnten als zusätzliche, demografische Werte ebenso auf etwaige Zusammenhänge mit dem Kaufverhalten untersucht werden. Die Spalte 'Rating' wurde im weiteren Verlauf der Datenbereinigung durch eine generierte 'YearlyPurchases'-Spalte ersetzt, da die Bewertungen für diese Regressionsanalyse nicht benötigt wurden.


|     | Gender | Total | Rating | 
| --- | --- | --- | --- | 
| 0   | Female | 548.97 | 9.1 | 
| 1   | Female | 80.22 | 9.6 |
| 2   | Male | 340.53 | 7.4 | 
| 3   | Male | 489.05 | 8.4 | 
| 4   | Male | 634.38 | 5.3 | 

_Ausschnitt aus dem Rohdatensatz für die Regressionsanalyse_

### Datenbereinigung

Für die Datenbereinigung wurde zunächst der Rohdatensatz zusammen mit den benötigten Programm-Bibliotheken importiert.

```python
import pandas as pd
import numpy as np

filepath = 'Rohdaten_UseCase_3.csv' # Dient auch als Rohdatensatz für Usecase 4
df = pd.read_csv(filepath, decimal='.')
```

|     | Unnamed: 0 | Gender | Total | Rating | 
| --- | --- | --- | --- | --- | 
| 0   | 1 | Female | 548.97 | 9.1 | 
| 1   | 2 | Female | 80.22 | 9.6 |
| 2   | 3 | Male | 340.53 | 7.4 | 
| 3   | 4 | Male | 489.05 | 8.4 | 
| 4   | 5 | Male | 634.38 | 5.3 | 

_Ausschnitt aus dem Rohdatensatz der Regressionsanalyse nach dem Importieren_

Auch hier wurde automatisch die nicht benötigte 'Unnamed: 0'-Spalte erzeugt, welche im weiteren Verlauf wieder aus dem Datensatz entfernt wurde. Zunächst wurden jedoch die Daten für das jährliche Einkommen aus den Werten der 'Total'-Spalte erzeugt, gerundet und deren Datentypen von Floats zu Integern abgeändert.

```python
df['YearlyIncome'] = df['Total'] * 10 
df = df.round({'YearlyIncome': 0})
df['YearlyIncome'] = df['YearlyIncome'] * 12

df[['YearlyIncome']] = df[['YearlyIncome']].apply(np.int64)
```
Im Anschluss wurden die Werte der 'Gender'-Spalte zu binären Werten umgewandelt und die nicht benötigten Spalten entfernt.

```python
df['Male'] = pd.get_dummies(df['Gender'], drop_first = True)

df.drop(columns= ['Unnamed: 0', 'Gender', 'Total', 'Rating'], inplace = True)
```
Danach wurden zufällige Alterswerte innerhalb des Zielgruppenalters von 18 bis 34 Jahren generiert. Um eine Reproduzierbarkeit zu gewährleisten, wurde bei dem Generieren der zufälligen Zahlen ein Seed vergeben.
```python
np.random.seed(1834)
df['Age'] = np.random.randint(18,35, size=len(df))
```
Die jährlichen Käufe wurden aus Zufallswerten zwischen 1 und 49 generiert. Auch hier wurde der zuvor verwendete Seed genutzt.

```python
df['YearlyPurchases'] = np.random.randint(1,50, size=len(df))
```

Für die spätere Aufteilung in den Trainings- und Testdatensatz wurde der Datensatz nochmals gemischt.

```python
df = df.sample(frac=1, random_state=1834).reset_index(drop=True)
```

Der Datensatz für die Regressionsanalyse sah nach der Bereinigung wie folgt aus.

|      |YearlyIncome|Male|Age|YearlyPurchases|
|------|------------|----|---|---------------|
|0     |26016       |0   |29 |44             |
|1     |8964        |0   |26 |46             |
|2     |91620       |0   |26 |7              |
|3     |15936       |0   |23 |5              |
|4     |102768      |0   |27 |20             |  

_Ausschnitt aus dem bereinigten Datensatz der Regressionsanalyse_

Anschließend wurde der Datensatz als CSV-Datei abgespeichert.
```python
df.to_csv('Einkommen_und_Verkaeufe_UseCase_4.csv', sep=',')
```

### Durchführung der Regressionsanalyse

Zuerst wurden die benötigten Programm-Bibliotheken importiert und die CSV-Datei mit dem bereinigten Datensatz gelesen.

```python
import pandas as pd
import numpy as np
from scipy import stats
import statsmodels.formula.api as smf
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
%matplotlib inline 
import seaborn as sns  

filepath = 'Einkommen_und_Verkaeufe_UseCase_4.csv' # Bereinigte Daten für Usecase 4
df = pd.read_csv(filepath, decimal='.')
```

Nach weiteren Untersuchungen des Datensatzes sowie dessen Werteverteilungen, mussten die Daten nochmals angepasst werden, damit gewisse Zusammenhänge erkennbar wurden. Dabei wurde zunächst das jährliche Einkommen sowie das Alter in Abhängigkeit von den jährlichen Käufen erhöht. Anschließend musste das Alter wieder auf ein Maximum von 34 Jahren gesetzt werden, damit sich die Alterswerte weiterhin innerhalb des Zielgruppenalters befanden.

```python
df.loc[df['YearlyPurchases'] < 13, 'YearlyIncome'] *= 2
df.loc[(df['YearlyPurchases'] < 24) & (df['YearlyPurchases'] > 12), 'YearlyIncome'] *= 3
df.loc[(df['YearlyPurchases'] < 35) & (df['YearlyPurchases'] > 23), 'YearlyIncome'] *= 4
df.loc[df['YearlyPurchases'] > 34, 'YearlyIncome'] *= 5

df.loc[df['YearlyPurchases'] < 13, 'Age'] += 2 
df.loc[(df['YearlyPurchases'] < 24) & (df['YearlyPurchases'] > 12), 'Age'] += 3 
df.loc[(df['YearlyPurchases'] < 35) & (df['YearlyPurchases'] > 23), 'Age'] += 4 
df.loc[df['YearlyPurchases'] > 34, 'Age'] += 5 

df.loc[df['Age'] >= 34, 'Age'] = 34
df[['YearlyIncome']] = df[['YearlyIncome']].apply(np.int64)
```

|   |Unnamed: 0|YearlyIncome|Male|Age|YearlyPurchases|
|---|----------|------------|----|---|---------------|
|0  |0         |130080      |0   |34 |44             |
|1  |1         |44820       |0   |31 |46             |
|2  |2         |183240      |0   |28 |7              |
|3  |3         |31872       |0   |25 |5              |
|4  |4         |308304      |0   |30 |20             |

_Ausschnitt aus dem angepassten Datensatz der Regressionsanalyse_

Der Datensatz wies nach dem Importieren erneut die 'Unnamed: 0'-Spalte auf, die im nächsten Schritt entfernt wurde.

```python
df.drop(columns= ['Unnamed: 0'], inplace = True)
```

Damit die Features und deren Abhängigkeiten zum Label weiter untersucht werden konnten, wurde eine Korrelationsmatrix erstellt.
```python
corr = df.corr()

mask = np.zeros_like(corr, dtype=bool)
mask[np.triu_indices_from(mask)] = True
cmap = sns.diverging_palette(220, 10, as_cmap=True)

sns.heatmap(corr, mask=mask, cmap=cmap, annot=True,  square=True, annot_kws={"size": 12});
```
![Korrelations-Heatmap der Regressionsanalyse](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Korrelations_Heatmap_Regressionsanalyse.png)  
_Abbildung X: Korrelations-Heatmap der Regressionsanalyse_

Die Korrelationsmatrix wies keine sonderlich großen Abhängigkeiten auf. Der höchste Korrelationskoeffizienten von 0,36 trat bei den jährlichen Käufen in Abhängigkeit von dem jährlichen Einkommen auf. Auch das Alter der Käufer im Zusammenhang mit den jährlichen Einkäufen lag lediglich bei einem Korrelationskoeffizienten von 0,2. Der Rest der Features wies keine nennenswerte Korrelation mit dem Label auf. 

Nach dem Analysieren der Korrelationsmatrix wurden weitere Plots und Graphen erstellt. Diese sollten dem Aufzeigen neuer Zusammenhänge dienen, bestätigten jedoch nur die bereits bekannten Zusammenhänge, dass ältere Menschen mehr verdienten und mehr Käufe tätigten.


```python
sns.scatterplot(data=df, x="YearlyIncome", y="YearlyPurchases")
```
![Scatterplot der Regressionsanalyse](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Scatterplot_Regressionsanalyse.png)  
_Abbildung X: Scatterplot der Regressionsanalyse_


```python
sns.pairplot(data=df, hue="Male");
```
![Pairplot der Regressionsanalyse](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Pairplot_Regressionsanalyse.png)  
_Abbildung X: Pairplot der Regressionsanalyse_


```python
sns.jointplot(x="YearlyIncome", y="YearlyPurchases", hue="Male", data=df);
```
![Jointplot der Regressionsanalyse](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Jointplot_Regressionsanalyse.png)  
_Abbildung X: Jointplot der Regressionsanalyse_

Für die Durchführung der Regressionsanalyse wurde zunächst das Label bestimmt.

```python
y = df['YearlyPurchases']
```
Im nächsten Schritt wurde die 'Dummy'-Variable 'Male' sowie das Label 'YearlyPurchases' aus dem Datensatz entfernt. Die 'Dummy'-Variable hätte an dieser Stelle gespeichert werden können. Im Zuge dieser Regression wurde dieses Feature jedoch aus dem Datensatz entfernt, da es laut Korrelations-Matrix keinen Zusammenhang zu dem Label aufwies.

```python
X_numerical = df.drop(['YearlyPurchases', 'Male'], axis=1)
```

Danach wurde eine Liste mit allen numerischen Features für die spätere Standardisierung angelegt.

```python
list_numerical = X_numerical.columns
list_numerical
```
Vor dem Aufteilen der Daten in den Trainings- und Testdatensatz wurden die Daten nochmals auf Null-Werte überprüft.

```python
X = pd.DataFrame(X_numerical)
X.info()
```
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1000 entries, 0 to 999
Data columns (total 2 columns):
 #   Column        Non-Null Count  Dtype
---  ------        --------------  -----
 0   YearlyIncome  1000 non-null   int64
 1   Age           1000 non-null   int64
dtypes: int64(2)
memory usage: 15.8 KB
```
Der Datensatz wies keinerlei Null-Werte auf und die Datentypen waren ebenfalls korrekt. Somit konnten die Daten nun auf den Trainings- und Testdatensatz aufgeteilt werden. Dazu wurden zunächst die benötigten 'sklearn'-Funktionen importiert. Der Daten-'Split' wurde mit einem Verhältnis von 70% Trainingsdaten und 30% Testdaten durchgeführt.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=10)
```

|   |YearlyIncome|Age|
|---|------------|---|
|742 |84624       |29 |
|676 |386064      |34 |
|571 |281988      |28 |
|99 |51120       |34 |
|78 |302016      |22 |

_Ausschnitt aus dem Trainingsdatensatz_

Im Anschluss wurden alle numerischen Features standardisiert, um einem 'Data Leakage' entgegenzuwirken. Bei einem 'Data Leakage' handelt es sich um ungleich vorliegende Informationen bei dem Trainings- beziehungsweise Testdatensatz. Wenn die Trainingsdaten Informationen enthalten, die dem Modell beim Prognostizieren des Labels nicht vorliegen, kann es zu deutlichen Unterschieden zwischen den Ergebnissen des Trainings- und Testdurchlaufes kommen. Dies soll durch die Standardisierung verhindert werden.
Zunächst wurde die 'StandardScaler'-Funktion von 'sklearn' importiert und mit Hilfe der im Vorfeld angelegten Liste aller numerischen Features standardisiert. 

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler().fit(X_train[list_numerical]) 

X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])
```

|      |YearlyIncome|Age|
|------|------------|---|
|742   |-0.470103   |0.023870|
|676   |2.012095    |1.168310|
|571   |1.155084    |-0.205018|
|99    |-0.745990   |1.168310|
|78    |1.320004    |-1.578347|

_Ausschnitt aus den standardisierten Features 'YearlyIncome' und 'Age'_

Nach der Standardisierung konnte der erste Durchlauf der Lasso-Regression mit einem willkürlichen Alpha-Wert von 1 durchgeführt werden. Dazu wurde zunächst die Lasso-Methode von 'sklearn' importiert und anschließend das Modell mit den Trainingsdaten trainiert.

```python
from sklearn.linear_model import Lasso

reg = Lasso(alpha=1)
reg.fit(X_train, y_train)
```

### Interpretation und Verbesserung der Lasso-Regression

Nach dem Trainieren und Testen des Modells wurden zunächst die R²-Werte ausgegeben. Der R²-Wert wird als ein statistisches Maß genutzt, um zu beschreiben, wie nah die von dem Modell erzeugte Regressionslinie an den Datenpunkten liegt und wie gut das lineare Modell an eine Gruppe von Beobachtungen angepasst ist. 

```python
print('R squared training set', round(reg.score(X_train, y_train)*100, 2))
print('R squared test set', round(reg.score(X_test, y_test)*100, 2))

>>> R squared training set 16.56
>>> R squared test set 13.86
```
Beim ersten Durchlauf der Lasso-Regression, erzielte das Modell mit dem Trainingsdatensatz einen R²-Wert von 16,56% und mit dem Testdatensatz einen R²-Wert von 13,86%. Die R²-Werte waren leider nicht sonderlich gut.
Ein niedriger R²-Wert gilt allerdings nicht grundsätzlich als schlecht. Er zeigt aber auf jeden Fall, dass das Model schlecht an die Daten angepasst ist und Schwierigkeiten hat, die Streuung der Antwortvariable zu erklären.

Als nächstes wurde die mittlere quadratische Abweichung (Mean-Squared-Error) ausgegeben, die den Schätzfehler des Modells beschreibt.
```Python
from sklearn.metrics import mean_squared_error

# Trainings data
pred_train = reg.predict(X_train)
mse_train = mean_squared_error(y_train, pred_train)
print('MSE training set', round(mse_train, 2))

# Test data
pred = reg.predict(X_test)
mse_test =mean_squared_error(y_test, pred)
print('MSE test set', round(mse_test, 2))

>>> MSE training set 152.22
>>> MSE test set 168.43
```

Um darzustellen, wie sehr die Schätzung durchschnittlich von dem tatsächlichen Wert abweicht, wurde zusätzlich die Wurzel der mittleren Fehlerquadratsumme (RSME) berechnet.

```python
rmse = np.sqrt(mean_squared_error(y_test,pred))
print(rmse)

>>> 12.978225869866707
```
Der RMSE-Wert war, im Bezug auf diesen UseCase und dessen Daten, doch ziemlich groß. Ein Versuch das Modell und dessen Ergebnis zu verbessern bestand darin, den zuvor willkürlich gewählten Alpha-Wert durch den optimalen Alpha-Wert zu ersetzten. Dieser konnte mit Hilfe einer 'K-fold cross validation' ermittelt werden. 


```python
from sklearn.linear_model import LassoCV

model = LassoCV(cv=5, random_state=0, max_iter=10000)

# Fit model
model_ = model.fit(X_train, y_train)

model.alpha_

>>> 0.004913849297115946
```

Nach dem Ermitteln des optimalen Alpha-Wertes wurde die Lasso-Regression mit diesem erneut durchgeführt.

```python
lasso_best = Lasso(alpha=model.alpha_)
lasso_best.fit(X_train, y_train)
```
```python
print('R squared training set', round(lasso_best.score(X_train, y_train)*100, 2))
print('R squared test set', round(lasso_best.score(X_test, y_test)*100, 2))

>>> R squared training set 17.61
>>> R squared test set 13.79
```
Leider wies der R²-Wert mit 17,62 beziehungsweise 13,79 keinen deutlich besseren Wert auf und verblieb somit deutlich unter dem gewünschten Ergebnis. 

Anhand dieses Models können keine verlässlichen Vorhersagen bezüglich der jährlichen Käufe anhand des jährlichen Einkommens und des Alters der Kunden getroffen werden. Um das Problem dieses Modells beziehungsweise dieses Datensatzes zu visualisieren, wurde ein lm-Plot mit dem Einkommen auf der X-Achse und den Käufen auf der Y-Achse erstellt. 

```python
sns.lmplot(x='YearlyIncome', y='YearlyPurchases', data=df, line_kws={'color':'red'}, height=5, ci=None);
```
![lm-Plot der Regressionsanalyse](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/lm-plot_Regressionsanalyse.png)  
_Abbildung X: lm-Plot der Regressionsanalyse_

Anhand des lm-Plots und der darin enthaltenen Regressionslinie kann die starke Streuung der Datenpunkte gesehen werden. Diese Streuung macht es dem Modell beinahe unmöglich, vernünftige Prognosen zu treffen. Daher sind die Dverwendeten Daten dieser Regressionsanalyse vermutlich nicht geeignet. Abschließend kann gesagt werden, dass dieses Modell kein brauchbares Ergebnis liefert und somit auch keinen Mehrwert für das Unternehmen darstellt.