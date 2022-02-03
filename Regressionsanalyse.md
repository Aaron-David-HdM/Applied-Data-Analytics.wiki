# Use Case 4 - Regressionsanalyse:

Auftrag/Einleitung (Ohne extra Überschrift)

Ziel: Jährliche Einkäufe predicten


### Was ist eine Regressionsanalyse?

  

### Datenbeschaffung
Die Daten der Regressionsanalyse basieren ebenfalls auf dem bereinigten Datensatz der Clusteranalyse und wurden für den vierten Auftrag mit weiteren Spalten und generierten Werten angepasst. Die Werte von 'Total' eigneten sich dabei gut, um ein fiktives Jahreseinkommen von Kunden bilden zu können. Das Geschlecht und das Alter der Kunden konnten als zusätzliche, demografische Werte ebenso auf etwaige Zusammenhänge mit dem Kaufverhalten untersucht werden. Die Spalte 'Rating' wurde im weiteren Verlauf der Datenbereinigung durch eine generierte 'YearlyPurchases'-Spalte ersetzt, da die Bewertungen für diese Regressionsanalyse nicht benötigt wurden.


|     | Gender | Total | Rating | 
| --- | --- | --- | --- | 
| 0   | Female | 548.97 | 9.1 | 
| 1   | Female | 80.22 | 9.6 |
| 2   | Male | 340.53 | 7.4 | 
| 3   | Male | 489.05 | 8.4 | 
| 4   | Male | 634.38 | 5.3 | 

_Ausschnitt aus dem Rohdatensatz der Klassifikationsanalyse_

### Datenbereinigung

FÜr die Datenbereinigung wurde zunächst der Rohdatensatz sowie die für spätere Schritte benötigten Bibliotheken importiert.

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

_Ausschnitt aus dem Rohdatensatz der Klassifikationsanalyse nach dem Importieren_

Auch hier wurde automatisch die nicht benötigte 'Unnamed: 0'-Spalte erzeugt, welche im weiteren Verlauf wieder aus dem Datensatz entfernt wurde. Zunächst wurden jedoch die Daten für das jährliche Einkommen aus den Werten der 'Total'-Spalte erzeugt und deren Datentypen von Floats zu Integern abgeändert.

```python
df['YearlyIncome'] = df['Total'] * 10 
df = df.round({'YearlyIncome': 0})
df['YearlyIncome'] = df['YearlyIncome'] * 12

df[['YearlyIncome']] = df[['YearlyIncome']].apply(np.int64)
```
Im Anschluss wurden die Werte der 'Gender'-Spalte zu binären Werten umgewandelt.

```python
df['Male'] = pd.get_dummies(df['Gender'], drop_first = True)

df.drop(columns= ['Unnamed: 0', 'Gender', 'Total', 'Rating'], inplace = True)
```

