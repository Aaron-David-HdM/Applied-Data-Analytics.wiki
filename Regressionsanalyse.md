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