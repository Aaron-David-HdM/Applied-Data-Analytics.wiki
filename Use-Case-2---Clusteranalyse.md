# Use Case 2 - Clusteranalyse:

Der zweite Auftrag der Unternehmensberatung betraf die Verhaltensweisen der Kunden des Unternehmens. Es sollte analysiert werden inwieweit zwischen den Untersuchungsobjekten 'Bewertung des Einkaufs' und  'Ausgaben eines Einkaufs' ein Muster zu erkennen ist. Im weiteren Verlauf der Clusteranalyse spielte auch das Geschlecht der Käufer eine Rolle, um mögliche Zusammenhänge aufzuzeigen. Ziel dieses Use Cases ist es, anhand der voneinander unabhängigen Variablen, Gruppen zu bilden, um das Verhalten der Kunden besser nachvollziehen zu können. Mit den Ergebnissen der Clusteranalyse sollen die Verkaufszahlen des Unternehmens unter zusätzlicher Verwendung von passenden Marketingstrategien gesteigert werden. 

### Was ist eine Clusteranalyse? 

Die Clusteranalyse ist ein Verfahren, welches im Rahmen des Data Minings verwendet wird. Unter Data Mining versteht man ein Strategie, die bei umfangreichen Datensätzen angewendet wird, um bisher unbekannte Muster und Beziehungen zwischen den verschiedenen Komponenten aufzuzeigen. Dafür werden verschiedene Methoden und Algorithmen auf die Daten angewendet (vgl. Henderson, o. D.). 

Das Ergebnis einer Clusteranalyse sind "Cluster", die aus gruppierten Untersuchungsobjekten bestehen, welche frei wählbar sind. Diese Cluster werden durch die Anwendung verschiedener Methoden und Algorithmen der Clusteranalyse auf den Datensatz gebildet. Clustering gehört zum 'Unsupervised Learning', weshalb der Datensatz aus nicht gelabelten Variablen bestehen sollte. Die Objekte werden anhand ihrer Eigenschaften gruppiert. Dabei gilt es zu beachten, dass die Cluster in sich möglichst homogen sein sollten, sich die verschiedenen Cluster aber in ihren Eigenschaften unterscheiden sollten. Das Ziel der explorativen Methode ist es, neue Ähnlichkeiten in dem gewählten Datensatz zu finden. Diese Cluster werden im nächsten Schritt genauer analysiert, verglichen und beschrieben (vgl. Universität Zürich, 2018).

### Datenbeschaffung

Für den zweiten Use Case sollten die Daten ebenfalls von 'Google Analytics' bezogen werden. Allerdings fiel nach mehreren Versuchen der Datenerstellung auf, dass sich die Daten des 'Google Merchandise Stores' nicht für die Clusteranalyse eigneten. Deswegen wurde für diesen Use Case der Datensatz 'Supermarket sales' von 'Kaggle' genutzt, welcher bereits als CSV-Datei zur Verfügung stand.  

### Datenbereinigung

Nachdem die CSV-Datei heruntergeladen wurde, konnte die 'Pandas'-Bibliothek in das 'Jupyter Notebook' importiert werden. Nun konnte der Datensatz geladen und zu einem 'Pandas'-Dataframe konvertiert werden.  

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

Der ursprüngliche Datensatz auf 'Kaggle' bestand aus 17 Spalten und 1000 Zeilen, jedoch waren nicht alle Spalten für diese Clusteranalyse von Bedeutung, weshalb zuerst die nicht benötigten Spalten entfernt werden mussten.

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

Nun beinhaltete der Datensatz insgesamt drei Spalten, von denen die Spalte  'Gender' die Werte 'Male' oder 'Female' annehmen kann. Die Variable 'Total' steht für die Gesamtausgaben eines Einkaufs des Kunden und die Spalte 'Rating' gibt auf einer Skala von 1-10 an, wie der Kunde den Einkauf bewertet hat. 
Als letzten Schritt der Datenbereinigung sollten die Werte der Spalte 'Total' auf zwei Nachkommastellen gerundet werden. 

```Python
new_df = new_df.round({'Total': 2})
```
Der letzte Schritt der Datenbereinigung bestand darin, den entstandenen Datensatz als CSV-Datei abzuspeichern. 

### Durchführung der Clusteranalyse am gesamten Datensatz

Zuerst mussten die benötigten Bibliotheken, darunter 'Pandas' und 'Matplotlib' geladen werden, bevor der zuvor bereinigte Datensatz in das 'Jupyter Notebook' geladen werden konnte. 

```Python
%matplotlib inline

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns 

from sklearn import datasets
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.cluster import AgglomerativeClustering
from yellowbrick.cluster import SilhouetteVisualizer

filepath = 'Verkaufszahlen.csv' # Bereinigte Verkaufszahlen für Usecase 2
df = pd.read_csv(filepath, decimal='.')
```
Im Anschluss wurde das Feature 'Total' umbenannt in 'Total_expences', da diese Benennung eindeutiger den Inhalt der Spalte angibt.
Um die Daten zu veranschaulichen wurde ein 'Pairplot' der Daten erstellt. 

```Python
sns.pairplot(df, hue='Gender', aspect=2)
```

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Pairplot_Clustering.PNG" alt="Pairplot CLustering" width="600" height="300"/>

_Abbildung X: Pairplot zum Gesamtdatensatz der Clusteranalyse_

Auf diesem 'Pairplot' ist zu erkennen, dass eine gleichmäßige Verteilung der Werte vorliegt. Es sind nur minimale Unterschiede zwischen den Geschlechtern der Einkäufer zu erkennen. Allerdings lässt sich sagen, dass die Ausgaben bei einem Kauf nach oben hin abnehmen und es somit mehr Käufe gibt, bei denen vergleichsweise wenig Geld ausgegeben wurde. 

Um dies zu verdeutlichen wurde ein 'Scatterplot' erstellt, welcher auf der X-Achse die 'Total Expences' der Einkäufe und auf der Y-Achse die mit dem Einkauf verbundene Bewertung angibt. 

```Python
sns.scatterplot(x='Total_expenses', y='Rating', data=df);
```
<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Scatterplot_Clustering.PNG" alt="Scatterplot CLustering" width="400" height="250"/>

_Abbildung X: Scatterplot zu den Gesamtausgaben der Kunden und deren Bewertung_

Als nächstes wurde eine Standardisierung der Daten vorgenommen, um die unterschiedlich verteilten Variablen besser miteinander vergleichen zu können. 

```Python
X = df[['Total_expenses','Rating']] 

scaler = StandardScaler()
X_std = scaler.fit_transform(X)
```
Es wurde erneut ein Scatterplot, allerdings mit den standardisierten Variablen erstellt. 

```Python
plt.scatter(X_std[:, 0], X_std[:, 1], s=40);
```
<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Scatterplot_standardisiert.PNG" alt="Scatterplot standardisiert" width="400" height="250"/>

_Abbildung X: Scatterplot mit standardisierten Variablen_

Bei der Clusteranalyse ist die gewählte Anzahl der Cluster (K) von hoher Bedeutung. Diese kann das gesamte Ergebnis der Clusteranalyse und die Auswahl der geeigneten Algorithmen maßgeblich beeinflussen. Damit eine für den Datensatz geeignete Clusteranzahl gewählt werden kann, sollte der 'WCSS' (Within-Cluster-Sum-of-Squares) berechnet werden. 
Um die geeignete Anzahl der Cluster herauszufinden wurde zunächst ein 'Elbow Point Graph' eingesetzt. Bei dieser Methode wird für mehrere K-Werte der k-Means-Algorithmus initialisiert und dem entsprechenden 'WCSS' für den K-Wert gegenübergestellt (vgl. Nair, 2021).  

```Python
wcss = [] # within-cluster sum of squares
for i in range(1, 11):
   kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 42)
   kmeans.fit(X)
   wcss.append(kmeans.inertia_)  

#Plotting The Elbow graph
plt.plot(range(1, 11), wcss)
plt.title('The Elbow Point Graph')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()
```
<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Elbow_Point_Graph_Gesamtdatensatz.PNG" alt="Elbow Point Graph" width="500" height="300"/>

_Abbildung X: Elbow Point Graph_

Dem Graphen zufolge wären drei Cluster die optimale Anzahl gewesen, da der WCSS-Wert nach drei Clustern nur noch minimal sinkt und mit Blick auf die Daten drei Cluster sinnvoller wären, da zwei Cluster die Datenpunkte auf dem Scatterplot lediglich durch eine horizontale Linie teilt. Dennoch wären laut dem 'Elbow Point Graph' auch zwei Cluster denkbar gewesen. 

Um sicherzugehen, dass das Ergebnis des 'Elbow Point Graphs' stimmt, wurde im nächsten Schritt die Silhouetten-Analyse angewendet, mit der man ebenfalls die optimale Anzahl der Cluster bestimmen kann. Die Silhouetten-Analyse soll die Anzahl der Cluster präziser angeben, ist jedoch etwas aufwendiger als der 'Elbow Point Graph'. Beim Erstellen der Silhouetten kann man auswählen wie viele verschiedene Grafiken mit einer jeweils zunehmenden Anzahl an Clustern ausgegeben werden sollen. In diesem Fall konnte die Anzahl der Cluster schon durch das Ergebnis der zuvor verwendeten Methode eingegrenzt werden, weshalb die Auswahl auf zwei bis fünf Cluster fiel. 

Die Silhouetten-Analyse wird verwendet, um den Abstand zwischen den Clustern zu bestimmen. Auf den Grafiken wird dargestellt, wie nah die Punkte eines Clusters zu den Punkten der anderen Cluster liegen.  Der Silhouetten-Koeffizient auf der X-Achse nimmt dabei die Werte [-1, 1] an. Je höher der Wert des Koeffizienten ist, desto weiter sind die Punkte der Cluster voneinander entfernt. Bei der Auswertung der Grafiken ist zu beachten, dass keines der Cluster einen unterdurchschnittlichen Silhouettenwert haben sollte. Außerdem sollte die Breite der Cluster sich nicht maßgeblich voneinander unterscheiden, damit die Cluster eine ähnliche Größe aufweisen (vgl. skikit learn, o.D.). 

```Python
X_silhouette = df[['Total_expenses','Rating']]

silhouette_score_2_cluster = 0
silhouette_score_3_cluster = 0
silhouette_score_4_clusters = 0

for i in range(2,5):
  model = KMeans(i, random_state=42)
  visualizer = SilhouetteVisualizer(model, colors='yellowbrick')

  visualizer.fit(X_silhouette)

  if(i == 2):
    silhouette_score_2_clusters = visualizer.silhouette_score_
  elif(i == 3):
    silhouette_score_3_clusters = visualizer.silhouette_score_
  else:
    silhouette_score_4_clusters = visualizer.silhouette_score_

  visualizer.show()
```
Werden die oben beschriebenen Punkte bei der Interpretation der Silhouetten-Analyse beachtet, so sind bei diesem Datensatz vier Cluster am geeignetsten, weshalb diese Anzahl auch im weiteren Verlauf der Clusteranalyse verwendet wurde.

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Silhouetten_Analyse_4_Cluster.PNG" alt="Silhouetten_Analyse_4_Cluster.PNG" width="500" height="300"/>

_Abbildung X: Silhouetten-Analyse mit vier Clustern_

Nachdem die Anzahl der Cluster auf vier Cluster festgelegt wurde, konnte der k-Means-Algorithmus auf die Daten angewendet werden. 

```Python
kmeans = KMeans(n_clusters=4)
kmeans.fit(X_std)
y_kmeans = kmeans.predict(X_std)
```
Um sich die Ergebnisse des k-Means-Algorithmus anzuschauen, wurde erneut ein Scatterplot ausgegeben. 
```Python
plt.scatter(X_std[:, 0], X_std[:, 1], c=y_kmeans, s=50, cmap='viridis')
centers = kmeans.cluster_centers_
plt.scatter(centers[:, 0], centers[:, 1], c='black', s=200, alpha=0.5);
```
<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Scatterplot_k_Means.PNG" alt="Scatterplot k-Means.PNG" width="500" height="350"/>

_Abbildung X: Verteilung der vier Cluster nach Anwendung des k-Means-Algorithmus_

Der k-Means-Algorithmus teilt die Daten in Cluster auf, indem er versucht die Stichproben der Daten in mehrere Gruppen mit gleicher Varianz aufzuteilen. Dabei wird versucht den WCSS-Wert so gering wie möglich zu halten. Die verschiedenen Cluster, die dabei entstehen, werden durch einen Mittelwert beschrieben, welche auch "Zentrum des Clusters" genannt werden und auf der Abbildung als graue Kreise zu sehen sind (vgl. scikit learn, o.D.). 

Die entstandenen Cluster lassen sich aufteilen in Einkäufe, bei denen mehr Geld ausgegeben wurde und das Rating besser war (oben rechts), Einkäufe, die verhältnismäßig nicht so kostspielig waren und gute Bewertungen hatten (oben links), Einkäufe mit einer schlechteren Bewertung und geringeren Ausgaben (unten links) und Einkäufe mit höheren Ausgaben und negativeren Bewertungen (unten rechts). Es ist zu erkennen, dass die Cluster mit den höheren Ausgaben weniger Daten enthalten, da sie eine geringere Dichte aufweisen als die Cluster mit den niedrigeren Ausgaben. 
Da die Cluster sehr nah beieinander liegen und durchaus eine andere Aufteilung der Cluster denkbar wäre, wurde zusätzlich der Ward-Algorithmus auf die Daten angewendet. 

```Pthon```
ward = AgglomerativeClustering(linkage='ward', affinity='euclidean', n_clusters=4)
ward.fit(X_std)
```
Auch nach der Anwendung dieses Algorithmus wurde zur Visualisierung ein Scatterplot erstellt und ausgegeben. 

```Python
plt.scatter(X_std[:, 0], X_std[:, 1], c=ward.labels_, s=50, cmap='viridis');
```

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Scatterplot_ward.PNG" alt="Scatterplot Ward.PNG" width="500" height="350"/>

_Abbildung X: Verteilung der vier Cluster nach Anwendung des Ward-Algorithmus_

Der Ward-Algorithmus hält die Summe der quadrierten Differenzen innerhalb aller Cluster so gering wie möglich. Dieser Ansatz, der die Varianz der Custer zu minimieren versucht, ähnelt dem k-Means-Algorithmus. Jedoch ist der Ward-Algorithmus mit einem agglomerativen hierarchischen Ansatz verbunden (vgl. scikit learn, o.D.).

Die nach dem Ward-Algorithmus entstandene Verteilung der Cluster weist einige Unterschiede im Vergleich zum k-Means-Algorithmus auf. Die Cluster gehen deutlicher ineinander über und lassen sich nicht mehr eindeutig in die vier Ecken des Graphen einteilen. 

Nun sollten die beiden benutzten Algorithmen miteinander verglichen werden. 
Zuerst wurde gezählt, wie groß der Anteil an Männern und Frauen im gewählten Datensatz ist. Diese waren fast gleich verteilt, mit 501 Frauen und 499 Männern. 
Im Folgenden sollten zunächst die verschiedenen Cluster des k-Mean-Algorithmus genauer analysiert werden, indem der Anteil der Geschlechter insgesamt und  je Cluster berechnet wurde. 

```Python
df['gender_kmeans'].value_counts()
```

Dafür wurde zuerst gezählt, wie viele Kunden es pro Cluster gibt, da zuvor schon festgestellt wurde, dass diese eine unterschiedliche Größe aufweisen. 
Das Cluster der Kunden, die eine schlechte Bewertung gegeben haben und für weniger Geld eingekauft haben, macht den größten Anteil der Daten aus, mit insgesamt 378 Stück. Den zweitgrößten Anteil mit 310 Kunden, bilden diejenigen, die eine bessere Bewertung gegeben haben und einen billigeren Einkauf getätigt haben. Kunden, die ihren Einkauf besser bewertet und für mehr Geld eingekauft haben, sind 162 Mal vertreten. Das Cluster mit Käufern, die eine schlechte Bewertung hinterließen und für viel Geld eingekauft haben, sind 149 Mal in den Daten vorhanden. 

Im weiteren Verlauf der Durchführung wurde für alle Cluster der Anteil des Geschlecht berechnet, um eventuelle Unterschiede zwischen den Clustern herauszufinden, woraus das Kaufverhalten der Kunden analysiert werden könnte.
Es trat allerdings bei keinem der Cluster ein signifikanter Unterschied zwischen den Geschlechtern auf, weshalb im Nachgang nur das Cluster mit dem größten Unterschied von ca. sieben Prozentpunkten eingegangen wird.

```Python
df_kmeans_cluster_1 = df[df.gender_kmeans == 1]
kmeans_gender_occurencies_cluster_1_female = df_kmeans_cluster_1['Gender'].value_counts()['Female']
kmeans_gender_occurencies_cluster_1_male = df_kmeans_cluster_1['Gender'].value_counts()['Male']

kmeans_gender_sum_cluster_1 = kmeans_gender_occurencies_cluster_1_female + kmeans_gender_occurencies_cluster_1_male
female_proportion_kmeans_cluster_1 = round((kmeans_gender_occurencies_cluster_1_female /  kmeans_gender_sum_cluster_1) * 100, 2)
male_proportion_kmeans_cluster_1 = 100 - female_proportion_kmeans_cluster_1

print("Cluster 1:\n", "Female: ",kmeans_gender_occurencies_cluster_1_female,"\n",
      "Male: ", kmeans_gender_occurencies_cluster_1_male, "\n Anteil der Frauen: ",
      female_proportion_kmeans_cluster_1, "%", "\n Anteil der Männer: ", male_proportion_kmeans_cluster_1, "%")
```

Es handelt sich hierbei um das Cluster mit den schlechteren Bewertungen und den höheren Ausgaben der Kunden. 
Um den Anteil der Geschlechter zu berechnen, wurde zuerst die Anzahl der Männer und Frauen gezählt und summiert, um eine Variable mit der Gesamtanzahl aller Kunden des Clusters zu erhalten. Im Anschluss wurde der Anteil der Frauen berechnet, indem die Anzahl der Frauen durch die Gesamtzahl der Kunden dividiert wurde. Das Ergebnis wurde nun mit 100 multipliziert, um eine Prozentzahl zu erhalten und auf zwei Nachkommastellen gerundet. 
Danach wurde der Anteil der Männer berechnet, indem der Anteil der Frauen von 100 subtrahiert wurde. 
Folglich erhält man den Wert 53,02 % als Anteil der Frauen und dementsprechend den Anteil der Männer von 46,98 %.

Als nächsten Schritt wurden die Cluster des Ward-Algorithmus genauer untersucht. Da fast derselbe Code verwendet wurde wie beim vorherigen Algorithmus, wird im Folgenden nur auf die Ergebnisse genauer eingegangen. 
Die vier Cluster sind bei diesem Algorithmus was die Größe betrifft noch unterschiedlicher aufgestellt. 
Das Cluster der Kunden, die eine gute Bewertung gegeben haben und für weniger Geld eingekauft haben, macht den größten Anteil der Daten aus, mit insgesamt 429 Kunden. Den zweitgrößten Anteil mit 336 Kunden, bilden diejenigen, die eine schlechtere Bewertung gegeben haben und einen billigeren Einkauf getätigt haben. Kunden, die ihren Einkauf schlecht bewertet und für mehr Geld eingekauft haben, sind 155 Mal vertreten. Das Cluster mit Käufern, die eine gute Bewertung hinterließen und für viel Geld eingekauft haben, sind 80 Mal in den Daten vorhanden. 

Daraufhin wurde ebenfalls bei allen Clustern der Anteil an Männern und Frauen berechnet. 
Den größten geschlechterspezifischen Unterschied stellte das Cluster mit Kunden, die eine bessere Bewertung gegeben und mehr Geld im Shop ausgegeben haben, dar. Der Anteil der Frauen betrug dabei 53,75 % und der der Männer 46,25 %. Auch hierbei ist eine Differenz von gerundeten sieben Prozentpunkten zu beobachten. 

Als letzten Schritt wurde für beide Algorithmen je Cluster der Anteil des Geschlechts, gemessen an der Gesamtanzahl der beiden Geschlechter im Datensatz berechnet. 

```Python
overall_kmeans_female_proportion_cluster_3 = round((kmeans_gender_occurencies_cluster_3_female / df['Gender'].value_counts()['Female']) * 100, 2)
overall_kmeans_male_proportion_cluster_3 = round((kmeans_gender_occurencies_cluster_3_male / df['Gender'].value_counts()['Male']) * 100, 2)
```
Jedoch ließen sich auch hierbei keine signifikanten Unterschiede zwischen den Geschlechtern feststellen, die höher als vier Prozentpunkte waren. 

### Interpretation der Clusteranalyse am gesamten Datensatz

Ziel dieser Clusteranalyse war es, die Kunden des Shop nach den Variablen 'Gesamtausgaben' und 'Bewertungen' eines Einkaufs in vier verschiedene Gruppen einzuteilen. Dies kann helfen, die Zielgruppe besser analysieren zu können, indem das Kaufverhalten näher untersucht wird.

Beide im Rahmen der Clusteranalyse verwendeten Algorithmen teilten die Daten in ähnliche Cluster ein. Bei der genaueren Analyse jedes Cluster fiel auf, dass bezüglich des Geschlechts der Kunden keine signifikanten Differenzen vorlagen. Der größte Unterschied zwischen dem Anteil der beiden Geschlechter lag bei gerundeten sieben Prozentpunkten. 

Als Ergebnis dieser Clusteranalyse lässt sich festhalten, dass im benutzten Datensatz kein signifikanter Unterschied im Kaufverhalten zwischen Frauen und Männern festzustellen ist, werden die Variablen 'Gesamtausgaben' und 'Bewertungen' des Einkaufs zur Bildung der Cluster verwendet.
Die aus Marketingsicht für das Unternehmen wichtiges Gruppe von Kunden stellen diejenigen dar, die möglichst viel bei ihrem Einkauf ausgeben und den Einkauf gut bewerten. Allerdings konnte man bei der Aufteilung der Cluster sehen, dass eine weitaus größere Gruppe der Kunden den Shop gut bewerten, aber für weniger Geld einkaufen gehen, weshalb diese Gruppe für das Unternehmen auch von großer Bedeutung ist. 

Um besser nachvollziehen zu können, welche Kunden dem Shop eine bestimmte Bewertung geben, wurde der Datensatz im Folgenden aufgeteilt in einen Datensatz, der Daten von Kunden enthält, die dem Unternehmen eine überdurchschnittliche Bewertung gegeben haben und ein Datensatz mit den Daten von Einkäufern, die eine unterdurchschnittliche Bewertung hinterließen. Der ursprünglich gewählte Datensatz ist mit den insgesamt 1000 Einträgen groß genug, um aufgeteilt werden, weshalb sich diese Herangehensweise sehr gut eignet, um die Daten noch genauer auf geschlechterspezifische Unterschiede im Kaufverhalten zu durchsuchen.   

### Durchführung der Clusteranalyse am aufgeteilten Datensatz

In diesem Teil der Dokumentation zur Clusteranalyse werden nur die Schritte genauer erläutert, welche sich maßgeblich von der vorherigen Clusteranalyse unterscheiden. 

Nachdem die benötigten Bibliotheken importiert und der Datensatz geladen wurde, musste der Datensatz aufgeteilt werden. Dabei wurde zuerst der Durchschnittswert des Features 'Rating' berechnet und auf eine Nachkommastelle gerundet. 

```Python
average_of_ratings = round(df["Rating"].mean(), 1)
print(average_of_ratings)
```

Der Durchschnittswert aller Bewertungen der Kunden liegt bei genau sieben von zehn möglichen Punkten. 
Anschließend wurde der Datensatz in zwei Teile aufgeteilt, von denen der eine aus den unterdurchschnittlichen Bewertungen bestand und der andere Teil aus den Kunden, die eine durchschnittliche und überdurchschnittliche Bewertung gegeben haben. Im Folgenden wird auf diese beiden Datensätze die Clusteranalyse angewendet. Da sich die Abläufe der Analyse nicht maßgeblich voneinander unterscheiden, werden diese nicht einzeln dokumentiert und auch der benutze Code wird nur einmal aufgeführt. Um welchen Datensatz es sich handelt, ist aus den Beschreibungen und den Bildunterschriften zu entnehmen. 

```Python
df = df.loc[(df['Rating'] < average_of_ratings)]
df = df.drop('Unnamed: 0', 1)

df.rename(columns={'Total': 'Total_expenses'}, inplace=True)

df
```

|     | Gender | Total | Rating |
| --- | --- | --- | --- |
| 4   | Male | 634.38 | 5.3 | 
| 5   | Male | 627.62 | 4.1 | 
| 6   | Female | 433.69 | 5.8 |
| 9   | Female | 172.75 | 5.9 |


```Python
df = df.loc[(df['Rating'] >= average_of_ratings)]
df = df.drop('Unnamed: 0', 1)

df.rename(columns={'Total': 'Total_expenses'}, inplace=True)

df
```

|     | Gender | Total | Rating |
| --- | --- | --- | --- |
| 0   | Female | 548.97 | 9.1 | 
| 1   | Female | 80.22 | 9.6 | 
| 2   | Male | 340.53 | 7.4 |
| 3   | Male | 489.05 | 8.4 |


Zur Visualisierung der Datensätze wurde jeweils ein Pairplot erstellt und ausgegeben. In dem entstandenen Datensatz mit den unterdurchschnittlichen Bewertungen sind 257 Männer und 242 Frauen enthalten. Wohingegen der Datensatz mit überdurchschnittlichen Bewertungen 259 Männer und 242 Frauen enthält. 

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Pairplot_unter_Clustering.PNG" alt="Pairplot unterdurchschnittlich" width="700" height="350"/>

_Abbildung X: Pairplot zum Datensatz mit den unterdurchschnittlichen Bewertungen_

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Pairplot_ueber_Clustering.PNG" alt="Pairplot unterdurchschnittlich" width="700" height="350"/>

_Abbildung X: Pairplot zum Datensatz mit den überdurchschnittlichen Bewertungen_

Auf diesen Darstellungen ist zunächst keine eindeutige Änderung in der Verteilung der Features zu erkennen. Es ist nur erneut festzustellen, dass die Mehrheit der Kunden in beiden Datensätzen unabhängig voneinander einen günstigeren Einkauf tätigen. 

Danach wurde die Standardisierung der Features durchgeführt, damit die Werte der Variablen in einem einheitlichen Werteintervall vorliegen. 
Um die Clusteranalyse auch an diesen Datensätzen durchzuführen, wurde jeweils ein 'Elbow Point Graph erstellt, damit die Anzahl der Cluster bestimmt werden konnte. 

```Python
wcss = [] # within-cluster sum of squares
for i in range(1, 11):
   kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 42)
   kmeans.fit(X)
   wcss.append(kmeans.inertia_)  

#Plotting The Elbow graph
plt.plot(range(1, 11), wcss)
plt.title('The Elbow Point Graph')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()
```

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Elbow_unter_Clustering.PNG" alt="Elbow Point Graph" width="500" height="350"/>

__Abbildung X: Anwendung des Elbow Point Graph auf den unterdurchschnittlichen Datensatz_

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Elbow_ueber_Clustering.PNG" alt="Elbow Point Graph" width="500" height="350"/>

__Abbildung X: Anwendung des Elbow Point Graph auf den überdurchschnittlichen Datensatz_

Es ist zu erkennen, dass sich drei oder vier Cluster für beide Datensätze eignen würden. Allerdings sollte dieses Ergebnis erneut mit der Silhouetten-Analyse gestützt werden. 

```Python
X_silhouette = df[['Total_expenses','Rating']]

silhouette_score_2_cluster = 0
silhouette_score_3_cluster = 0
silhouette_score_4_clusters = 0

for i in range(2,5):
  model = KMeans(i, random_state=42)
  visualizer = SilhouetteVisualizer(model, colors='yellowbrick')

  visualizer.fit(X_silhouette)

  if(i == 2):
    silhouette_score_2_clusters = visualizer.silhouette_score_
  elif(i == 3):
    silhouette_score_3_clusters = visualizer.silhouette_score_
  else:
    silhouette_score_4_clusters = visualizer.silhouette_score_

  visualizer.show()
```
Die Silhouetten-Analyse wurde an zwei, drei und vier Silhouetten getestet, jedoch eignete sich für beide Datensätze die Verteilung der Daten auf drei Cluster am besten, was auch auf den Abbildungen zu erkennen ist. 

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Silhouette_unter_Clustering.PNG" alt="Silhouetten-Analyse" width="500" height="350"/>

__Abbildung X: Anwendung der Silhouetten-Analyse auf den unterdurchschnittlichen Datensatz_

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Silhouette_ueber_Clustering.PNG" alt="Silhouetten-Analyse" width="500" height="350"/>

__Abbildung X: Anwendung der Silhouetten-Analyse auf den überdurchschnittlichen Datensatz_


Infolgedessen wurde der k-Means Algorithmus auf die Daten angewendet, worauf die folgenden Scatterplots erstellt wurden.

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/kmeans_unter_Clustering.PNG" alt="k-Means-Algorithmus" width="500" height="350"/>

__Abbildung X: Durchführung des k-Means-Algorithmus am unterdurchschnittlichen Datensatz_

Bei den unterdurchschnittlichen Bewertungen bildete sich ein Cluster mit geringen Ausgaben und schlechten Bewertungen, welches aus 136 Kunden bestand. Das Cluster mit besseren Bewertungen, die jedoch trotzdem unterdurchschnittlich waren und geringen Ausgaben bestand aus 205 Kunden und die letzte Gruppierung enthielt 158 Einkäufer, die mehr Geld bei ihrem Einkauf ausgegeben haben. 

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/kmeans_ueber_Clustering.PNG" alt="k-Means-Algorithmus" width="500" height="350"/>

__Abbildung X: Durchführung des k-Means-Algorithmus am überdurchschnittlichen Datensatz_

Die Cluster der überdurchschnittlichen Bewertungen wurden aufgeteilt in ein Cluster mit sehr guten Bewertungen bei einem günstigen Einkauf, was aus 188 Kunden besteht. Das Cluster mit den etwas weniger positiven Bewertungen von Kunden, die weniger Geld ausgaben hat eine Größe von 197 Kunden. Dementsprechend enthält das Cluster bestehend aus teureren Einkäufen 116 Kunden. 

Schließlich wurden die drei entstandenen Cluster des k-Means-Algorithmus  genauer analysiert, um geschlechtsspezifische Unterschiede zwischen den Gruppierungen herauszufinden. 

Dabei trat bei den unterdurchschnittlichen Bewertungen das Cluster, welches alle Kunden erhielt, die mehr Geld bei ihrem Einkauf ausgegeben haben, mit der höchsten geschlechterspezifischen Differenz hervor. Der Anteil der Männer lag dabei bei 58,05 %, daraus resultiert ein Frauenanteil von 41,95 %.
Bei den überdurchschnittlichen Bewertungen gab es bei den verschiedenen Clustern nur minimale Unterschiede von gerundeten vier Prozentpunkten. 

Auch der Ward-Algorithmus wurde auf beide Datensätze angewendet. Dabei wurden folgende Cluster gebildet. 

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Ward_unter_Clustering.PNG" alt="Ward-Algorithmus" width="500" height="350"/>

__Abbildung X: Durchführung des Ward-Algorithmus am unterdurchschnittlichen Datensatz_

Bei den unterdurchschnittlichen Bewertungen ist zu erkennen, dass das Cluster mit den schlechten Bewertungen und günstigeren Einkäufen mit 127 Einträgen am kleinsten ist. Dahingegen hat das Cluster mit den höheren Bewertungen bei kleineren Einkaufsbeträgen eine Größe von 189 Kunden. Das Cluster mit den Kunden, die höhere Beträge bei ihrem Einkauf ausgegeben haben enthält 183 Kunden.

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Ward_ueber_Clustering.PNG" alt="Ward-Algorithmus" width="500" height="350"/>

__Abbildung X: Durchführung des Ward-Algorithmus am Überdurchschnittlichen Datensatz_

Werden die Cluster betrachtet, die durch die Anwendung des Ward-Algorithmus auf die Daten mit den überdurchschnittlichen Bewertungen gebildet wurden, So ist eine ähnliche Aufteilung wie zuvor erkennbar. Die größte Gruppierung wird von Kunden mit einer sehr guten Einkaufsbewertung und niedrigen Ausgaben gebildet. Das Cluster welches die etwas schlechteren Bewertungen enthält besteht aus 210 Kunden. Die kleinste Gruppierung wird erneut von den Kunden, die mehr Geld bei ihrem Einkauf ausgeben gebildet und besteht aus 64 Personen. 

Wie zuvor wurde für beide Datensätze das Cluster mit der größten Differenz zwischen Männern und Frauen gesucht. Dies war im Fall der Kunden, die eine unterdurchschnittliche Bewertung gegeben haben, das Cluster mit den besseren Bewertungen und niedrigeren Ausgaben. Es bestand zu 55,12 % aus Frauen und zu 44,88 % aus Frauen. 

Der größte geschlechterspezifische Unterschied bestand bei der Ward-Analyse des Datensatzes mit überdurchschnittlichen Bewertungen bei dem Cluster mit den höheren Ausgaben. Dort wurde ein männlicher Anteil von 54,69 % gemessen und ein Frauenanteil von 45,31 %, was einer Differenz von ca. neun Prozentpunkten entspricht. 

### Interpretation der Clusteranalyse am aufgeteilten Datensatz

Sowohl bei der Betrachtung des Datensatzes mit unterdurchschnittlichen Bewertungen, als auch bei dem Datensatz mit überdurchschnittlichen Bewertungen ließen sich keine eindeutigen Unterschiede zwischen den Geschlechtern erkennen. Zwar lag die größte Differenz bei einem Cluster des k-Means-Algorithmus des unterdurchschnittlichen Datensatzes bei ca. 16 Prozentpunkten. Dieses Ergebnis ist aber nicht signifikant genug, um dadurch Rückschlüsse auf alle Kunden des Shops zu schließen.






