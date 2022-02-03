
# Einleitung

Im Rahmen des Projektes 'Applied Data Analytics' wurden unter der Federführung einer fiktiven Unternehmensberatung, welche unter Zuhilfenahme von Datenanalysen andere Unternehmen berät, die generellen Methoden und Konzepte der Datenanalyse angewandt. Ziel dieser fiktiven Firma ist es, ihren Kunden, anhand ihrer Kunden- und Verkaufsdaten, Möglichkeiten zur Verbesserung ihrer Verkaufszahlen sowie Geschäftsmodelle aufzuzeigen. Zum Abschluss des Projektes werden ihren Kunden die Ergebnisse dann mittels eines interaktiven Dashboards präsentiert, auf dem, neben der Erzeugung von Reports sowie Excel-Tabellen, Datenvisualisierungen in Form von Graphen, Charts und Plots zu finden sind. 

In der folgenden Dokumentation werden die wichtigsten Bestandteile der vier angewendeten Methoden dargestellt und erläutert. Jedoch wurde nicht jeder Codeabschnitt und jede erstellte grafische Darstellung genauer erklärt, da dies aus Gründen des Umfangs nicht möglich war. Auch auf verschiedene Bestandteile der Umsetzung, welche mehrfach auf ähnliche Art und Weise vorkamen, wurden nicht mehrmals eingegangen. 
Der gesamte Code der [prototypischen Umsetzung](https://github.com/Aaron-David-HdM/Applied-Data-Analytics) mit allen erstellten Grafiken ist ebenfalls in diesem Repository enthalten und öffentlich einsehbar. 

# Projektorganisation

Das Projekt wurde in diesem Fall als Partnerarbeit bearbeitet und mit dem Projekt 'Data Storytelling', welches ebenfalls von Prof. Dr. Jan Kirenz durchgeführt wurde, verbunden. 
Innerhalb des Projekts gab es bereits einige Vorgaben bezüglich der Tools, die für das Projektmanagement genutzt werden sollten. 
Hierbei handelt es sich unter anderem um die Nutzung eines 'GitHub Project Boards'. Dieses [Kanban-Board](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/projects?type=beta) lässt sich in ein Repository auf 'GitHub' integrieren und eignet sich für die Dokumentation des Arbeitsprozesses. 
Der Webserver 'GitHub' wurde ebenfalls für die Strukturierung und Bereitstellung des Codes und der Daten, welche meist in Form von Jupyter Notebooks oder CSV-Dateien vorlagen, verwendet. Die Jupyter Notebooks wurden mit Hilfe von 'Google Colab' erstellt, so war es problemlos möglich, die Notebooks für beide Gruppenmitglieder zur kollaborativen Arbeit bereitzustellen und über GitHub zu versionieren. 

Dazu musste innerhalb von 'Google Colab' mittels einfachen 'Git'-Befehlen zunächst eine Verknüpfung zum 'GitHub'-Repository angelegt werden, um beispielsweise auf die dort enthaltenen CSV-Datensätze zuzugreifen und die bearbeiteten 'Google Colab'-Dokumente einfach in das Repository pushen zu können. 

```bash
!git clone https://github.com/Aaron-David-HdM/Applied-Data-Analytics.git

Cloning into 'Applied-Data-Analytics'...
remote: Enumerating objects: 173, done.
remote: Counting objects: 100% (14/14), done.
remote: Compressing objects: 100% (10/10), done.
remote: Total 173 (delta 3), reused 0 (delta 0), pack-reused 159
Receiving objects: 100% (173/173), 44.84 KiB | 2.04 MiB/s, done.
Resolving deltas: 100% (60/60), done.
```

Als Tool für die Dokumentation gibt es, ähnlich wie das 'GitHub Project Board', die Möglichkeit, ein Wiki in ein bestehendes GitHub-Repository einzubinden. Zur Gestaltung der einzelnen Seiten wird ausschließlich 'Markdown' verwendet. Außerdem können die erstellten Seiten beliebig angeordnet werden und es wird automatisch ein Inhaltsverzeichnis mit Verlinkungen erzeugt. 

### Data Science Lifecycle

Im Rahmen dieses Projektes wurde sich je Usecase am Data Science Lifecycle orientiert. Die Reihenfolge der Dokumentationsabsätze spiegelt dies ebenfalls wider, jedoch wird im weiteren Verlauf nicht detaillierter auf die einzelnen Elemente des Data Science Lifecycles eingegangen. 

<img src="https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Data_Science_Lifecycle.png" alt="DataScienceLifecycle" width="800" height="500"/>   
    
_Abbildung 1: Data Science Lifecycle_

# Konzept der Unternehmensberatung

Die fiktive Unternehmensberatung erhält von ihren Kunden Auträge, im Folgenden Use Cases genannt sowie einen Zugang zu Kunden- und Geschäftdaten für verschiedenste Datenanalysen. Ziel dieser Analysen ist es, den zu beratenden Kunden Möglichkeiten aufzuzeigen, wie sie ihre Verkaufsszahlen, Kundenzufriedenheit oder Geschäftsmodelle verbessern und anpassen können.


# Use Case 1 - A/B-Test:

Der erste Auftrag bestand darin, die Besucherzahlen zweier, im Internet geschalteter Werbeanzeigen genauer zu analysieren, um zu ermitteln, welche der beiden Werbungen mehr Besucherzahlen auf der Shopseite des Kunden generiert. Dabei stand besonders die Zielgruppe des Kunden im Fokus, welche sich aus 18 bis 34 Jahre alten Kunden zusammensetzte, um so ihr neues Sortiment bestmöglich an die entsprechende Altersgruppe vermarkten zu können. Werbung A wurde dabei als Kontrollgruppe betrachtet und stellte eine Werbeanzeige dar, die bereits seit einiger Zeit für die Shopseite und deren neues Sortiment warb. Wohingegen Werbung B als neue, noch unveröffentlichte Werbeanzeige ihr Debüt feierte und beim Erziehlen eines besseren Werbeergebnisses Werbung A ersetzten sollte. 


### Was ist ein A/B-Test?

Der A/B-Test ist eine Testmethode, um zwischen zwei verschiedene Optionen - beispielsweise Website-Elementen - die bestmögliche Option zu identifizieren. Mit ihm können Unternehmen zielgerichtete und testbasierte Entscheidungen treffen, welche zuvor bereits an der gewünschten Zielgruppe getestet wurden.  
Wird A/B-Testing beispielsweise für die Optimierung einer Website eingesetzt, so wird ein bestimmtes Element der Website verändert. Bei der Durchführung wird der Testgruppe A die Website ohne eine Veränderung dargestellt, während Testgruppe B die Website inklusive der Veränderung sieht. 
Es gibt einige Punkte, die es während eines A/B-Tests zu beachten gilt. Ein wichtiger Aspekt ist die Auswahl der Testgruppen, welche optimalerweise gleichgroß sein sollten. Außerdem sollte die Veränderung der Website nicht zu umfangreich sein, damit die Ergebnisse interpretierbar bleiben. 
Durch die Verwendung mehrerer A/B-Tests kann sich ein Unternehmen den Bedürfnissen der Zielgruppe besser anpassen. Diese Testmethode stellt einen der zentralen Erfolgsfaktoren von Unternehmen wie 'Google' oder 'Netflix' dar (vgl. Witzenleiter, 2021, S.2 f.).

### Datenbeschaffung

Im Rahmen dieses Use Cases wurden Daten aus dem 'Google Merchandise Store' über 'Google Analytics' bezogen und für die jeweiligen analytischen Aufgaben etwas zurechtgeschnitten. Das Trackingtool 'Google Analytics' stellt für Unternehmen eine Möglichkeit dar, verschiedenste Daten zu ihrer Onlinepräsenz sowie ihren Onlinegeschäften zu sammeln, analysieren und visualisieren. Neben Daten wie der Absprungrate von Website-Besuchern, Sitzungsdauer und Kampagnentracking sammelt 'Google Analytics' auch demografische Daten wie das Alter, Land oder Geschlecht über die Besucher einer Website. Durch die Erfassung dieser Daten kann sich das Unternehmen oder der Betreiber der Website beispielsweise Werbemaßnahmen überlegen, um so gezielt bestimmte Zielgruppen anzusprechen und seine Geschäfte zu optimieren. Selbstverständlich sind diese Daten für Dritte nicht einsehbar. 'Google' ermöglicht es jedoch durch die öffentliche Bereitstellung von Echtzeitdaten ihres 'Merchandise Stores' mit sehr realitätsnahen Daten zu arbeiten. Daher stammt der in diesem Use Case verwendete Datensatz von 'Google Analytics'. Auf dem Trackingdashboard können einzelne Teilmengen der Analytics-Daten - sog. Segmente - bequem zu einem Datensatz zusammengesetzt werden. Für den A/B-Test waren Segmente zu den Besucherzahlen, dem Zeitraum sowie dem Alter der Besucher nötig. Diese können dann nach dem Zusammensetzen des Datensatzes als CSV-Datei oder Excel-Tabelle heruntergeladen werden.

### Datenbereinigung

Für die Durchführung des A/B-Tests wird jeweils ein Datensatz der Testgruppe A und B benötigt. Die beiden Datensätze sollten im gleichen Zeitraum entstanden sein und sich durch die Nutzerzahlen innerhalb des Zielgruppenalters unterscheiden. Da dies jedoch auf 'Google Analytics' nicht möglich war, wurde ein Datensatz im Zeitraum eines beliebigen Monats heruntergeladen und für beide Testgruppen benutzt. Um einen sinnvollen A/B-Test durchführen zu können, mussten die Daten von Testgruppe B etwas verändert und auf die Bedürfnisse der Testmethode angepasst werden.  
'Google Analytics' hat zudem eine Beschränkung was die maximale Anzahl der zu verknüpfenden Segmente angeht. Somit mussten die verschiedenen Altersgruppen zunächst auf zwei Tabellen aufgeteilt und im Nachhinein wieder zu einer Tabelle zusammengeführt werden.   
Die finalen Rohdatensätze bestehen aus der Variable 'Index: Tag', welche den Tag des Seitenzugriffs der jeweiligen Altersgruppe dokumentiert, der Variable 'Zeitraum' welche den Zeitraum angibt, in dem der A/B-Test stattfand, der Variable 'Segment', welche die Altersgruppe des jeweiligen Tages beschreibt sowie die Spalte 'Nutzer', welche die Besucherzahlen der Altersgruppen des jeweiligen Tages beschreiben.

Nach der Beschaffung der CSV-Daten mussten die 'Pandas'- und 'Numpy'-Bibliotheken importiert sowie die Rohdaten geladen werden. Diese wurden dann  mittels Pandas zu Pandas-Dataframes konvertiert. 

```python

import pandas as pd
import numpy as np

%cd /content/Applied-Data-Analytics/UseCase_1 # Wechsel zum richtigen 'Google Colab'-Pfad

filepath_1 = 'Rohdaten_18-34_Jahre.csv' # Gesamtzahl der Nutzer,18-24 sowie 25-34 jährige Nutzer
filepath_2 = 'Rohdaten_35-65+_Jahre.csv' # 35-44, 45-54 und 55-64 jährige Nutzer sowie Nutzer über 65 Jahren

df_1 = pd.read_csv(filepath_1, decimal=',')
df_2 = pd.read_csv(filepath_2, decimal=',')

```

| Index: Tag | Zeitraum | Segment | Nutzer |
| --- | --- | --- | --- |
| 01.08.21 | 01.08.2021 - 31.08.2021 | Alle Nutzer | 1.420 |
| 01.08.21 | 01.08.2021 - 31.08.2021 | Alter 18-24 | 144 |
| 01.08.21 | 01.08.2021 - 31.08.2021 | Alter 25-34 | 177 |
| 02.08.21 | 01.08.2021 - 31.08.2021 | Alle Nutzer | 2.505 |

_Ausschnitt des ersten Rohdatensatzes_

Im Anschluss an den Daten- und Bibliotheken-Import wurden die beiden Datensätze dann auf NaN-Werte überprüft und von diesen bereinigt, da diese für die weitere Datenanalyse von Nachteil gewesen wären. Außerdem gab es zunächst ein Problem mit der Nutzer-Spalte, da deren Zahlenwerte vom Objekt-Datentyp waren und durch die, in Deutschland unüblichen, Dezimaltrennzeichen nicht einfach in, nach deutschen Regeln getrennte, Integer-Datentypen konvertiert werden konnten. Um dieses Problem zu lösen, wurden die 'Nutzer'-Zellen zunächst zu Strings konvertiert, bei denen dann der Punkt durch einen leeren String ersetzt wurde. Zusätzlich wurde die 'Zeitraum'-Spalte gelöscht, da diese für die weitere Datenanalyse obsolet war, jedoch automatisch von den 'Google Analytics'-Daten mitgeliefert wurde.

```python
new_df_1 = df_1.dropna()
new_df_1 = df_1.drop(columns=['Zeitraum'])
new_df_1['Nutzer'] = new_df_1['Nutzer'].str.replace('.', '')

new_df_2 = df_2.dropna()
new_df_2 = df_2.drop(columns=['Zeitraum'])
new_df_2['Nutzer'] = new_df_2['Nutzer'].str.replace('.', '')
```

Für die bessere Lesbarkeit der Datensätze und die Vereinfachung der bevorstehenden Datenanalysen wurden im weiteren Verlauf die Spaltenüberschriften zunächst umbenannt und die Spalten anschließend nach den Altersgruppen neu gruppiert. Außerdem wurde eine neue Spalte 'Alle Nutzer' gebildet. Diese bestand aus den, von 'Google Analytics' berechneten, Gesamtbesucherzahlen, welche jedoch nicht zu dem vorhandenen Datensatz passten und in einem späteren Schritt durch die richtigen Gesamtbesucherzahlen ersetzt wurden.

```python
new_df_1 = new_df_1.rename(columns={'Segment':'Altersgruppe', 'Index: Tag':'Tag'})
new_df_1 = new_df_1.groupby(['Tag', 'Altersgruppe'])['Nutzer'].first().unstack()
new_df_1.columns = ['Alle Nutzer', '18-24', '25-34']

new_df_2 = new_df_2.rename(columns={'Segment':'Altersgruppe', 'Index: Tag':'Tag'})
new_df_2 = new_df_2.groupby(['Tag', 'Altersgruppe'])['Nutzer'].first().unstack()
new_df_2.columns = ['35-44', '45-54', '55-64', '65+']
```

Im nächsten Schritt wurden die Nutzerzahlen dann mittels einer 'Numpy'-Funktion zu Integer-Werten konvertiert und die beiden Datensätze zu einem Datensatz zusammengeführt.

```python
new_df_1[['18-24', '25-34', 'Alle Nutzer']] = new_df_1[['18-24', '25-34', 'Alle Nutzer']].apply(np.int64)

new_df_2[['35-44', '45-54', '55-64', '65+']] = new_df_2[['35-44', '45-54', '55-64', '65+']].apply(np.int64)

df = new_df_1.merge(new_df_2, how='inner', left_index=True, right_index=True)
```

Wie bereits erwähnt wurde nun die Spalte 'Alle Nutzer' aufgrund ihrer, mit diesen Daten nicht übereinstimmenden Werte, entfernt. Da die Gesamtbesucherzahlen für die weitere Datenanalyse jedoch wichtig war, wurde außerdem eine neue Spalte erzeugt, welche die richtige Summe der Besucherzahlen je Tag enthält.

```python
df.drop(columns=['Alle Nutzer'])

df['Alle Nutzer'] = df.iloc[:, 1:].sum(axis=1)
```

Der Datensatz beinhaltete nun sechs Spalten zu den verschiedenen Altersgruppen '18-24', '25-34', 35-44', '45-54', '55-64' und '65+' sowie den 'Tag' und die Summenzeile 'Alle Nutzer'. 

| Tag | Alle Nutzer | 18-24 | 25-34 | 35-44 | 45-54 | 55-64 | 65+ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01.08.21 | 535 | 144 | 177 | 96  | 50  | 45  | 23  |
| 02.08.21 | 1184 | 253 | 454 | 211 | 142 | 74  | 50  |
| 03.08.21 | 1134 | 279 | 397 | 201 | 127 | 69  | 61  |
| 04.08.21 | 1172 | 306 | 407 | 225 | 120 | 77  | 37  |

_Ausschnitt des fertigen Datensatzes der ersten Werbeanzeige_

Im letzten Schritt der Datenbereinigung wurde der Datensatz der ersten Werbeanzeige dann als CSV-Datei abgespeichert, um aus der Kopie der Daten im nächsten Schritt den Datensatz der zweiten Werbeanzeige generieren zu können.

```python
df.to_csv('Werbung_A.csv', sep=',')
```

### Datenanpassung für die zweite Werbeanzeige

Zunächst wurde auch hier wieder eine Verbindung zum 'GitHub'-Repository hergestellt und die beiden Python-Bibliotheken 'Numpy' und 'Pandas' importiert. Außerdem wurde die CSV-Datei der ersten Werbeanzeige als Pandas-Dataframe geladen.

Im weiteren Verlauf wurden die Besucherzahlen der einzelnen Altersgruppen auf den A/B-Test zugeschnitten, um ein möglichst gute Ergebnis zu erzielen. Dabei wurden die Besucherzahlen der Altersgruppen innerhalb der Unternehmens-Zielgruppe, also 18-34 Jahre, erhöht und die Besucherzahlen der restlichen Altersgruppen reduziert.

Umgesetzt wurde dies, indem zuerst pro Altersgruppe ein leeres Dictionary angelegt wurde, welches mittels einer Iteration über den Datensatz mit den gesteigerten Besucherzahlen der jeweiligen Altersgruppe gefüllt wurde. Die angepassten Werte wurden mit einem Zufallswert zwischen eins und vier multipliziert und durch zehn dividiert, um somit eine zufällige Steigerung von 10-30% zu erzielen. Dieser Wert wurde dann erneut mit der Besucherzahl addiert und diese dann auf eine Ganzzahl gerundet. Im Anschluss wurde dann aus den Dictionaries wieder ein 'Pandas'-Dataframe erzeugt. 

```python
age_18_24 = {}

for key, value in df["18-24"].iteritems():
  value = int(round(value + (value * (np.random.randint(1, 4) / 10))))
  age_18_24[key] = value

df['18-24'] = df.index.to_series().map(age_18_24)
```
Zusätzlich zur Steigerung der Besucherzahlen, wurden die Besucherzahlen der Altersgruppen außerhalb der Unternehmens-Zielgruppe, also 35-65+ Jahre, reduziert. Diese wurden mittels einer sehr ähnlichen Vorgehensweise um 10-20% verringert.

```python
age_45_54 = {}

for key, value in df["45-54"].iteritems():
  value = int(round(value - (value * (np.random.randint(1, 3) / 10))))
  age_45_54[key] = value

df['45-54'] = df.index.to_series().map(age_45_54)
```


Optimalerweise hätte hier noch ein Seed (Wert, der immer die selben 'zufälligen' Zahlen generiert) bei dem Erzeugen der zufällig generierten Werte angegeben werden müssen, um den Code auch zu einem späteren Zeitpunkt nochmals ausführen zu können. Leider ist dies erst nach der Durchführung des A/B-Tests und der Interpretation der Ergebnisse aufgefallen, weshalb dies aus zeitlichen Gründen nur erwähnt, nicht aber umgesetzt wurde.

Anschließend wurde die Summenspalte 'Alle Nutzer' mit den alten Summenwerten entfernt und durch eine neue Summenspalte mit den veränderten Werten ersetzt.

```python
df.drop(columns=['Alle Nutzer'])
df['Alle Nutzer_2'] = df.iloc[:, 2:].sum(axis=1)
```

| Tag | 18-24 | 25-34 | 35-44 | 45-54 | 55-64 | 65+ | Alle Nutzer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01.08.21 | 173 | 230 | 86  | 45  | 36  | 18  | 588 |
| 02.08.21 | 329 | 545 | 190 | 128 | 59  | 40  | 1291 |
| 03.08.21 | 363 | 437 | 181 | 102 | 55  | 49  | 1187 |
| 04.08.21 | 398 | 448 | 180 | 108 | 69  | 33  | 1236 |
| 05.08.21 | 292 | 470 | 186 | 112 | 59  | 47  | 1166 |

_Ausschnitt des fertigen Datensatzes der zweiten Werbeanzeige_

Abschließend wurde der Datensatz dann als CSV-Datei gespeichert.

```python
df.to_csv('Werbung_B.csv', sep=',')
```

### Durchführung des A/B-Tests

Für die Durchführung des A/B-Tests wurden zunächst beide CSV-Datensätze als 'Pandas'-Dataframes importiert beziehungsweise geladen. Der A/B-Test wurde mittels Binomialtest durchgeführt, mit dem die statistische Signifikanz der Unterschiede zwischen Werbung A und Werbung B näher untersucht werden sollte. Dieser eignete sich hier besonders gut, da die Werbekonsumenten bei diesem A/B-Test nur zwei Zuständen zugeteilt werden konnten: Nutzer, der auf die Werbung klickt oder Nutzer, der nicht auf die Werbung klickt. Für Fälle mit mehreren Zuständen gibt es weitere statistische Tests, wie zum Beispiel den Multinomialtest.    
Für den Binomialtest mussten zuerst die beiden Altersgruppen '18-24 Jahre' und '25-34 Jahre' sowie die Spalte 'Alle Nutzer' pro Werbung summiert werden, um die Conversion Rate beziehungsweise Baseline Conversion Rate der beiden Werbungen berechnen zu können. 

```python
# Werbung A:
Alle_Nutzer_A = sum(df_A['Alle Nutzer'])
Nutzer_18_24_A = sum(df_A['18-24'])
Nutzer_25_34_A = sum(df_A['25-34'])

Zielgruppenbesucherzahlen_A = Nutzer_18_24_A + Nutzer_25_34_A

# Werbung B:
Alle_Nutzer_B = sum(df_B['Alle Nutzer'])
Nutzer_18_24_B = sum(df_B['18-24'])
Nutzer_25_34_B = sum(df_B['25-34'])

Zielgruppenbesucherzahlen_B = Nutzer_18_24_B + Nutzer_25_34_B
```
Werbung A war dabei die Kontrollgruppe und zählte 15603 der Zielgruppe zugehörigen Nutzer sowie 25872 Gesamtnutzer. Werbung B als Testgruppe setzte sich aus 18716 Nutzern der Zielgruppe und 27413 Gesamtnutzern zusammen. Für die Berechnungen der beiden Conversion Rates mussten die jeweiligen Anteile der Zielgruppen durch die dazugehörigen Gesamtnutzer dividiert werden. Die Ergebnisse wurde dann auf drei Nachkommastellen gerundet.  

```python
# Baseline conversion rate Werbung A (Kontrollgruppe)
Baseline_Conversion_Rate = round((Zielgruppenbesucherzahlen_A / Alle_Nutzer_A), 3)
print(Baseline_Conversion_Rate)
>>> 0.603

# Conversion rate Werbung B (Testgruppe)
Conversion_Rate_B = round((Zielgruppenbesucherzahlen_B / Alle_Nutzer_B), 3)
print(Conversion_Rate_B)
>>> 0.683
```
Als erstes Ergebnis konnte hier festgehalten werden, dass Werbung B mit 0.683 eine um 8% höhere Conversion Rate aufwies als Werbung A mit 0.603. Im nächsten Schritt galt es, die statistische Signifikanz dieser Erkenntnis mittels eines Binomialtests zu untersuchen. Dabei wurden folgende Hypothesen aufgestellt:

- Null Hypothese H<sub>0</sub>: Zwischen den beiden Conversion-Rates besteht kein Unterschied.
- Alternative Hypothese H<sub>1</sub>: Zwischen den beiden Conversion-Rates besteht ein Unterschied.

```python
p_value = stats.binom_test(Zielgruppenbesucherzahlen_B, n=Alle_Nutzer_A, p=Baseline_Conversion_Rate, alternative='two-sided')

print(p_value)
>>> 5e-324
```
Der vom Binomialtest zurückgelieferte P-Wert von 5e-324 war so klein, dass dieser nach dem Runden auf zwei Nachkommastellen 0.0 betrug und somit ein eindeutiges Ergebnis lieferte.

```python
p_value = round(p_value, 2)
print(p_value)
>>> 0.0
```

### Interpretation des A/B-Tests

Die Null Hypothese konnte zurückgewiesen werden, da der P-Wert kleiner als die signifikanten 5% waren. Zusätzlich war die Conversion Rate von Werbung B um 8% höher als die Baseline Conversion Rate von Werbung A. Somit trat die alternative Hypothese H<sub>1</sub> ein, welche besagte, dass zwischen den beiden Conversion Rates ein Unterschied bestand.  

Zwar hat ein A/B-Test in den wenigsten Fällen ein "schlechtes" Ergebnis, da man nach der Durchführung immer Rückschlüsse auf beispielsweise das Verhalten der Nutzer ziehen kann. Trotzdem gibt es Ergebnisse, wie in diesem Fall, die nicht nur eine Werbung besonders hervorstechen lassen, sondern auch die bisherigen Nutzerzahlen übertreffen. Obwohl der A/B-Test unter anderem anfällig für saisonale Besonderheiten ist, sollte der gewählte Zeitraum von dem Monat August sowohl lang genug, also auch abseits jeglicher Besonderheiten wie zum Beispiel dem Weihnachtsgeschäft, welches das Verhalten der Nutzer beeinflussen kann, sein. 

Aus diesem A/B-Test geht eindeutig hervor, dass Werbung B mehr Nutzer der angestrebten Zielgruppe anspricht und zur Shopseite führt, weshalb dem Kunden der Unternehmensberatung unter den gegebenen Gesichtspunkten eindeutig eine Umstellung von Werbung A zu Werbung B empfohlen werden sollte. Allerdings konnte durch die vorhandenen Daten nicht bestimmt werden, inwieweit die durch Werbung B angeworbenen Besucher zahlungskräftiger sind, als die Besucher, die durch die Werbung A auf die Seite geführt wurden. Dies könnte und sollte in einem weiteren Test mit Daten, die das Kaufverhalten der Kundschaft widerspiegeln, untersucht werden, bevor Werbung B anstelle von Werbung A eingesetzt wird.



# Use Case 3 - Klassifikationsanalyse:

Bei dieser Klassifikationsanalyse sollten, anhand der bisherigen Werten zu den Kunden eines Shops und deren jährlichen Einkommen, vorausgesagt werden, ob ein neuer Kunde einen Kauf tätigen würde. 
Es ist bei diesem Use Case von besonders großer Bedeutung möglichst viele potenzielle Käufer zu erkennen, damit ihnen beispielsweise personalisierte Werbung vorgeschlagen werden kann. 

### Was ist eine Klassifikationsanalyse?

Im Gegensatz zur Clusteranalyse gehört die Klassifikation zum 'Supervised Learning'. Das bedeutet, dass die Daten 'Label' enthalten, weshalb auch gezielte Vorhersagen nach Anwendung verschiedener Methoden getroffen werden können. Wendet man eine Klassifikationsanalyse auf den Datensatz an, so erhält man als Ergebnis bestimmte Klassen. 
Im Falle der Klassifikation sind die Objekte im benutzten Datensatz schon zuvor klassifiziert worden. 
Ziel ist es nun die neuen unbekannten Objekte den bestehenden Klassen zuzuordnen (vgl. Bouveyron et al., 2019, S. 4). 

### Datenbeschaffung

Die Daten der Klassifikationsanalyse basieren auf dem bereinigten Datensatz der Clusteranalyse und wurden für den dritten Auftrag mit weiteren Spalten und generierten Werten angepasst. Die Werte von 'Total' eigneten sich dabei gut, um ein fiktives Monatseinkommen von Kunden bilden zu können. Das Geschlecht der Kunden konnte als zusätzlicher, demografischer Wert ebenso auf etwaige Zusammenhänge mit dem Kaufverhalten untersucht werden. Die Spalte 'Rating' fiel im weiteren Verlauf der Datenbereinigung raus, da sie für diese Klassifikationsanalyse nicht benötigt wurde.  


|     | Gender | Total | Rating | 
| --- | --- | --- | --- | 
| 0   | Female | 548.97 | 9.1 | 
| 1   | Female | 80.22 | 9.6 |
| 2   | Male | 340.53 | 7.4 | 
| 3   | Male | 489.05 | 8.4 | 
| 4   | Male | 634.38 | 5.3 | 

_Ausschnitt aus dem Rohdatensatz der Klassifikationsanalyse_

### Datenbereinigung

Für den dritten Auftrag wurden Daten benötigt, die eine mögliche Abhängigkeit des Kaufverhaltens von dem Alter, dem Geschlecht beziehungsweise dem Einkommen der Kunden aufzeigen. Dafür wurden die Spalten 'MonthlyIncome', 'Male', 'Age' und 'Purchased' erzeugt. 'MonthlyIncome' wies dabei Werte zum monatlichen Einkommen der Kunden auf. 'Male' und 'Age' beschrieben deren Geschlecht und Alter. Die Spalte 'Purchased' setzte sich aus Wahr/Falsch-Werten zu getätigten Einkäufen zusammen. 


```python
import pandas as pd
import numpy as np

filepath = 'Rohdaten_UseCase_3.csv' # Rohdaten für Usecase 3
df = pd.read_csv(filepath, decimal='.')
```

Nach dem Importieren der CSV-Datei und der benötigten Programmbibliotheken, wurden die Daten zunächst durch das monatliche Einkommen erweitert. Dafür konnte die 'Total'-Spalte mit zehn multipliziert werden, um ein realistisches Monatseinkommen zu generieren. Das Ergebnis wurde dann gerundet und der Datentyp von einer Gleitkommazahl(Float) zu einer Ganzzahl(Integer) umgewandelt.

```python
df['MonthlyIncome'] = df['Total'] * 10 
df = df.round({'MonthlyIncome': 0})

df[['MonthlyIncome']] = df[['MonthlyIncome']].apply(np.int64)

```
Um das Geschlecht der Kunden in der Klassifikationsanalyse optimal nutzen zu können, wurden die kategorialen Werte 'Male' und 'Female' zu binären Werten umgewandelt. Anschließend wurden die Spalten 'Unnamed: 0', 'Gender', 'Total' und 'Rating' aus dem Datensatz entfernt, da diese für die weitere Analyse nicht mehr benötigt wurden. 

```python
df['Male'] = pd.get_dummies(df['Gender'], drop_first = True)

df.drop(columns= ['Unnamed: 0', 'Gender', 'Total', 'Rating'], inplace = True)
```
Damit auch das Alter der Kunden in der Klassifikationsanalyse untersucht werden kann, wurden "zufällige" Werte im Bereich von 18 bis 34 generiert, um innerhalb unseres Zielgruppenalters von 18-34 Jahren zu bleiben. Dabei wurde ein 'Seed' für die Reproduzierbarkeit gesetzt, mit dem auch beim erneuten Ausführen des Codes die selben, "zufälligen" Werte erzeugt werden können. Dieser Seed gilt auch für die nachfolgenden Zellen, in denen "zufällige" Werte erzeugt werden.

```python
np.random.seed(1834)
df['Age'] = np.random.randint(18,35, size=len(df))
```
Im nächsten Schritt wurden die Werte der 'Purchased'-Spalte generiert. Diese setzten sich ebenfalls aus binären Werten zusammen. Dabei wurde zunächst versucht, mit Hilfe der 'Numpy'-Bibliothek "zufällige" Werte zwischen 0 und 1 zu generieren. Die Daten waren bei diesem Ansatz allerdings zu ähnlich, da die Verteilung der beiden Werte jeweils 50% betrug. Somit wurden die Werte auf ein Verhältnis von 70% Nicht-Käufern und 30% Käufern gesetzt und anschließend als binäre Werte in den Datensatz gespeichert. 

```python
# np.random.randint(0,2, size=len(df)) Verworfen, da die Daten zu ähnlich waren. 
# Wir haben uns für eine feste Verteilung der Werte entschieden.

df['Purchased'] = np.random.choice(np.arange(0, 2), p=[0.7, 0.3], size=len(df))
```
Zu einem späteren Zeitpunkt der Klassifikationsanalyse wurde der Datensatz in einen Trainings- und einen Testdatensatz mit einer 70/30 Verteilung aufgeteilt. Damit die "Zufallswerte" der Spalten 'Age' und 'Purchased' eine bessere Verteilung aufwiesen, wurde der Datensatz gemischt.

```python
df = df.sample(frac=1, random_state=1834).reset_index(drop=True)
```

Um die Ergebnisse der Datengenerierung zu überprüfen, wurde der Durchschnitt der Prädiktoren 'Age' und 'MonthlyIncome' anhand der zwei Labelzustände Käufer und Nicht-Käufer untersucht.

```python
df.groupby(by=['Purchased']).describe().T
```
![Describe-Ausgabe_1](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Describe_Ausgabe_1_Klassifikation.png)  
_Abbildung x: Describe-Ausgabe_  

Dabei fiel auf, dass die durchschnittlichen Werte des monatlichen Einkommens mit 3.204,90€ bei den Nicht-Käufern und 3.290,57€ bei den Käufern sowie das durchschnittliche Alter mit 25.78 Jahren bei den Nicht-Käufern und 25.86 Jahren bei den Käufern zu ähnlich waren. Somit wurden diese Werte im nächsten Schritt abhängig vom 'Purchased'-Wert angepasst.

Das monatliche Einkommen aller Käufer wurde dabei verdoppelt und ihr Alter um 5 Jahre erhöht. Dabei galt es zu beachten, jeden Alterswert, der die 34 Jahre überschritt, auf 34 Jahre zurückzusetzen, um weiterhin nur Alterswerte innerhalb des angestrebten Zielgruppenalters im Datensatz zu führen. 

```python
df.loc[df['Purchased'] == 1, 'MonthlyIncome'] *= 2
df.loc[df['Purchased'] == 1, 'Age'] += 5 

df.loc[df['Age'] >= 34, 'Age'] = 34
df[['MonthlyIncome']] = df[['MonthlyIncome']].apply(np.int64)
```
Nach der Anpassung der Daten wurde nochmals überprüft, ob Abhängigkeiten bzw. Zusammenhänge erkennbar waren.

```python
df.groupby(by=['Purchased']).describe().T
```
![Describe-Ausgabe_1](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Describe_Ausgabe_2_Klassifikation.png)  
_Abbildung x: Describe-Ausgabe_ 

Die durchschnittlichen Monatseinkommen der Käufer waren nun mit 6.581,14€ erwartungsgemäß deutlich höher, als die der Nicht-Käufer mit 3.290,57€. Dasselbe galt für das durchschnittliche Alter der Käufer mit 29.96 Jahren.

Im Anschluss wurde der Datensatz als CSV-Datei gespeichert, mit dem dann die Klassifikationsanalyse durchgeführt wurde.

```python
df.to_csv('Einkommen_und_Verkaeufe.csv', sep=',')
```

### Durchführung der Klassifikationsanalyse

Für die Durchführung der Klassifikationsanalyse wurde die logistische Regression mit einer L2-Regularisierung sowie einer Cross-Validation, die den besten Hyperparameter für die Regularisierung finden soll, angewendet. Zunächst wurden die Daten jedoch noch auf die Klassifikationsanalyse vorbereitet und mittels einer explorativen Datenanalyse (EDA) weiter untersucht. Dazu wurden vor allem Graphen und Plots erstellt, mit denen weitere Zusammenhänge und Abhängigkeiten der Daten aufgezeigt werden konnten.

Dafür wurden die im vorherigen Schritt bereinigten Daten zusammen mit den Programm-Bibliotheken, die für die Erstellung der Plots und der Klassifikationsanalyse benötigt wurden, importiert.

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import sklearn.linear_model as skl_lm
from sklearn.model_selection import train_test_split 
from sklearn.metrics import confusion_matrix, ConfusionMatrixDisplay, classification_report

filepath = 'Einkommen_und_Verkaeufe.csv' # Bereinigte Daten für UseCase_3
df = pd.read_csv(filepath, decimal='.')
```

Bei dem Importieren der CSV-Daten wurde erneut eine nicht benötigte 'Unnamed: 0'-Spalte erzeugt, die dann aus dem Datensatz entfernt wurde.

```python
df.drop(columns= ['Unnamed: 0'], inplace = True)
```

Um die Verteilung der Käufer beziehungsweise Nicht-Käufer nochmals zu überprüfen, wurde diese ausgegeben.

```python
df['Purchased'].value_counts()
>>> 0  711
>>> 1  289
```
Die vorher festgelegte, ungefähre 70/30 Verteilung konnte somit bestätigt werden.   
Anschließend wurde das Label(y) und die Features(x) der Klassifikationsanalyse zwei Variablen zugeteilt. Die Features setzten sich dabei aus allen Spalten, außer der 'Purchased'-Spalte zusammen. Das Label, also die Variable, die prognostiziert werden sollte, beinhaltete die 'Purchased'-Spalte. 

```python
X = df.drop(columns=['Purchased'])
y = df.Purchased
```
Für die Durchführung der Klassifikationsanalyse wurden im späteren Verlauf zwei Datensätze benötigt. Zum einen den Trainingsdatensatz und zum anderen den Testdatensatz. Der Trainingsdatensatz beinhaltete etwa 70% des ursprünglichen Gesamtdatensatzes und wurde für das Trainieren des Models verwendet. Der Testdatensatz setzte sich aus den restlichen 30% zusammen und wurde zum Testen des trainierten Models verwendet.  

Bei dem Teilen des Gesamtdatensatzes wurde zudem ein Seed verwendet, durch den eine Reproduzierbarkeit gewährleistet werden konnte.

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state = 1834)
```

Für die Datenexploration wurde zunächst eine Kopie der Trainingsdaten erstellt, bei der auch das Label wieder dem Datensatz zugeführt wurde.

```python
train_dataset = pd.DataFrame(X_train).copy()
train_dataset['Purchased'] = pd.DataFrame(y_train)

train_dataset
```
![Trainingsdatensatz-Ausgabe](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Trainingsdatensatz_fuer_die_Datenexploration_Klassifikationsanalyse.png)  
_Abbildung x: Ausschnitt des Trainingsdatensatzes_

Nach dem Aufteilen des Gesamtdatensatzes wurde nochmals die Verteilung der Käufer beziehungsweise Nicht-Käufer überprüft, da sich diese theoretisch  ungleich auf den Test- beziehungsweise Trainingsdatensatz hätten verteilen können. 

```python
train_dataset['Purchased'].value_counts()
>>> 0  493
>>> 1  207
```
Die ungefähre 70/30 Verteilung bestand nach wie vor und musste nicht weiter angepasst werden. Nach dem Erstellen der Kopie des Trainingsdatensatzes, konnte die explorative Datenanalyse durchgeführt werden. Dabei wurde zunächst der Durchschnitt der Prädiktoren 'Age' und 'MonthlyIncome' anhand der zwei Labelzustände Käufer und Nicht-Käufer untersucht.

```python
train_dataset.groupby(by=['Purchased']).describe().T
```
![Describe-Ausgabe_1](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Describe_Ausgabe_3_Klassifikation.png)  
_Abbildung x: Describe-Ausgabe_ 

Hierbei fiel auf, dass Käufer durchschnittlich etwa 4,2 Jahre älter als Nicht-Käufer sind und monatlich ungefähr 3.309€ mehr verdienen. Desweiteren schien das Geschlecht keine weitere Rolle zu spielen, da dieses eine ungefähre Verteilung auf die Käufer und Nicht-Käufer von je 50% aufwies.

Im nächsten Schritt wurde ein Pairplot mit den Trainingsdaten angelegt, mit dem weitere Untersuchungen zu möglichen Zusammenhängen durchgeführt wurden.

```python
sns.pairplot(hue='Purchased', kind="reg", diag_kind="kde", data=train_dataset);
```
![Pairplot_Trainingsdatensatz](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Pairplot_Trainingsdatensatz_Klassifikationsanalyse.png)  
_Abbildung x: Pairplot des Trainingsdatensatzes_ 


Neben den bereits bekannten Zusammenhängen wie dem höheren Alter und Gehalt von Käufern, fiel hier noch auf, dass männliche Käufer im Schnitt etwas älter sind, als weibliche Käufer. Dafür wiesen die weiblichen Nicht-Käufer das genaue Gegenteil auf und waren somit im Schnitt älter als die männlichen Nicht-Käufer. Um genauere Aussagen treffen zu können, wurden im weiteren Verlauf einzelne Plots und Graphen zu relevanten Features erstellt. Um relevante Features zunächst zu bestimmen, wurden die Korrelationskoeffizienten berechnet und mit einer Korrelations-Heatmap visualisiert.

```python
corr = train_dataset.corr()
mask = np.zeros_like(corr, dtype=bool)
mask[np.triu_indices_from(mask)] = True
cmap = sns.diverging_palette(220, 10, as_cmap=True)
sns.heatmap(corr, mask=mask, cmap=cmap, annot=True, square=True, annot_kws={"size": 12});
```
![Korrelations_Heatmap](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Korrelations_Heatmap_Klassifikationsanalyse.png)  
_Abbildung x: Korrelations-Heatmap_ 

Anhand der Korrelations-Heatmap kann man gut erkennen, dass zwischen dem Kauf und dem Einkommen sowie Alter des Käufers ein gewisser Zusammenhang besteht. Dieser wird mittels des Korrelationskoeffizienten gemessen, der einen Wert von -1 bis +1 annehmen kann. Nähert er sich der -1 beziehungsweise +1, kann von einer negativen beziehungsweise positiven, linearen Beziehung ausgegangen werden. Geht er gegen 0 ist davon auszugehen, dass keine lineare Beziehung zwischen den beiden Variablen besteht. 

In diesem Fall betrug der Korrelationskoeffizient zwischen dem Label 'Purchased' und dem Feature 'MonthlyIncome' 0,42. Zwischen dem Label und dem Feature 'Age' betrug der Korrelationskoeffizient 0,38. Der Rest der Features wies keine nennenswerte Korrelation mit dem Label auf. 
Mit den so ermittelten, relevanten Features, konnte die explorative Datenanalyse geziehlter fortgeführt werden.

Zunächst wurde ein 'kernel density estimate'-Plot (kz. KDE-Plot) zur Visualisierung des Zusammenhangs zwischen dem Alter und ob es sich um Käufer oder Nicht-Käufer handelt erstellt.

```python
sns.kdeplot(hue="Purchased", x='Age', data=train_dataset);
```
![KDE_Plot_Age](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/KDE_Plot_Age_Klassifikationsanalyse.png)  
_Abbildung x: KDE-Plot mit dem Alter_ 

Hier fiel besonders die breitere Altersspanne der Nicht-Käufer auf, die sich über das gesamte Altersspektrum von 18 bis 34 Jahren zog. Die Käufer hingegen wiesen neben einer besonders hohen Dichte bei etwa 34 Jahren auch ein höheres Mindestalter auf.

Anschließend wurde ein Box-Plot zum Untersuchen der Zusammenhänge zwischen dem Alter, dem Geschlecht und dem Käuferstatus erstellt.

```python
sns.boxplot(x="Male", y="Age", hue="Purchased", data=train_dataset);
```
![Box_Plot_Age_Gender](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Boxplot_Age_Gender_Klassifikationsanalyse.png)  
_Abbildung x: Box-Plot zum Alter, Geschlecht und Käuferstatus_ 

Durch das Box-Plot wurde der bereits beobachtete Unterschied zwischen weiblichen und männlichen Käufern beziehungsweise Nicht-Käufer nochmals deutlicher. Die männlichen Käufer waren durchschnittlich älter als die weiblichen Käufer, dafür waren männliche Nicht-Käufer im Durchschnitt jünger als weibliche Nicht-Käufer. Auch die Unterschiede des Alters zwischen der Käufer- und der Nicht-Käufer-Gruppe konnte hier nochmals deutlich genauer analysiert werden. Während das Alter der Käufer bei etwa 23 Jahren beginnt, verteilen sich die Nicht-Käufer auf die volle Zielgruppenspanne von 18-34 Jahren.

Im nächsten Schritt wurde das monatliche Einkommen in Abhängigkeit des Käuferstatus mittels KDE-Plot visualisiert.

```python
sns.kdeplot(hue="Purchased", x='MonthlyIncome', data=train_dataset);
```
![Box_Plot](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/KDE_Plot_Income_Klassifikationsanalyse.png)  
_Abbildung x: KDE-Plot mit dem Einkommen_ 

Das monatliche Einkommen der Käufer war durchschnittlich höher, als das der Nicht-Käufer und erstreckte sich über eine breitere Einkommensspanne. Die Nicht-Käufer dagegen wiesen bei etwa 2.000€ eine sehr hohe Dichte auf und verzeichneten lediglich eine Einkommensspanne von 107€ bis 10.426€. Die Käufer dagegen bildeten eine deutlich größere Einkommensspanne von 482€ bis 20.450€. Auffallend dabei war, dass der Großteil der Nicht-Käufer unterhalb des durchschnittlichen Monatseinkommens von 3.200€ lagen. Somit wurde der Durchschnittsverdienst vermutlich von Ausreißern deutlich erhöht.

Zum Schluss der explorativen Datenanalyse wurde ein weiteres Box-Plot erstellt, mit dem die Zusammenhänge von dem Einkommen, dem Geschlecht und dem Käuferstatus visualisiert werden sollten.

```python
sns.boxplot(x="Male", y="MonthlyIncome", hue="Purchased", data=train_dataset);
```

![Box_Plot_Income_Gender](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Boxplot_Gender_Income_Klassifikationsanalyse.png)  
_Abbildung x: Box-Plot zum Einkommen, Geschlecht und Käuferstatus_ 

Beide Geschlechter der Käufer und Nicht-Käufer wiesen Ausreißer vor. Beim Gehalt der Käufer gab es jedoch mehr Ausreißer nach oben als bei den Nicht-Käufern. Zusätzlich hatten die weiblichen Käufer ein durchschnittlich höheres Einkommen als die männlichen Käufer. Bei den Nicht-Käufern gab es außerdem keinen großen Unterschied zwischen den zwei Geschlechtern.

Im Anschluss an die explorative Datenanalyse wurde das Modell trainiert, wobei sich hier auf das Alter und das monatliche Einkommen beschränkt wurde, da nur diese Features relevant für das Label erschienen. Somit wurde der Test- und Trainingsdatensatz nochmals leicht angepasst, indem das Geschlecht entfernt wurde.

```python
features_model = ['Age','MonthlyIncome'] 

X_train = X_train[features_model] 
X_test = X_test[features_model]
```

Danach wurde der Logistic Regression-Algorithmus mittels L2-Regularisierung und Cross-Validation auf den Testdatensatz angewendet und somit dessen Labels prognostiziert.

```python
clf = skl_lm.LogisticRegressionCV(penalty='l2')
y_pred = clf.fit(X_train, y_train).predict(X_test)
```
Anschließend wurde die durchschnittliche Genauigkeit der Vorhersagen ausgegeben.
```python
clf.score(X_test, y_test)
>>> 0.7766666666666666
```
Diese betrug mit etwa 78% einen zunächst vielversprechenden Wert.

### Interpretation und Verbesserung der Klassifikationsanalyse

Um die Ergebnisse weiter untersuchen zu können, wurde zunächst eine Konfusionsmatrix (Confusion Matrix) mit den jeweiligen Label-Werten des Testdatensatzes und den dazugehörigen Prognosen erstellt.

```python
cm = confusion_matrix(y_test, y_pred)

disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=['NotPurchased', 'Purchased'])
disp.plot()
plt.show()
```
![Confusion_Matrix](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Konfusionsmatrix_Versuch_1.png)   
_Abbildung x: Konfusionsmatrix nach erstem Durchlauf_

Hier fiel auf, dass 196 der 218 Nicht-Käufer auch als solche prognostiziert wurden (Wahr-Negativ). Jedoch wurden nur 37 der 82 Käufer der Käufergruppe zugeschrieben (Wahr-Positiv). Weiter wurden 45 der 82 Käufer als Nicht-Käufer (Falsch-Negativ) und 22 Nicht-Käufer als Käufer eingeschätzt (Falsch-Positiv). Um diese Zahlen weiter zu untersuchen, wurde ein Klassifikations-Bericht (Classifikation-Report) angelegt.

```python
print(classification_report(y_test, y_pred, target_names=['NotPurchased', 'Purchased']))

>>>           precision    recall  f1-score   support

NotPurchased       0.81      0.90      0.85       218
   Purchased       0.63      0.45      0.52        82

    accuracy                           0.78       300
   macro avg       0.72      0.68      0.69       300
weighted avg       0.76      0.78      0.76       300

```
Wichtig für den Einsatz des Modells in der Praxis war es, dass möglichst wenige potenzielle Käufer als Nicht-Käufer eingeschätzt wurden. Diese falsch eingeschätzten Käufer könnten dann beispielsweise auf der Shopseite das falsche Produkt vorgeschlagen bekommen und somit keinen Einkauf tätigen. Im Bezug auf die Interpretation der Klassifikationsanalyse bedeutete dies, dass der 'Recall'-Wert besonders wichtig ist und die 'Precision' eine untergeordnete Rolle spielt. Auch der 'F1-Score', der die ausgeglichene Mitte von 'Recall' und 'Precision' darstellt, ist in diesem UseCase nicht so wichtig.

Der 'Recall' betrug bei diesem ersten Durchlauf lediglich 45%. Das bedeutete, dass mehr als die Hälfte der potenziellen Käufer als Nicht-Käufer prognostiziert wurden. Um diesen Wert zu erhöhen, wurde das Modell mit verschiedenen 'Threshold'-Parametern getestet. Der standardmäßig verwendete 'Threshold' beziehungsweise Schwellenwert lag bei 0,5. Somit wurden alle Beobachtungen, die nach der 'Sigmoid'-Funktion einen größeren Wert als 0,5 aufwiesen den Käufern und bei einem Wert unterhalb von 0,5 den Nicht-Käufern zugeteilt. Dieser Schwellenwert konnte mit dem 'Threshold'-Parameter angepasst werden, um so entweder den 'Precision'-Wert oder den 'Recall'-Wert des Modells zu erhöhen. Wichtig dabei war, dass dadurch niemals beide Werte erhöht werden konnten. Um sowohl die 'Precision' als auch den 'Recall' zu erhöhen, hätten die Daten oder das Modell selbst angepasst werden müssen.

Somit wurde in weiteren Versuchen mit unterschiedlichen 'Thresholds', den dazugehörigen Konfusionsmatrizen sowie den Klassifikations-Berichten experimentiert. Zunächst wurde der Schwellenwert auf 0,4 gesetzt.

```python
pred_proba = clf.predict_proba(X_test)

df_ = pd.DataFrame({'y_test': y_test, 'y_pred': pred_proba[:,1] > .4})
cm = confusion_matrix(y_test, df_['y_pred'])

disp = ConfusionMatrixDisplay(confusion_matrix=cm,
                              display_labels=clf.classes_)
disp.plot()
plt.show()
```

![Confusion_Matrix_Threshold_4](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Konfusionmatrix_Threshold_4_Klassifikationsanalyse.png)     
_Abbildung x: Konfusionsmatrix mit Threshold = 0,4_

```python
print(classification_report(y_test, df_['y_pred']))

>>>           precision    recall  f1-score   support

NotPurchased       0.85      0.83      0.84       218
   Purchased       0.59      0.62      0.60        82

    accuracy                           0.78       300
   macro avg       0.72      0.73      0.72       300
weighted avg       0.78      0.78      0.78       300
```

Nachdem der Schwellenwert um 0,1 verringert wurde, konnte bereits eine Steigerung des 'Recall'-Wertes um 0,17 festgestellt werden. Um den Vorgaben des Auftraggebers gerecht zu werden, wurde der Schwellenwert bis auf 0,05 reduziert, da dort der Punkt erreicht war, an dem der 'Recall' einen Wert von 100% aufwies.

```python
pred_proba = clf.predict_proba(X_test)

df_ = pd.DataFrame({'y_test': y_test, 'y_pred': pred_proba[:,1] > .05})
cm = confusion_matrix(y_test, df_['y_pred'])

disp = ConfusionMatrixDisplay(confusion_matrix=cm,
                              display_labels=clf.classes_)
disp.plot()
plt.show()
```

![Confusion_Matrix_Threshold_0,05](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/Abbildungen/Konfusionmatrix_Threshold_0%2C05_Klassifikationsanalyse.png)     
_Abbildung x: Konfusionsmatrix mit Threshold = 0,05_

```python
print(classification_report(y_test, df_['y_pred']))

>>>           precision    recall  f1-score   support

NotPurchased       1.00      0.20      0.33       218
   Purchased       0.32      1.00      0.48        82

    accuracy                           0.42       300
   macro avg       0.66      0.60      0.41       300
weighted avg       0.81      0.42      0.37       300
```
Nach der Reduktion des Schwellenwertes auf 0,05, wies der 'Recall' der Käufer einen Wert von 1 auf. Der 'Recall' der Nicht-Käufer dagagen betrug nur noch 0,2 und auch die 'Precision' der Käufer mit 0,32 litt stark unter dem niedrigen Schwellenwert. Somit konnten zwar 100% der Käufer richtig prognostiziert werden, jedoch wurden auch 175 von 218 Nicht-Käufer der Käufergruppe zugeteilt. Wäre eine genaue Vorhersage beider Käufergruppen das Ziel gewesen, wäre ein Schwellenwert von 0,4 eine gute Wahl gewesen, da dort die 'F1'-Werte am ausgeglichensten sind. Da sich der Auftraggeber jedoch ein Modell gewünscht hat, welches keinen der potenziellen Käufer verkennt und bei dem es nicht wichtig war, ob Nicht-Käufer falsch zugeordnet wurden, war der Schwellenwert von 0,05 hier die richtige Wahl.

