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

## 1.3.3 Ordner- und Dateinamen

Für Ordner- und Dateinamen gelten [einheitliche Namensregeln](./02_Namenskonventionen.md), die aufgrund des Import-Systems bewusst eingeschränkt sind.

Zulässig sind ausschließlich folgende Zeichen:

- Kleinbuchstaben `a-z`
- Großbuchstaben `A-Z`
- Unterstrich `_`

Zusätzlich gelten folgende Einschränkungen:

- Jeder Name muss mindestens einen Kleinbuchstaben enthalten.
- Ein führender Unterstrich ist zulässig, weitere unmittelbar aufeinanderfolgende führende Unterstriche sind nicht erlaubt.
- Weitere Unterstriche sind innerhalb des Namens zulässig.
- Ziffern und sonstige Sonderzeichen sind unzulässig.
- Namen, die ausschließlich aus Großbuchstaben und Unterstrichen bestehen, sind unzulässig.

Kleinschreibung wird grundsätzlich bevorzugt, insbesondere bei Verzeichnisnamen.

Die Schreibweise eines Dateinamens bleibt bei der Ableitung des Modulnamens erhalten. Beispielsweise ergibt `User.puls` den Modulnamen `User` und nicht `user`.

## 1.3.4 Dateitypen und Dateiendungen

Pulsar unterscheidet drei grundlegende Dateitypen:

- **Runtime-Code:** `.puls`
- **Typendateien:** `.pult`
- **Konfigurationsdateien:** `.pulc`

Die Dateiendung kennzeichnet den jeweiligen Dateityp. Sie ist nicht Bestandteil des Modulnamens und wird bei der Angabe eines Importpfads nicht berücksichtigt.
