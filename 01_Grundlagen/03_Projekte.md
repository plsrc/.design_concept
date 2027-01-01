# 1.3 Projekt- und Dateistruktur

## 1.3.1 Projekte

Ein Pulsar-Projekt ist eine eigenständige Einheit, die als Ganzes wiederverwendet werden kann.

Ein gültiges Projekt kann bereits aus einer einzelnen Quelldatei bestehen. Umfangreichere Projekte können beliebig viele Quelldateien und Unterverzeichnisse enthalten.

Pulsar unterstützt unterschiedliche Arten von Projekten:

- **Bibliotheksprojekte:** Projekte, die Funktionalitäten zur Wiederverwendung bereitstellen.
- **Ausführbare Projekte:** Projekte, die eigenständig ausgeführt werden können.
- **Gemischte Projekte:** Projekte, die sowohl Bibliotheken als auch ausführbare Programme enthalten.

Ein Projekt kann mehrere Programmeinstiegspunkte besitzen. Für jedes enthaltene ausführbare Programm ist ein entsprechender Einstiegspunkt erforderlich. Reine Bibliotheksprojekte benötigen keinen Programmeinstiegspunkt.

Für die Veröffentlichung eines Projekts ist ein Manifest erforderlich. Ein Manifest ist jedoch keine Voraussetzung für die Gültigkeit eines Projekts.
