# Tournament Management Modulith

Die PlantUML- und AsciiDoc-Exporte fuer `service/tournamentmgmt` bleiben die Quelle der Wahrheit im Haupt-Repository unter `service/tournamentmgmt/docs/modulith/generated/`. Dieses Wiki bindet daraus erzeugte SVG-Kopien ein, damit die Diagramme direkt lesbar sind.

## Aktualisierung

Zuerst die Modulith-Quellen im Haupt-Repository regenerieren:

```bash
cd service/tournamentmgmt
./mvnw test -Dmodulith.docs=true -Dtest=TournamentmgmtDocumentationTests
```

Danach die Wiki-SVGs aus den `.puml`-Dateien rendern:

```bash
./service/tournamentmgmt/docs/modulith/render-wiki-svg.sh
```

Die gerenderten Wiki-Dateien liegen unter `wiki/Architecture/generated/tournamentmgmt-svg/`.

## Overview

![Tournamentmgmt overview](generated/tournamentmgmt-svg/components.svg)

## Administration

![Administration module](generated/tournamentmgmt-svg/module-administration.svg)

## Planning

![Planning module](generated/tournamentmgmt-svg/module-planning.svg)

## Setup

![Setup module](generated/tournamentmgmt-svg/module-setup.svg)

## Setup / Phases

![Setup phases module](generated/tournamentmgmt-svg/module-setup.phases.svg)

## Setup / Rules

![Setup rules module](generated/tournamentmgmt-svg/module-setup.rules.svg)

## Setup / Configuration

![Setup configuration module](generated/tournamentmgmt-svg/module-setup.configuration.svg)
