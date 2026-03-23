# Tournament Management Modulith

Für den Service `service/tournamentmgmt` werden Spring-Modulith-Dokumente als PlantUML-Quellen und AsciiDoc-Dateien erzeugt.

## Generierung

Die Dateien werden absichtlich nicht bei einem normalen `./mvnw test` erzeugt. Zum Aktualisieren der Dokumentation:

```bash
cd service/tournamentmgmt
./mvnw test -Dmodulith.docs=true -Dtest=TournamentmgmtDocumentationTests
```

## Ablage

Die generierten Dateien liegen unter `wiki/Architecture/generated/tournamentmgmt/`.

- Übersichtsdiagramm als PlantUML: [generated/tournamentmgmt/components.puml](generated/tournamentmgmt/components.puml)
- Aggregiertes Dokument: [generated/tournamentmgmt/all-docs.adoc](generated/tournamentmgmt/all-docs.adoc)

Zusätzlich werden pro Modul eine PlantUML-Datei `module-<modul>.puml` und eine AsciiDoc-Datei `module-<modul>.adoc` erzeugt.

Die PlantUML-Dateien werden direkt committed, damit die Diagrammquellen im Wiki nachvollziehbar bleiben.
