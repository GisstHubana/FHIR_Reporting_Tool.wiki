## **Inhaltsverzeichnis**

**1.** [**Administrative Daten**](#1-administrative-daten)

**2.** [**Verantwortlichkeiten (Kontaktdaten)**](#2-verantwortlichkeiten-kontaktdaten)

**3.** [**Datenmanagement**](#3-datenmanagement)

 - **3.1** [Datenerhebung (Daten generieren und bearbeiten)](#31-datenerhebung-daten-generieren-und-bearbeiten)

 - **3.2** [Datenspeicherung und Datenzugriff](#32-datenspeicherung-und-datenzugriff)

 - **3.3** [Datendokumentation und Metadaten erstellen](#33-datendokumentation-und-metadaten-erstellen)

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
|Projektleiter|Dr. rer. nat. Maximilian Fünfgeld|
|Studienleitung (Principal Investigator), falls bekannt ORCID| DMA2023 Team D|
|Zuständige Ethikkommission|n.a.|
|Relevante Policies|n.a.|
|Zu beachtende Vorgaben von Dritten|n.a.|
### Finanzierung
|Name|Beschreibung|
| :- | :- |
|Programmförderung|Eigenfinanzierung|
|Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)|keine|
|Datum der Erstellung/Änderung DMP, Version|<03-03-2023, Version 2>|dritte Revision 06.03.2023|


## **2. Verantwortlichkeiten (Kontaktdaten)**


|Funktion|Name / Kontaktdaten|Kommentar|
| :- | :- | :- |
|Projektmanagement|Dr. med. Sabine Sayegh-Jodehl|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>sabine.sayegh-jodehl@master-bids.de
|main responsible Code Engineer |Tatjana Groß|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|
|main responsible Datamanager |Jan Eric Schoberer| Forscher, Student im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>jan.eric.schoberer@master-bids.de|

## **3. Datenmanagement**

### Übersicht des Datenflusses 

Das folgende Schema stellt dar, wie die Daten bearbeitet und dokumentiert wurden. Auf die einzelnen Schritte die im Schema dargestellt werden wird im Anschluss weiter eingegangen.

![](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenfluss_V3_300.png)

### **3.1 Datenerhebung (Daten generieren und bearbeiten)**

Den Ursprung der Daten, anhand welcher die Fragestellung analysiert werden soll, bilden synthetische Patientendaten. Diese werden vom Synthea<sup>TM</sup> bezogen. In Synthea<sup>TM</sup> werden synthetische Patientendaten generiert. welche die vollständige Anamnese der Patienten darstellen soll. Eine genaue Beschreibung der Stammdaten kann im Wiki von [Synthea<sup>TM</sup>](https://github.com/synthetichealth/synthea/wiki) eingesehen werden.

Im Anschluss wird mit den Daten wie mit realen Patientendaten umgegangen. Aufgrund dessen ist eine Datenschutzfolgeabschätzung (DSFA) nach der [Datenschutz-Grundverordnung (DSGVO)](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32016L0680) nötig. Die DSFO ist hier zu finden: <br>

* [Datenschutzfolgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenschutzfolgenabsch%C3%A4tzung-DSFA)  

Die Datenanalyse im ReHealthCo-Projekt beruht auf einem Archiv aus Patientendaten aus verschiedenen Krankenhäusern. Um die [Hypothese](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Fragestellung-und-Hypothesen) des Projekts zu belegen werden geeignete Daten aus diesem Archiv extrahiert. Um die Zahl der Patienten einzuschränken wird dabei nur auf Patienten eingegangen die mit den Krankheiten Asthma, Covid19 oder dem metabolischen Syndrom (Metabolic_Syndrom_Disease) assoziiert werden. Die Quelldaten bestehen aus den Relationen 'patients', 'conditions', 'medication' und 'encounters'. 

Die Quelldatendokumentation, anhand welcher das ReHealthCo-Projekt bearbeitet wird und der Link zum Code der die Quelldaten in die Rohdatenbank einließt, sind hier zu finden: <br>

* [Dokumentation der Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten)
* [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#datenbankschema)
* [Link zu Code der Quelldaten in Rohdatenbank einließt](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb)

Die Quelldaten werden Anhand des ETL-Prozesses verarbeitet (ETL -> Extract, Transform, Load). Dabei werden zuerst die Daten der drei Krankheitsbilder zusammengeführt. Daraufhin wird eine Selektion der Attribute in den vier Relationen durchgeführt, damit die Relationen spezifisch auf die Hypothese zugeschnitten werden. Außerdem findet im selben Schritt die Anonymisierung statt, um Personenbezogene Daten die nicht für die Fragestellung benötigt werden zu entfernen. Zuletzt wird im ETL-Prozess die Pseudonymisierung und die Transformation der Daten durchgeführt.

Die Dokumentation des ETL-Prozesses ist hier zu finden:

* [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess) 
  * [Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#pseudonymisierung)
  * [Schlüsseltabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#schl%C3%BCsseltabelle)
  * [Transitive Abhängigkeiten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transitive-abh%C3%A4ngigkeiten)
  * [Transformationen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transformation) 
* [Link Code ETL](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb)

Die finale Auswahl der Daten aus dem ETL-Prozess wird im Data Warehouse dargestellt. Die einzelnen Datensätze werden als Dimensionstabelle dargestellt und für eine vereinfachte Analyse in der Faktentabelle zusammengeführt. <br>

Die Struktur des Data Warehouses ist hier zu finden: <br>

* [ReHealthCo Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse)
  * [Stern-Schema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#stern-schema)
  * [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#faktentabelle)
  * [Dimensionstabellen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Die Dokumentation der Datenbestände im Data Warehouse, aufgrund welcher die Sekundäranalyse stattfindet, ist hier zu finden: <br>
 
* [Dimensionstabellen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Der Code der die Dimensionstabellen zu einer Faktentabelle zusammenführt, ist hier zu finden: <br>

* [Code Data Warehouse](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=z3FN0qX3jmul) 

Nachdem die benötigten Daten im ETL-Prozess in einer Faktentabelle zusammengefasst wurden, werden sie anhand des EDA-Prozess und Prediction-Prozess analysiert, Ausreiser wurden aus der Datenbank entfernt. Die Ergebnisse der Analyse werden in diesem Wiki unter 'Analysen und Ergebnisse' zusammengefasst.

* [Code EDA-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_EDA.ipynb) 
  * [Code Ausreisser entfernen](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_EDA.ipynb#scrollTo=1He59vjvusC7)
* [Code Prediction-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_EDA.ipynb)
* [Wiki Analysen und Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Analysen-und-Ergebnisse)

Zum Abschluss wird die Archivierung dokumentiert, um der Umgang mit den Daten für Dritte  des Projektes ReHealthCo festgehalten (Reusability). Dazu wird beschrieben von wo Zugriff auf das Projekt ermöglicht wird. Daneben wird bestätigt, dass die Forschungsdaten den FAIR Kriterien entsprechen.

* [Link zur Archierung (WIKI)](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung)
* [Link zu FAIR](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung#forschungsdaten-entsprechen-fair)

### **3.2 Datenspeicherung und Datenzugriff**

#### **Zugriff**

In diesem Projekt kann zwischen nur internen zugänglichen Daten und externen Daten unterschieden werden. Bei dein Daten, die der Öffentlichkeit nicht zugänglich sind, handelt es sich um Patientendaten, deren Veröffentlichung durch die DSGVO geschützt ist. Zugriff auf die internen Daten haben lediglich der Projektleiter und die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#2-verantwortlichkeiten-kontaktdaten) für das Projekt.

Bei folgenden Dateien handelt es sich um nur intern zugängliche Daten:

* [Quelldaten, Link zu Metadaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten)
* [Dimensionstabellen, Link zu Metadaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Folgende Daten sind öffentlich zugänglich:

* [Master-Code](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Code)
* [Faktentabelle anonym_rhcpat.csv](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/csv_data/anonym_rhcpat.csv)
* [Link zu Metadatenschema der Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-anonym_rhcpat.csv)

#### **Speicherung**

Die Quelldaten (.csv files) und die Dimensionstabellen werden in einem internen Google-Drive gespeichert. Der Zugriff auf den Master-Code und die Faktentabelle wird über dieses GitHub Repositorium ermöglicht. 

Ablage des Master-Codes in GitHub: 

* [Code](https://github.com/Fuenfgeld/DMA2023TeamD) 

Ablage der Faktentabelle in GitHub:

* [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/csv_data/anonym_rhcpat.csv)


#### **Datenorganisation inklusive Versionierung**

* Die Ordnerstruktur ist wie in 3.1 einsehbar klar hierarchisch organisiert.

* Die Versionierung aller Daten wir über die Vorgegebene Struktur von GitHub durchgeführt. Dabei wird in der Regel auf das Issue verwiesen, welches bearbeitet wird, und im Anschluss eine kurze Beschreibung der Änderung vorgenommen. <br>

|Daten |Format |Aufbewahrt in |Verfügbargemacht für |
|:-|:-|:-|:-|
|Quelldaten |.csv |Google-Drive |Zugang nur intern |
|RHC-Datenbank |.csv; .db |Google-Drive |Zugang nur intern |
|Code |.ipynb; .txt |Google-Drive, [GitHub-Repositorium](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Code) |GitHub-Repositorium |
|Grafiken | .png; .svg; .txt; .md |Google-Drive, [GitHub-Repositorium](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Diagramme) |GitHub-Repositorium |


#### **Datenerhaltung (inkl. Speicherung und Backup)**

Die Quelldaten liegen vorerst gespeichert im .csv Format auf dem Google-Drive vor.

* aus Rohdaten Generierung von Stammdaten durch Auswahl von geeigneten Attributen

* Speicherung und Backup Google Drive durch Google, GitHub durch Projektbeteiligte


#### **Langzeitarchivierung**

* Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über dieses GitHub Repositorium. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre im Google Drive abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal 10 GB.

* Zusätzlich wird der Code so wie alle Datenbanken im internen Google Drive abgelegt.

Die noch noch nicht anonymisierten Quelldaten werden dauerhaft im Google-Drive gespeichert. Auf diesen haben nur die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) zugriff. 

* Öffentliche Daten: Patienten sind anonym - Pseudonym verwendet

#### **Zugriffssicherheit**

Die Quelldaten sowie die Dimensionstabellen sind nur für die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) einsehbar und liegen in einem Google Drive. Der Drive ist nur für die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) über den persönlichen Google Account der mit einem individuellen Passwort geschützt ist zugänglich. Nach der [Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#pseudonymisierung) sind die Patientendaten in Form der Faktentabelle öffentlich zugänglich.

### **3.3 Datendokumentation und Metadaten erstellen**

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in dem GitHub Repository diesen Projekts.
* Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* Auflistung aller generierten relevanten (Roh-) Datensätze 
  * [Tabelle Patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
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