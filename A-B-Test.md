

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




### Auftrag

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

Zunächst wurde auch hier wieder eine Verbindung zum 'GitHub'-Repository hergestellt und die beiden Python-Bibliotheken 'Numpy' und 'Pandas' importiert. Außerdem wird die CSV-Datei der ersten Werbeanzeige als Pandas-Dataframe geladen.

Im weiteren Verlauf wurden die Besucherzahlen der einzelnen Altersgruppen auf den A/B-Test zugeschnitten, um ein möglichst gute Ergebnis zu erzielen. Dabei wurden die Besucherzahlen der Altersgruppen innerhalb der Unternehmens-Zielgruppe, also 18-34 Jahre, erhöht und die Bersucherzahlen der restlichen Altersgruppen reduziert.

Umgesetzt wurde dies, indem zuerst pro Altersgruppe ein leeres Dictionary angelegt wurde, welches mittels Iteration über den Datensatz mit den gesteigerten Besucherzahlen der jeweiligen Altersgruppe gefüllt wurde. Die angepassten Werte wurden mit einem Zufallswert zwischen eins und vier multipliziert und durch zehn dividiert, um somit eine zufällige Steigerung von 10-30% zu erzielen. Dieser Wert wurde dann erneut mit der Besucherzahl addiert und diese dann auf eine Ganzzahl gerundet. Im Anschluss wurde dann aus den Dictionaries wieder ein 'Pandas'-Dataframe erzeugt. 

```python
age_18_24 = {}

for key, value in df["18-24"].iteritems():
  value = int(round(value + (value * (np.random.randint(1, 4) / 10))))
  age_18_24[key] = value

df['18-24'] = df.index.to_series().map(age_18_24)
```
Zusätzlich zur Steigerung der Besucherzahlen, wurden die Besucherzahlen der Altersgruppen außerhalb der Unternehmens-Zielgruppe, also 35-65+ Jahre, reduziert. Diese wurden mittels einer sehr ähnlcihen Vorgehensweise um 10-20% verringert.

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

Für die Durchführung des A/B-Tests wurden zunächst beide CSV-Datensätze als 'Pandas'-Dataframes importiert beziehungsweise geladen. Der A/B-Test wurde mittels Binomialtest durchgeführt, mit dem die statistische Signifikanz der Unterschiede zwischen Werbung A und Werbung B näher untersucht werden sollte. Dieser eignete sich hier besonders gut, da die Werbekonsumenten bei diesem A/B-Test nur zwei Zuständen zugeteilt werden konnten: Nutzer, der auf die Werbung klickt oder Nutzer, der nicht auf die Werbung klickt. Für Fälle mit mehreren Zuständen gibts es weitere statistische Tests, wie zum Beispiel den Multinomialtest.    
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

