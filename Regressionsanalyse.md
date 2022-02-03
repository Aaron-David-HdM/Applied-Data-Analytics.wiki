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