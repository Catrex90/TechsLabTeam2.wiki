# Meeting Documentaions

## 2024/02/02, Saturday, Hackathon

### Termine

* weekly schedule: mondays 6 pm  :calendar:
* DS meeting: 2024/02/08 thursday, 7 pm, Selinay will attend  :calendar:
* next meeting group2: 2024/02/05, monday, 6 pm, Cara and Julia will attend  :calendar:
* evtl. kurzes Meeting am Mittwoch 17 Uhr um Selinay upzudaten, sie hat Klausur bis Dienstag.  :calendar:

### Project Hotel mit Verbindung Happiness gewählt.

Hotel Booking Prediction  
Dataset(s): https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand  
Project: https://www.kaggle.com/code/niteshyadav3103/hotel-booking-prediction-99-5-acc  

World Happiness Report  
Dataset(s): https://www.kaggle.com/datasets/unsdsn/world-happiness/data  
Project: https://www.kaggle.com/code/jesperdramsch/the-reason-we-re-happy 
 
* Rollen für diese Woche bis Montag, 12.02.:  
:sunglasses:  PM: Cara  
:nerd_face:  Docs: Julia  

* Repo, Wiki, Ordnerstrukturen wurden schon im Vorfeld erstellt.  
* jeder hat unter Code, erstmal seine eigenes Jupyternotebook wo er coden kann und wo seine Pfade richtig gesetzt sind.  


## 2024/02/05, monday
* Übersicht über die Daten gewonnen.
* ein paar Spalten haben nicht so großen Nutzen, die kommen raus (agent, company). Da stehen nur IDs hinter an die wir nicht rankommen wegen Datenschutzgründen
* Data cleaning ist schon geschehen, da muss man nicht viel machen.
* Jeder von uns soll sich bis nächsten Montag eine Fragestellung anschauen und im besten Falle coden, ansonsten wenn die Zeit nicht reicht in Unteraufgaben einteilen:
    1.  Woher reisen die Leute an?
    2.  Was sind die Hauptreisemonate?  
    3.  Wie lange bleiben die Gäste im Schnitt?  
* diese Fragen gibt es schon im Kaggle Projekt und wir wollen sie nachbauen am besten ohne in das Kaggle Projekt zu schauen.
* dann folgt noch eine weitere Spezifizierung im Project Scope, Cara fügt noch was hinzu und Julia überarbeitet es bis Mittwoch. (Lizenzen fügen wir vermutlich erst später hinzu, ist aber in unser Projectboard ToDo aufgenommen worden)
* die Frage war aufgekommen, ob es neuere Daten gibt. Die Daten beruhen auf einem Paper: https://www.sciencedirect.com/science/article/pii/S2352340918315191#bib4. Dort stehen die Kürzel Erklärungen. Die Daten haben die Autoren von der hotels’ PMS databases’ servers by executing a TSQL query on SQL Server Studio Manager. Frage noch nicht gänzlich geklärt.

## 2024/02/08, thursday 

* Sprint-Call mit der Gruppe
* Vorstellung des Project-Scopes und der Tickets 
* Tickets sollen Start- und Enddatum haben, vor allem wegen Roadmap am Ende 
* Ab jetzt jeder Sprint-Call kurze Präsentation von jeder Gruppe (5 min + 5 min Q&A) 
* Präsentation: 
   - Startseite
   - Team
   - vllt. Flow-Chart
   - Was haben wir erledigt?
   - Was noch zu tun? 


## 2024/02/13, tuesday

* Update-Call 
* Übersicht über aktuellen Stand  
* To-Dos bis zum nächsten Meeting besprochen 
* Rollen für diese Woche umverteilt
 - 😎 PM: Julia  
 - 🤓 Docs: Selinay


## 2024/02/19, monday

* Übersicht über aktuellen Stand 
  - Fragen zu Ende geplottet
* Präsentation bearbeitet für Sprint-Call
* Miro-Board erstellt: Brainstorming Happiness-Dataset
* Neue Tickets erstellt:
  - Dataset durchgehen & Brainstorming 
 - 😎 PM: Julia  
 - 🤓 Docs: Selinay

## 2024/02/22, thursday

* Sprint-Call in der Gruppe 
* Anwesend: Cara und Selinay
* Update über aktuellen Stand und die nächsten Schritte
* Wunsch für nächstes Mal: Tickets priorisieren und andere Darstellungsmöglichkeiten für Graphen wählen (z.B. andere Arten von Balken-  Diagrammen, etc.) und Zahlen angeben für die Diagramme

## 2024/02/26, monday
* Selinay konnte aus persönlichen Gründen nicht teilnehmen
* wir haben kurz über unser bisheriges Brainstorming zu der Datenkombi aus Happiness Report und Hotels gesprochen, sind aber noch unschlüssig, wie sinnvoll dies Kombination ist
*Julia wird die Ländernamen anpassen
*Selinay soll die drei Tabellen zu Happiness mergen (unter Vorbehalt)
*unsere bisherigen Graphen sammeln wir in einem separaten Feld im Miro Board um eine bessere Übersicht zu haben
*Cara geht in der nächsten Woche der Gästezahl pro Buchung nach und ob und wie viele Familien/Gäste mit Kindern anreisen. 
*Neue Rollen:
 - 😎 PM: Selinay 
 - 🤓 Docs: Cara

## 2024/03/04
* Selinay hatte beim mergen der verschiedenen Jahre der Happiness Daten einige Schwierigkeiten, weil die Spalten alle unterschiedlich benannt waren. Außerdem gibt es sehr viele Null Werte
* Julia hat versucht, die Hotel Datei in Bezug auf die Geodaten der Länder anzupassen, damit wir sie mit den Happiness Daten mergen könnten, aber die Datei war zunächst zu groß, sodass Julia auf eine andere kleine CSV-Datei mit Ländernkürzeln zurück greifen musste
*Cara hat ihre Datenanalyse vorgestellt, es gibt ein Problem ein Sunburst Diagramm zu plotten und andere Diagramme abzuspeichern
*Bis Donnerstag ergänzen wir unsere Präsi für das Data Science-Meeting am Donnerstag
*Julia und Selinay mergen die beiden Tabellen zu Happiness und Hotel
*Julia sucht nach Korrelationsmodellen, um zu gucken ob Happiness und Länder zusammen passen
*Cara macht eine Deep Dive zu den Gästen, basierend auf den Daten, die sie schon erhoben hat.

## 2024/03/11
* Cara hat die neuen Datenergebnisse vorgestellt
* Julia ist noch in der Recherche zu Korrelationsmodellen
* Selinay hat die Happiness-Tabellen gemerged und brauchte Hilfe beim pullen

## 2024/03/13 
* Anwesend: Cara und Selinay (Julia ist im Urlaub)
* 😎 PM: Cara 
* 🤓 Doku: Selinay übernimmt für Julia
* Plan für nächste Woche besprochen & Tickets aktualisiert 
* 2017 File mit geänderten Spaltennamen hochgeladen 

## 2024/03/24
* Julia und Selinay Update Meeting Korrelationsanalyse
* es besteht eine Korrelation: Ein Spearman-Korrelationskoeffizient von 0,53 deutet auf eine moderate bis starke positive Korrelation zwischen der Häufigkeit der Länder und den Happiness Scores hin. Der sehr kleine p-Wert (2.58e-09) zeigt an, dass diese Korrelation statistisch signifikant ist, was bedeutet, dass die Wahrscheinlichkeit, eine solch starke Korrelation rein zufällig zu erhalten, äußerst gering ist.
In anderen Worten bedeutet das, dass Länder mit höheren Happiness Scores tendenziell häufiger vertreten sind, während Länder mit niedrigeren Happiness Scores tendenziell seltener vertreten sind.
* Plan für weiteres Vorgehen siehe Projektboard

