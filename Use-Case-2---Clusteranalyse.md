# Use Case 2 - Clusteranalyse:

Der zweite Auftrag der Unternehmensberatung betraf die Verhaltensweisen der Kunden des Unternehmens. Es sollte analysiert werden inwieweit zwischen den Untersuchungsobjekten 'Bewertung des Einkaufs' und  'Ausgaben eines Einkaufs' ein Muster zu erkennen ist. Im weiteren Verlauf der Clusteranalyse spielt auch das Geschlecht der Käufer eine Rolle, um mögliche Zusammenhänge herauszufinden. Ziel dieses Use Cases ist es, anhand der voneinander unabhängigen Variablen, Gruppen zu bilden, um das Verhalten der Kunden besser nachvollziehen zu können. Mit den Ergebnissen der Clusteranalyse sollen die Verkaufszahlen des Unternehmens unter zusätzlicher Verwendung von passenden Marketingstrategien gesteigert werden. 

### Was ist eine Clusteranalyse? 

Die Clusteranalyse ist ein Verfahren, welches im Rahmen des Data Minings verwendet wird. Unter Data Mining versteht man ein Strategie, die bei umfangreichen Datensätzen angewendet wird, um bisher unbekannte Muster und Beziehungen zwischen den verschiedenen Komponenten herauszufinden. Dafür werden verschiedene Methoden und Algorithmen auf die Daten angewendet (vgl. Henderson, o. D.). 

Das Ergebnis einer Clusteranalyse sind "Cluster", die aus gruppierten Untersuchungsobjekten bestehen, welche frei wählbar sind. Diese Cluster werden durch die Anwendung verschiedener Methoden und Algorithmen der Clusteranalyse auf den Datensatz gebildet. Clustering gehört zum 'Unsupervised Learning', weshalb der Datensatz aus nicht gelabelten Variablen bestehen sollte. Die Objekte werden anhand ihrer Eigenschaften gruppiert. Dabei gilt es zu beachten, dass die Cluster in sich möglichst homogen sein sollten, sich die verschiedenen Cluster aber in ihren Eigenschaften unterscheiden sollten. Das Ziel der explorativen Methode ist es neue Ähnlichkeiten in dem gewählten Datensatz zu finden. Diese Cluster werden im nächsten Schritt genauer analysiert, verglichen und beschrieben (vgl. Universität Zürich, 2018).

### Datenbeschaffung

Für das zweite Use Case sollten die Daten ebenfalls von 'Google Analytics' bezogen werden. Allerdings fiel nach mehreren Versuchen der Datenerstellung auf, dass sich die Daten des 'Google Merchandise Stores' aus mehreren Gründen nicht für die Clusteranalyse eigneten. Deswegen wurde für dieses Use Case der Datensatz 'Supermarket sales' von 'Kaggle' genutzt, welcher bereits als CSV-Datei zur Verfügung stand.  

### Datenbereinigung

Nachdem die CSV-Datei heruntergeladen wurde, konnte die 'Pandas-Bibliothek' in das 'Jupyter Notebook' importiert werden. Nun konnte der Datensatz importiert werden und zu einem 'Pandas-Dataframe' konvertiert werden.  

```Python
import pandas as pd

filepath = 'Verkaufszahlen_Kaggle.csv' 
df = pd.read_csv(filepath, decimal='.')
```
| Invoice ID | Branch | City | Customer type | Gender | Product line | Unit price | Quantity | Tax 5% | Total | Date | Time | Payment | cogs | gross margin percentage | gross income | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 750-67-8428 | A   | Yangon | Member | Female | Health and beauty | 74.69 | 7   | 26.1415 | 548.9715 | 1/5/2019 | 13:08 | Ewallet | 522.83 | 4.761904762 | 26.1415 | 9.1 |
| 226-31-3081 | C   | Naypyitaw | Normal | Female | Electronic accessories | 15.28 | 5   | 3.82 | 80.22 | 3/8/2019 | 10:29 | Cash | 76.4 | 4.761904762 | 3.82 | 9.6 |
| 631-41-3108 | A   | Yangon | Normal | Male | Home and lifestyle | 46.33 | 7   | 16.2155 | 340.5255 | 3/3/2019 | 13:23 | Credit card | 324.31 | 4.761904762 | 16.2155 | 7.4 |
| 123-19-1176 | A   | Yangon | Member | Male | Health and beauty | 58.22 | 8   | 23.288 | 489.048 | 1/27/2019 | 20:33 | Ewallet | 465.76 | 4.761904762 | 23.288 | 8.4 |

_Ausschnitt des Rohdatensatzes_

Der ursprüngliche Datensatz auf 'Kaggle' bestand aus 17 Spalten und 1000 Zeilen, jedoch waren nicht alle Spalten für die Clusteranalyse von Bedeutung, weshalb zuerst die nicht benötigten Spalten entfernt wurden mussten.

```Python
new_df = df.drop(columns=['Invoice ID', 'Branch', 'City', 'Customer type', 'Product line', 'Tax 5%', 'Date', 'Time', 'Payment', 'cogs', 'gross margin percentage', 'gross income', 'Quantity', 'Unit price' ])
```
|     | Gender | Total | Rating |
| --- | --- | --- | --- |
| 0   | Female | 548.9715 | 9.1 | 
| 1   | Female | 80.2200 | 9.6 | 
| 2   | Male | 340.5255 | 7.4 |
| 3   | Male | 489.0480 | 8.4 |

_Ausschnitt des Datensatzes mit den benötigten Spalten_

Nun beinhaltet der Datensatz insgesamt drei Spalten, von denen die Spalte  'Gender' die Werte 'Male' oder 'Female' annehmen kann. Die Variable 'Total' steht für die Gesamtausgaben eines Einkaufs des Kunden und die Spalte 'Rating gibt auf einer Skala von 1-10 an, wie der Kunde den Einkauf bewertet hat. 
Als letzten Schritt der Datenbereinigung sollten die 