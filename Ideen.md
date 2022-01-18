Wir sind eine Unternehmensberatung für Userinterfaceoptimierungen. Wir analysieren die bestehenden Daten von beispielsweise Websites, entwickeln neue Features/Verbesserungen und möchten diese verkaufen. Im Anschluss werden diese Ergebnisse dem Unternehmen mittels eines Dashboards vorgestellt.
Es werden Fragen wie "Wieviel Mehrumsatz kann das Unternehmen erwarten", "Wie wird der Usertraffic auf der Website erhöht", "..." geklärt.

Quelle für mögliche Modelle/Methoden/Algorithmen:
https://github.com/kirenz/applied-analytics/blob/main/slides/L07_2_models_algorithms.pdf


***


## Ideen(Usecases) für unsere drei Modelle:

**Clustering:**

x-Achse: Produktkategorien (Google Analytics -> Interessen -> Segmente mit kaufbereiten Zielgruppen)
y-Achse: Gezahlter Preis pro Einkauf/Alter/Kategorie
Z-Achse: Altersgruppen

1. Welche Werbeanzeige erzeugt mehr Traffic im Online-Store?
2. (Welche Werbeanzeige erhöht den Traffic von welcher Zielgruppe?) -> Eventuell mit anderer Methode?

Nun die einzelnen Cluster untersuchen. Average der einzelnen Cluster untersuchen wie in diesem [Video](https://www.youtube.com/watch?v=3Spa10-mwsw&ab_channel=KunaalNaik). 
Unteschied zwischen k-Means und Ward recherchieren!

**Regression:**

Ähnlich wie in Kirenz' Beispiel [Linear Regression Basics](https://github.com/kirenz/applied-analytics/blob/main/slides/linear_regression_basics.pdf) möchten wir die lineare Regression nutzen, um herauszufinden, inwieweit die Werbeinvestition die Verkäufe innerhalb unserer Zielgruppe (18-34 Jahre) steigert.

Idee Linear Regression: Ähnlich wie in Kirenz' Beispiel Linear Regression Basics möchten wir die lineare Regression nutzen, um herauszufinden, inwieweit die Werbeinvestition die Verkäufe innerhalb unserer Zielgruppe (18-34 Jahre) steigert.

Daten Linear Regression: Verkäufe und Werbeausgaben und eventuell (falls möglich) Geschlecht.



**Classification:**

Daten Classification: Monatliches Einkommen = Total * 10, Gender = 0,1 mit einer von uns festgelegten Anzahl, Age = random 18-34, Purchase = 0, 1 (zwischen Gender und Purchase den DF shufflen (-> df = df.sample(frac=1).reset_index(drop=True)))


## Algorithmen/Methoden:

**Clustering:**
- A/B-Test für zwei verschiedene Werbeanzeigen. -> Was erzeugt mehr Traffic?


**Regression:**



**Classification:**

