# Einleitung

Im Rahmen des Projektes 'Applied Data Analytics' wurden unter der Federführung einer fiktiven Unternehmensberatung, welche unter Zuhilfenahme von Datenanalysen andere Unternehmen berät, die generellen Methoden und Konzepte der Datenanalyse angewandt. Ziel dieser fiktiven Firma ist es, ihren Kunden, anhand ihrer Kunden- und Verkaufsdaten, Möglichkeiten zur Verbesserung ihrer Verkaufszahlen sowie Geschäftsmodelle aufzuzeigen. Zum Abschluss des Projektes werden ihren Kunden die Ergebnisse dann mittels eines interaktiven Dashboards präsentiert, auf dem, neben der Erzeugung von Reports sowie Excel-Tabellen, Datenvisualisierungen in Form von Graphen, Charts und Plots zu finden sind. 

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
