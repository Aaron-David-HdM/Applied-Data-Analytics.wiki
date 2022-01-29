# Use Case 2 - Clusteranalyse:

Der zweite Auftrag der Unternehmensberatung betraf die Verhaltensweisen der Kunden des Unternehmens. Es sollte analysiert werden inwieweit zwischen den Untersuchungsobjekten 'Bewertung des Einkaufs' und  'Ausgaben eines Einkaufs' ein Muster zu erkennen ist. Im weiteren Verlauf der Clusteranalyse spielt auch das Geschlecht der Käufer eine Rolle, um mögliche Zusammenhänge herauszufinden. Ziel dieses Use Cases ist es, anhand der voneinander unabhängigen Variablen, Gruppen zu bilden, um das Verhalten der Kunden besser nachvollziehen zu können. Mit den Ergebnissen der Clusteranalyse sollen die Verkaufszahlen des Unternehmens unter zusätzlicher Verwendung von passenden Marketingstrategien gesteigert werden. 

### Was ist eine Clusteranalyse? 

Die Clusteranalyse ist ein Verfahren, welches im Rahmen des Data Minings verwendet wird. Unter Data Mining versteht man ein Strategie, die bei umfangreichen Datensätzen angewendet wird, um bisher unbekannte Muster und Beziehungen zwischen den verschiedenen Komponenten herauszufinden. Dafür werden verschiedene Methoden und Algorithmen auf die Daten angewendet (vgl. Henderson, o. D.). 

Das Ergebnis einer Clusteranalyse sind "Cluster", die aus gruppierten Untersuchungsobjekten bestehen, welche frei wählbar sind. Diese Cluster werden durch die Anwendung verschiedener Methoden und Algorithmen der Clusteranalyse auf den Datensatz gebildet. Clustering gehört zum 'unsupervised Learning', weshalb der Datensatz aus nicht gelabelten Variablen bestehen sollte. Die Objekte werden anhand ihrer Eigenschaften gruppiert. Dabei gilt es zu beachten, dass die Cluster in sich möglichst homogen sein sollten, sich die verschiedenen Cluster aber in ihren Eigenschaften unterscheiden sollten. Das Ziel der explorativen Methode ist es neue Ähnlichkeiten in dem gewählten Datensatz zu finden. Diese Cluster werden im nächsten Schritt genauer analysiert, verglichen und beschrieben (vgl. Universität Zürich, 2018).

### Datenbeschaffung

Für das zweite Use Case sollten die Daten ebenfalls von 'Google Analytics' bezogen werden. Allerdings fiel nach mehreren Versuchen der Datenerstellung auf, dass sich die Daten des 'Google Merchandise Stores' aus mehreren Gründen nicht für die Clusteranalyse eigneten. Deswegen wurde für dieses Use Case der Datensatz 'Supermarket sales' von 'Kaggle' genutzt, welcher bereits als CSV-Datei zur Verfügung stand.  

### Datenbereinigung

Nachdem die CSV-Datei heruntergeladen wurde, konnte die 'Pandas-Bibliothek' in das 'Jupyter Notebook' importiert werden. Nun konnte der Datensatz importiert werden und zu einem 'Pandas-Dataframe' konvertiert werden. 
Der ursprüngliche Datensatz auf 'Kaggle' bestand aus 17 Spalten und 1000 Zeilen, jedoch waren nicht alle Spalten für die Clusteranalyse von Bedeutung, weshalb zuerst die nicht benötigten Spalten entfernt wurden mussten. 

```Python
import pandas as pd

filepath = 'Verkaufszahlen_Kaggle.csv' 
df = pd.read_csv(filepath, decimal='.')
```
