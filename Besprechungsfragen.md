# Fragen vom 16.12.2021

Stimmt es, dass der A/B-Test eine Datenbeschaffungsmaßnahme ist? (So stellen wir uns das vor.)
> Antwort: Ja, stimmt. Zählt dennoch als UseCase.

Wie kommen die Daten auf Google Analytics zustande? Prozente und Anzahl stimmen oft nicht überein. Wir haben die [Daten](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/UseCase_1/Testgruppe_A.csv) nun angepasst.
> Antwort: Manche Besucher konnten von Google Analytics keiner Altersgruppe zugeordnet werden, weshalb die Gesamtbesucherzahlen sich von den addierten Besucherzahlen mit Altersgruppe unterscheidet. Passt so, wie wir es gemacht haben!

Wie genau soll unsere fiktive Firma (Auftraggeber) von uns definiert werden?
> Antwort: Skizzieren reicht aus (Oberflächliches Beschreiben.)

Frage zum Report: Was genau kommt in die PDF ? (Erklärungen zum Dashboard oder nochmals Visualisierungen, die wir der Firma vorstellen?)
> Antwort: Erklärungen und Visualisierungen aufgebaut wie ein Handout (für z.B. Personen, die nicht das waren.)

Big Idea Worksheet: Was ist mit der [audience](https://drive.google.com/file/d/1rqKJSGaK7wyiClDi6RO-weDc3Vrhg5ZJ/view) gemeint? Wir denken dabei an das Unternehmen, dem wir unsere Ergebnisse präsentieren. Stimmt das?
> Antwort: Das Publikum, welchem wir unsere Ergebnisse vorstellen. (Die Firma, die uns engagiert hat.)

Soll das Dashboard auf einem Server laufen oder reicht es, wenn es lokal abrufbar/ausführbar ist?
> Antwort: Lokal reicht aus.

Wir haben unsere Daten an Hand des A/B-Tests generiert (Altersgruppen und Aufrufzahlen). Können wir diese Daten auch für die Regression und die Classification benutzen?
> Antwort: Ja, aber bringt uns ja nix.


***
# Fragen vom 23.12.2021

**Unsere Idee zu Usecase 2:**
Marktsegmentierung: Kunden basierend auf ihren demografischen Merkmalen und ihrem Kaufverhalten gruppieren (clustern), um eine Marktstrategie für die Firma, die uns engagiert hat, auszuarbeiten.

Dafür würden wir erneut auf Daten von Google Analytics zurückgreifen. Aufbauend auf unserem ersten Usecase würden wir nun herausarbeiten wollen, welche Zielgruppe welche Produkte kauft, um so der jüngeren Zielgruppe möglichst viele, passende Produkte anbieten zu können. Weiter untersuchen wir wieviel Geld die einzelnen Kunden bei ihrem Kauf ausgeben. Außerdem wollen wir noch das Besuch-zu-Kaufverhältnis untersuchen.

Einen Termin vereinbaren.
> Termin: In größerer Runde. Und weitere, kurze Besprechungen nach den Ferien.


Dürfen wir unsere Doku auch im [GitHub-Wiki](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/wiki) umsetzen?
> Antwort: Ja!

Bei der Durchführung des A/B-Tests gibt es eine Variable (n), die die Anzahl der Nutzer der Seite angibt. Also in unserem Fall wie oft jemand auf die Werbung geklickt hat. Sollte diese Zahl für die Datensätze A und B gleich sein? [Unser Test](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/UseCase_1/Durchf%C3%BChrung_A_B-Test.ipynb), [Ihr Beispiel](https://colab.research.google.com/github/kirenz/python-notebooks/blob/main/ab-test/ab_test_tutorial.ipynb#scrollTo=BSTo2jXbaN5w)
> Antwort: Nein, müssen nicht gleich sein.

Bei unserem Binomialtest kommt als Ergebnis eine sehr niedrige Zahl raus. Ist das so richtig? 
> Antwort: Ergebnis von 0,00 deuten. -> Ist wohl ein gutes Ergebnis. 

Frage zum Report: Was soll genau in die Excel-Tabelle? Nur Rohdaten oder bereinigte Daten?
> Antwort: Bereinigte Daten. (Geht darum, zu zeigen, dass wir Excel-Tabellen exportieren können.)

Wir würden gerne in Data Storytelling für jeden Usecase jeweils den erfolgreichsten/zielführendsten Algorithmus präsentieren. Nicht jeden, aber kurzes Erwähnen der anderen durchgeführten Algorithmen. In Ordnung?
> Antwort: Ja, ist sinnvoll.

Visualisierungen in Applied Data Analytics mit 'Seaborn' und in Data Storytelling mit 'plotly'? -> Doppelte Arbeit?
> Antwort: Wir können Plotly für beides benutzen.

Wie werden die Analysen von Data Analytics in Data Storytelling angewandt? Werden alle drei Use Cases im Dashboard angezeigt?
> Antwort: Nein müssen nicht, aber machen wir.


***
# Fragen für den 13.01.2022:

Anhand welcher Kriterien entscheidet man sich zwischen dem k-Means-Algorithmus und dem Ward-Algorithmus?
> Antwort: Sehr situativ und hat viel Interpretationsspielraum. Keine festen Regeln. 

Was ergibt hier mehr Sinn? 3 oder 4 CLuster? Auch im Hinblick auf unsere Daten. [Clusteranalyse mit dem gesamten Datensatz](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/UseCase_2/Durchf%C3%BChrung%20der%20Clusternanalyse%20mit%20dem%20gesamten%20Datensatz.ipynb) Betrifft aber theoretisch alle Clusteranalysen.
> Antwort: So wie wir es gemacht haben, ist es gut. Vier Cluster aufgrund der Datenlage ist sinnvoll! 

Sind diese prozentualen Unterschiede bereits Signifikant? [Bessere Bewertungen und niedrigere Ausgaben ](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/UseCase_2/Durchf%C3%BChrung%20der%20Clusternanalyse%20mit%20unterdurchschnittlichen%20Bewertungen.ipynb)
> Antwort: Müsste weiter untersucht werden (Hypothesentest), gehört aber nicht  zu diesem Projekt. Kann aber in der Dokumentation erwähnt werden. 

Wann ist die Präsentation / Deadline in den beiden Projekten?
> Antwort: KW6 oder 7.

Wo kommt die Interpretation der Ergebnisse hin? Unser Vorschlag: Knappe Interpretation in Applied Data und ausführlichere Interpretation für Data Storytelling. Hier werden die Ergebnisse ja auch den Zuhörern vorgestellt.
> Antwort: 

Wo finden wir den Bewertungsbogen/ die Bewertungskriterien?
> Antwort: Kommt noch. 

Findet die Präsentation online statt? 
> Antwort: Wahrscheinlich online.

Am Montag, den 24.01.2022 ist ein Termin um 14:15 Uhr, an dem ich aufgrund einer Prüfung nicht teilnehmen kann.

***
# Fragen für den 24.01.2022:
Wann sind die Präsentationen?
> Antwort: 14.02. oder 15.02. Applied Data Analytics und 09.02. Data Storytelling

Klassifikation: 
Das Ergebnis der Klassifikation ist leider nicht so gut. Zumindest laut unserer Interpretation:
- Nicht-Käufer als Käufer (falsch-positiv) nicht so schlimm, weil er sowieso nichts gekauft hätte.
- Käufer als Nicht-Käufer (falsch-negativ) schlecht, weil wir möglicherweise einen Käufer verlieren.

- Precision und Recall sind bei der Käuferklasse leider beide nicht gut.
- Auch die accuracy und der f1-score sind nicht sonderlich berauschend. 

[Klassifikation](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/blob/main/UseCase_3/Durchfuehrung%20der%20Klassifikationsanalyse.ipynb).

Was können wir dagegen machen? Kann das für dieses Projekt so stehen bleiben?

> Antwort:Ja wir müssen nur gut erklären können, warum wir uns für welchen Threshold entschieden haben und was Accuracy/Precision/Recall ist und wie diese durch den Threshold beeinflusst werden.

Zu einer Unternehmensberatung gehört abschließend ja auch eine Beratung dazu. Wie weit muss diese umgesetzt werden?
> Antwort: Nicht so weit.

An der praktischen Umsetzung haben wir durchgehend zusammen gearbeitet. Wie sollen wir das in der Doku festhalten? Sie wollten ja, dass wir erkennbar machen, wer and welchen Inhalten gearbeitet hat.
> Antwort: Einmal am Anfang schreiben, dass wir alles zusammen bearbeitet haben.

Wir sollen uns in Data Storytelling auch am Data Science Lifecycle orientieren. Wenn wir jedoch nicht auf unsere Datenbeschaffung/Datenbereinigung und auf das Model eingehen sollen, wo fangen wir dann beim Data Science Lifecycle an? 
> Antwort: Lifecylce fällt raus.

Zählt das Dashboard als Deployment des Data Science Lifecycles?
> Antwort: Lifecylce fällt raus.

Bewertungskriterien
> Antwort: Kommen...

Können wir im Quellenverzeichnis die Zitation mittels APA als Linknamen verwenden und unter der jeweiligen Zitation die Quelle verlinken? -> Schöne Nutzung von Markdown. Und ebenso bei möglichen Abbildungen?

Beispiel: [Darwin Core Task Group, (2015, 02. Juni). Darwin Core XML guide. TDWG. [16.08.2021]](https://dwc.tdwg.org/xml/.)
> Antwort: Ja dürfen wir.

Wir wollten in der Dokumentation auch über den Code schreiben. Müssen dort auch grundlegender Code erklärt werden?
> Antwort: Ja so wie wir es wollen. Mit Code-Markdown einfügen!

Müssen wir Ihre Folien als Quellen angeben?
> Antwort: Nein.

**Regression nochmal mit mehr YearlyPurchases machen!**

***

# Fragen für den 27.01.2022:

Wie ausführlich sollte der Report in Data Storytelling sein?
> Antwort: Es sollte ungefähr wie die Präsentation in stärker kommentiert sein, damit es Außenstehende verstehen können. Hauptsächlich ist unser fiktives Use Case von Bedeutung und die Abbildungen sollen kommentiert werden. Erklärungen zum Code sind nicht Teil des Reports. 

Wie würden in Data Storytelling nur auf den A/B-Test, das Clustering und die Classification eingehen. Ist das in Ordnung, wenn wir nicht auf alle vier Use Cases von 'Applied Data Analytics' eingehen?
> Antwort: Wir können theoretisch auch nur auf ein Use Case eingehen. Es geht nur um die Ergebnisse und die Methoden aus 'Applied Data Analytics' sind unwichtig und müssen nicht erneut erwähnt werden. 

Die Abgaben der Module sind schon einige Tage vor der finalen Präsentation geplant. Beinhaltet die Abgabefrist trotzdem auch die Folien für die Präsentation? 
>Antwort: Ja :(

Vorgabe für die finale Abgabe ist es, die Dateien als ZIP-Datei hochzuladen. Das ist bei manchen Teilen das Abgabe nicht möglich, wie beispielsweise bei der Dokumentation (GitHub Wiki). Wie soll das gehandhabt werden? 
> Antwort: Wir sollen ihm einen Link zu unserer Dokumentation zukommen lassen, er wird diesbezüglich auch noch eine E-Mail schicken. 

Unser Code sollte an manchen Stellen nicht erneut ausgeführt werden, da sich sonst die Werte ändern würden und unsere Interpretation dann ihren Sinn verlieren würde. Sollen wir Ihnen am Anfang der Dateien diesbezüglich einen Hinweis hinterlassen? 
> Antwort: Ist nicht nötig, Herr Kirenz weiß das. 