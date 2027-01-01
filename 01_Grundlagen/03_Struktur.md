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

## 1.3.2 Verzeichnisstruktur

Die Verzeichnisstruktur eines Projekts kann entsprechend dessen Anforderungen frei gestaltet werden. Projekte können beliebig viele Verzeichnisse und Unterverzeichnisse enthalten.

Ein führender Punkt bei Verzeichnisnamen kennzeichnet interne oder implementationsspezifische Verzeichnisse. Diese Konvention dient dazu, gewöhnliche Projektverzeichnisse von Verzeichnissen zu unterscheiden, die beispielsweise durch Pulsar oder zugehörige Werkzeuge verwaltet werden.

Beispiele:

- `.packages/` für installierte Pakete und deren Quelldateien.
- `.cache/` für zwischengespeicherte Kompilate und andere temporäre Build-Artefakte.

Der führende Punkt begründet keine eigene Sichtbarkeits- oder Zugriffsregel. Entwickler können solche Verzeichnisse selbst anlegen und verwenden. Durch Pulsar oder zugehörige Werkzeuge verwaltete Verzeichnisse sollten jedoch möglichst nicht manuell verändert werden.
