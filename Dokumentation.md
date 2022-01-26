
# Einleitung

Im Rahmen des Projektes 'Applied Data Analytics' wurden unter der Federführung einer fiktiven Unternehmensberatung, welche unter Zuhilfenahme von Datenanalysen andere Unternehmen berät, die generellen Methoden und Konzepte der Datenanalyse angewandt. Ziel dieser fiktiven Firma ist es, ihren Kunden, anhand ihrer Kunden- und Verkaufsdaten, Möglichkeiten zur Verbesserung ihrer Verkaufszahlen sowie Geschäftsmodelle aufzuzeigen. Zum Abschluss des Projektes werden ihren Kunden die Ergebnisse dann mittels eines interaktiven Dashboards präsentiert, auf dem, neben der Erzeugung von Reports sowie Excel-Tabellen, Datenvisualisierungen in Form von Graphen, Charts und Plots zu finden sind. 

# Projektorganisation

Das Projekt wurde in diesem Fall als Partnerarbeit bearbeitet und mit dem Projekt 'Data Storytelling', welches ebenfalls von Prof. Dr. Jan Kirenz durchgeführt wurde, verbunden. 
Innerhalb des Projekts gab es bereits einige Vorgaben bezüglich der Tools, die für das Projektmanagement genutzt werden sollten. 
Hierbei handelt es sich unter anderem um die Nutzung eines 'GitHub Project Boards'. Dieses [Kanban Board](https://github.com/Aaron-David-HdM/Applied-Data-Analytics/projects?type=beta) lässt sich in ein Repository auf 'GitHub' integrieren und eignet sich für die Dokumentation des Arbeitsprozesses. 
Der Webserver 'GitHub' wurde ebenfalls für die Strukturierung und Bereitstellung des Codes und der Daten, welche meist in Form von Jupyter Notebooks oder CSV-Dateien vorlagen, verwendet. Die Jupyter Notebooks wurden mit Hilfe von 'Google Colab' erstellt, so war es problemlos möglich, die Notebooks für beide Gruppenmitglieder zur kollaborativen Arbeit bereitzustellen und über GitHub zu versionieren. 
Als Tool für die Dokumentation gibt es, ähnlich wie das 'GitHub Project Board' die Möglichkeit, ein Wiki in ein bestehendes GitHub-Repository einzubinden. Zur Gestaltung der einzelnen Seiten wird ausschließlich markdown verwendet. Außerdem können die erstellten Seiten beliebig angeordnet werden und es wird automatisch ein Inhaltsverzeichnis mit Verlinkungen erzeugt. 


# Konzept der Unternehmensberatung

Die fiktive Unternehmensberatung erhält von ihren Kunden Auträge, im Folgenden Use Cases genannt sowie einen Zugang zu Kunden- und Geschäftdaten für verschiedenste Datenanalysen. Ziel dieser Analysen ist es, den zu beratenden Kunden Möglichkeiten aufzuzeigen, wie sie ihre Verkaufsszahlen, Kundenzufriedenheit oder Geschäftsmodelle verbessern und anpassen können.


# Use Case 1 - A/B-Test:

Der erste Auftrag bestand darin, die Besucherzahlen zweier, im Internet geschalteter Werbeanzeigen genauer zu analysieren, um zu ermitteln, welche der beiden Werbungen mehr Besucherzahlen auf der Shopseite des Kunden generiert. Dabei stand besonders die Zielgruppe des Kunden im Fokus, welche aus den 18 bis 34 Jahre alten Kunden besteht, um so ihr neues Sortiment bestmöglich an die entsprechende Altersgruppe vermarkten zu können. 


### Was ist ein A/B-Test?

Der A/B-Test ist eine Testmethode, um zwischen zwei verschiedene Optionen - beispielsweise Website-Elementen - die bestmögliche Option zu identifizieren. Mit ihm können Unternehmen zielgerichtete und testbasierte Entscheidungen treffen, welche zuvor bereits an der gewünschten Zielgruppe getestet wurden.  
Wird A/B-Testing beispielsweise für die Optimierung einer Website eingesetzt, so wird ein bestimmtes Element der Website verändert. Bei der Durchführung wird der Testgruppe A die Website ohne eine Veränderung dargestellt, während Testgruppe B die Website inklusive der Veränderung sieht. 
Es gibt einige Punkte, die es während eines A/B-Tests zu beachten gilt. Ein wichtiger Aspekt ist die Auswahl der Testgruppen, welche optimalerweise gleichgroß sein sollten. Außerdem sollte die Veränderung der Website nicht zu umfangreich sein, damit die Ergebnisse interpretierbar bleiben. 
Durch die Verwendung mehrerer A/B-Tests kann sich ein Unternehmen den Bedürfnissen der Zielgruppe besser anpassen. Diese Testmethode stellt einen der zentralen Erfolgsfaktoren von Unternehmen wie 'Google' oder 'Netflix' dar (vgl. Witzenleiter, 2021, S.2 f.)

### Datenbeschaffung

Im Rahmen dieses Use Cases wurden Daten aus dem 'Google Merchandise Store' über 'Google Analytics' bezogen und für die jeweiligen analytischen Aufgaben etwas zurechtgeschnitten. Das Trackingtool 'Google Analytics' stellt für Unternehmen eine Möglichkeit dar, verschiedenste Daten zu ihrer Onlinepräsenz sowie ihren Onlinegeschäften zu sammeln, analysieren und visualisieren. Neben Daten wie der Absprungrate von Website-Besuchern, Sitzungsdauer und Kampagnentracking sammelt 'Google Analytics' auch demografische Daten wie das Alter, Land oder Geschlecht über die Besucher einer Website. Durch die Erfassung dieser Daten kann sich das Unternehmen oder der Betreiber der Website beispielsweise Werbemaßnahmen überlegen, um so gezielt bestimmte Zielgruppen anzusprechen und seine Geschäfte zu optimieren. Selbstverständlich sind diese Daten für Dritte nicht einsehbar. 'Google' ermöglicht es jedoch durch die öffentliche Bereitstellung von Echtzeitdaten ihres 'Merchandise Stores' mit sehr realitätsnahen Daten zu arbeiten. Daher stammt der in diesem Use Case verwendete Datensatz von 'Google Analytics'. Auf dem Trackingdashboard können einzelne Teilmengen der Analytics-Daten - sog. Segmente - bequem zu einem Datensatz zusammengesetzt werden. Für den A/B-Test waren Segmente zu den Besucherzahlen, dem Zeitraum sowie dem Alter der Besucher nötig. Diese können dann nach dem Zusammensetzen des Datensatzes als CSV-Datei oder Excel-Tabelle heruntergeladen werden.

### Datenbereinigung und Datenanpassung

Für die Durchführung des A/B-Tests wird jeweils ein Datensatz der Testgruppe A und B benötigt. Die beiden Datensätze sollten im gleichen Zeitraum entstanden sein und sich durch die ausgewählte Zielgruppe unterscheiden. Da dies jedoch auf 'Google Analytics' nicht möglich war, wurde ein Datensatz im Zeitraum eines beliebigen Monats heruntergeladen und für beide Testgruppen benutzt. Damit dies möglich war, mussten die Daten von Testgruppe B etwas verändert und auf die Bedürfnisse der Testmethode angepasst werden.  
'Google Analytics' hat zudem eine Beschränkung was die maximale Anzahl der zu verknüpfenden Segmente angeht. Somit mussten die verschiedenen Altersgruppen zunächst auf zwei Tabellen aufgeteilt und im Nachhinein wieder zu einer Tabelle zusammengeführt werden.   
Die finalen Rohdatensätze bestehen aus der Variable 'Tag', welche den Tag des Seitenzugriffs der jeweiligen Altersgruppe dokumentiert, der Variable 'Zeitraum' welche den Zeitraum angibt, in dem der A/B-Test stattfand, der Variable 'Segment', welche die Altersgruppe des jeweiligen Tages beschreibt sowie die Spalte 'Nutzer', welche die Besucherzahlen der Altersgruppen des jeweiligen Tages beschreiben.



Zuletzt beinhaltet der benutze Datensatz sechs Spalten zu den verschiedenen Altersgruppen '18-24', '25-34', 35-44', '45-54', '55-64' und '65+', da die Daten in diese aufgeteilt wurden. 

