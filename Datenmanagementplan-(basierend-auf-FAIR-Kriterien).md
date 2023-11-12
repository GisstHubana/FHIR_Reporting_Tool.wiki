## **Inhaltsverzeichnis**

**1.** [**Administrative Daten**](#1-administrative-daten)

**2.** [**Verantwortlichkeiten (Kontaktdaten)**](#2-verantwortlichkeiten-kontaktdaten)

**3.** [**Datenmanagement**](#3-datenmanagement)

 - **3.1** [Datenerhebung (Daten generieren und bearbeiten)](#31-datenerhebung-daten-generieren-und-bearbeiten)

 - **3.2** [Datenspeicherung und Datenzugriff](#32-datenspeicherung-und-datenzugriff)

 - **3.3** [Datendokumentation](#33-datendokumentation)

 - **3.4** [Data Sharing](#34-data-sharing)



## **1. Administrative Daten**

|Projekt ID|[Projektarbeit_FHIR_Reporting_Tool_Fuchs_Gross](https://github.com/GisstHubana/FHIR_Reporting_Tool)|
| :- | :- |
|Projektname|FHIR_Reporting_Tool|
|Projekttitel|Erstellung eines FHIR_Reporting_Tool basierend auf Testdaten des Kerndatensatzes der Medizininformatik-Initiative|
|Projektlaufzeit (Beginn/Ende)|02.10. bis 12.11.2023|
|Geplantes Publikationsdatum | Geplante Fertigstellgung am 12.11.2023|
### Projektbeschreibung mit Datensatzbeschreibung 
Das Projekt Erstellung eines FHIR_Reporting_Tool basierend auf Testdaten des Kerndatensatzes der Medizininformatik-Initiative dient dem Sammeln und der Analyse medizinischer Daten zu Forschungszwecken.


### Projektbeteiligte
|Bereich|Name|
| :- | :- | 
|Projektbetreuer|M. Sc. Timo Fuchs|
|Studienleitung (Principal Investigator), falls bekannt ORCID| Tatjana Groß|
|Zuständige Ethikkommission|n.a.|
|Relevante Policies|n.a.|
|Zu beachtende Vorgaben von Dritten|n.a.|
### Finanzierung
|Name|Beschreibung|
| :- | :- |
|Programmförderung|Eigenfinanzierung|
|Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)|keine|
|Datum der Erstellung/Änderung DMP, Version|<11-12-2023, Version 1>|erste Revision 12.11.2023|


## **2. Verantwortlichkeiten (Kontaktdaten)**


|Funktion|Name / Kontaktdaten|Kommentar|
| :- | :- | :- |
|Projektmanagement|Tatjana Groß|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|
|main responsible Code Engineer |Tatjana Groß|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|
|main responsible Datamanager |Tatjana Groß|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|

## **3. Datenmanagement**

### **3.1 Datenerhebung (Daten generieren und bearbeiten)**

Die Rohdaten wurden über [öffentliche Testserver des Kerndatensates der Medizininformatik Initiative](https://github.com/medizininformatik-initiative/kerndatensatz-testdaten) sowie als [Testdaten](https://github.com/medizininformatik-initiative/kerndatensatz-testdaten/tree/master/Test_Data) bezogen werden.

Auch wenn es sich um generierte, fiktive Patientendaten handelt, so werden diese Daten wie realen Patientendaten gehandhabt. Aufgrund dessen ist eine Datenschutzfolgeabschätzung (DSFA) nach der [Datenschutz-Grundverordnung (DSGVO)](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32016L0680) nötig. Die DSFO ist hier zu finden: <br>

* [Datenschutzfolgenabschätzung](https://github.com/GisstHubana/FHIR_Reporting_Tool/wiki/Datenschutzfolgenabsch%C3%A4tzung-DSFA)  

Die Datenanalyse des FHIR-Reporting-Tool-Projekts beruht auf generierten Testdaten des Kerndatensatzes der Medizin-Informatik-Initiative.

Die Quelldatendokumentation, der Link zum Datenbankschema und der Code der Quelldaten, sind hier zu finden: <br>

* [Dokumentation der Quelldaten](https://github.com/medizininformatik-initiative/kerndatensatz-testdaten/tree/master/Test_Data)
* [Datenbankschema](https://github.com/medizininformatik-initiative/kerndatensatz-testdaten/tree/master)
* [Link zu Code der Quelldaten in Rohdatenbank einließt](https://github.com/GisstHubana/FHIR_Reporting_Tool/blob/main/Code/fhir_reporting_tool.ipynb)

Die Quelldaten werden Anhand des ETL-Prozesses verarbeitet (ETL -> Extract, Transform, Load). Dabei werden zunächst ein Überblick über die Daten gewonnen, in dem entsprechende Pandas-Dataframes erstellt werden.

Zum Abschluss wird die Archivierung dokumentiert, um der Umgang mit den Daten für Dritte  des Projektes ReHealthCo festgehalten (Reusability). Dazu wird beschrieben von wo Zugriff auf das Projekt ermöglicht wird. Daneben wird bestätigt, dass die Forschungsdaten den FAIR Kriterien entsprechen.

* [Link zur Archierung (WIKI)](https://github.com/GisstHubana/FHIR_Reporting_Tool/wiki/Archivierung)
* [Link zu FAIR](https://github.com/GisstHubana/FHIR_Reporting_Tool/wiki/Archivierung#forschungsdaten-entsprechen-fair)

### **3.2 Datenspeicherung und Datenzugriff**

#### **Zugriff**

In diesem Projekt sind sämtliche Daten öffentlich als Testdaten zugänglich.

#### **Speicherung**

Neugenerierte Daten, wie beispielsweise eine Datenbank, werden bei der Ausführung des Codes in der virtuellen Umgebeung erzeugt und sind somit für jeden zugänglich. Ist das Speicher einer Kopie der in der virtuellen Umgebung generierte Datei gewünscht, so sollte diese bei Ausführung des Codes erstellt werden.

Ablage des Master-Codes in GitHub: 

* [Code](https://github.com/GisstHubana/FHIR_Reporting_Tool/tree/main/Code) 


#### **Datenorganisation inklusive Versionierung**

* Die Ordnerstruktur ist wie in 3.1 einsehbar klar hierarchisch organisiert.

* Die Versionierung aller Daten wir über die Vorgegebene Struktur von GitHub durchgeführt. Dabei wird in der Regel auf das Issue verwiesen, welches bearbeitet wird, und im Anschluss eine kurze Beschreibung der Änderung vorgenommen. <br>

|Daten |Format |Aufbewahrt in |Verfügbargemacht für |
|:-|:-|:-|:-|
|Quelldaten |.json/.ndjson/.xlsx |[GitHub-Repositorium der Medizininformatik-Inititative](https://github.com/medizininformatik-initiative/kerndatensatz-testdaten/tree/master) |GitHub-Repositorium |
|Code | .ipynb; .html |[GitHub-Repositorium](https://github.com/GisstHubana/FHIR_Reporting_Tool/tree/main) |GitHub-Repositorium |
|Grafiken | .png; .md |[GitHub-Repositorium](https://github.com/GisstHubana/FHIR_Reporting_Tool/tree/main/Diagramme) |GitHub-Repositorium |


#### **Datenerhaltung (inkl. Speicherung und Backup)**

Die Quelldaten liegen auf der GitHub-Repositorium-Seite der Medizin-Informatik-Initiative vor.


#### **Langzeitarchivierung**

* Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über dieses GitHub Repositorium. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre im Google Drive abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal 1 GB.

#### **Zugriffssicherheit**

Die Quelldaten sind als Testdaten des Kerndatensatze öffentlich einsehbar.

### **3.3 Datendokumentation**

Eine Dokumentation der Quelldaten liegen im GitHub Repository der Medizininformatikinitiative vor.

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* Auflistung aller relevanten Datensätze 
  * [Blaze-Server](https://mii-agiop-3p.life.uni-leipzig.de/blaze)
  * [[Tabelle Conditions]]
  * [[Tabelle Medications]]
  * [[Tabelle Encounters]]
* Auflistung aller generierten Metadaten im Data Warehouse  
  * [Dimensionstabelle rhcpat_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcpat_df)
  * [Dimensionstabelle rhccon_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhccon_df)
  * [Dimensionstabelle rhcmed_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcmed_df)
  * [Dimensionstabelle rhcenc_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcenc_df)
* Für die Präzisierung der Diagnosen wird diese Ontologie verwendet:
  * [SNOWMED CT](https://www.snomed.org/) 
* Auflistung aller relevanten Methoden, Programme, log-files
  * [Google Colaboratory](https://colab.research.google.com/)
  * [Python](https://www.python.org/downloads/)
  * [GitHub](https://github.com/)
  * [SQLite3 online](https://sqliteonline.com/)
  * [FAIRDOM](http://fair-dom.org/about)
  * [mermaid](https://mermaid.js.org/intro/) 
  * [simpelshow](https://simpleshow.com/de/)
  * [Canva](https://www.canva.com/de_de/)
  * [Camtasia](https://www.techsmith.de/camtasia.html)

#### Versionierung des Codes
##### [Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb) und [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb)
|Werkzeug|Version|
|:-|:-|
|Python|3.8.10 Serial No. 0|
|Pandas|1.3.5|
|csv.|1.0|

##### [EDA-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_EDA.ipynb) und [Prediction-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_EDA.ipynb)
|Werkzeug|Version|
|:-|:-|
|Python|3.8.10 Serial No. 0|
|Pandas|1.3.5|
|csv.|1.0|
|seaborn|0.11.2|

* Auflistung der Ergebnisdateien


### **3.4 Data Sharing**

#### **Publikation, Verfügbarmachung der Daten**

* Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über Dr. med. Sabine Sayegh-Jodehl, Tatjana Groß, Jan Eric Schoberer.

Die Verfügbarmachung und Bereitstellung des [Codes](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Code) und des [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse) erfolgt über dieses Repositorium:

* [Fuenfgeld/DMA2023TeamD](https://github.com/Fuenfgeld/DMA2023TeamD)

* Lizenz des Codes: Apache 2.0 Lizenz 
  * [Link zur Lizens](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/LICENSE.md)

* Lizenz der Daten: MIT Lizenz
  * [Link zur Lizenz](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/LICENSE%20DATA)

* Urheberrechte: Tatjana Groß; 2023