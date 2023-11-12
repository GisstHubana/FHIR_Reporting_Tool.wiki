## Projekt [FHIR_Reporting_Tool](https://github.com/GisstHubana/FHIR_Reporting_Tool/tree/main)
### Kurzbeschreibung des Projektes:
[Link zur Beschreibung](https://github.com/GisstHubana/FHIR_Reporting_Tool/tree/main#readme)

Durch Datenexport und Transformation werden die Testdaten fiktiver Patienten für die geplanten Analysen zusammengestellt. 

Im Sinne des Art. 35 Abs. 3 DS-GVO wäre bei der Arbeit mit Echtdaten eine Datenschutzfolgenabschätzung notwendig, da es bei Patientendaten um Daten mit hohem Schutzbedarf handelt. Im Rahmen dieses Projektes wurden aber nur öffentlich zugängliche Testdaten verwendet.

## Zu verarbeitende Daten:
### Verarbeitung von personenbezogener Daten
Zunächst wird auf Patient:innen Stammdaten und Daten zu Medikation und medizinischen Begegnung mit Krankenhauseinrichtungen sowie erteilten Einwilligungen eingegangen. Bei der übersichtlichen Darstellung der Ausgangsdaten werden umfangreich personenbezogene Daten und zur eindeutigen Identifizierung einer natürlichen Person (Name, Geburtsdatum, Adresse, ) sowie Gesundheitsdaten (Patientenidentifikationsnummer, Diagnosen, Behandlungszeitpunkte, Medikamente) verarbeitet.

## Pseudonymisierung und Anonymisierungsschritte
Da es sich um Testdatenhandelt erfolgt keine Pseudo- bzw. Anonymisierung.

## Zugriffsregelung
Die Test-Rohdaten sind für jeden frei zugänglich. 

## Risiken
Es besteht ein allgemeines Risiko auf Datenverlust durch Diebstahl.

## Grad des Risikos 
(laut Risikoanalyse nach Hinweisen des [Bayrischen Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de/de/thema_dsfa.html))

![image](https://github.com/GisstHubana/FHIR_Reporting_Tool/blob/main/Diagramme/Risikobewertung.png)

Der Risikograd ist als **"normal"** einzuschätzen.

## Schutzmaßnahmen
Die Pflege der Testserver und des GitHub-Repositoriums unterliegt dem allgemein gültigen Sicherheitsstandart.
Das Forschungsprojekt folgt den üblichen Strategien zur guten wissenschaftlichen Praxis.