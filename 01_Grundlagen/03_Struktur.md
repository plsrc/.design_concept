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

vgl. [7.5 Paketverwaltung](../07_Ökosystem/05_Paketverwaltung.md)

## 1.3.2 Verzeichnisstruktur

Die Verzeichnisstruktur eines Projekts kann entsprechend dessen Anforderungen frei gestaltet werden. Projekte können beliebig viele Verzeichnisse und Unterverzeichnisse enthalten.

Ein führender Punkt bei Verzeichnisnamen kennzeichnet interne oder implementationsspezifische Verzeichnisse. Diese Konvention dient dazu, gewöhnliche Projektverzeichnisse von Verzeichnissen zu unterscheiden, die beispielsweise durch Pulsar oder zugehörige Werkzeuge verwaltet werden.

Beispiele:

- `.packages/` für installierte Pakete und deren Quelldateien.
- `.cache/` für zwischengespeicherte Kompilate und andere temporäre Build-Artefakte.

Der führende Punkt begründet keine eigene Sichtbarkeits- oder Zugriffsregel. Entwickler können solche Verzeichnisse selbst anlegen und verwenden. Durch Pulsar oder zugehörige Werkzeuge verwaltete Verzeichnisse sollten jedoch möglichst nicht manuell verändert werden.

## 1.3.3 Ordner- und Dateinamen

Für Ordner- und Dateinamen gelten [einheitliche Namensregeln](./02_Namenskonventionen.md), die aufgrund des [Import-Systems](../06_Umgebung/02_Import_Export.md) bewusst eingeschränkt sind.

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

## 1.3.5 Aufbau einer Quelldatei

Quelldateien besitzen einen einheitlichen grundsätzlichen Aufbau. Dieser gliedert sich in drei Bereiche:

1. [Importe](../06_Umgebung/02_Import_Export.md)
2. [Präambel-Deklarationen](../06_Umgebung/05_Konfiguration.md)
3. [Top-Level-Scope](./05_Scope.md) (TL-Scope)

Die Präambel umfasst die speziellen Deklarationen `#env`, `#argv` und `#config`.

Der TL-Scope enthält Definitionen und weitere Anweisungen, die unmittelbar auf Dateiebene stehen.

Importe stehen grundsätzlich vor den Präambel-Deklarationen.

Eine Quelldatei benötigt weder eine besondere Einstiegsmethode noch einen reservierten Funktionsnamen. Insbesondere sind weder eine vorgeschriebene `main()`-Funktion noch ein `__main__`- oder `run`-Konstrukt vorgesehen.

Der [Programmeinstieg](../06_Umgebung/04_Programmausführung.md) erfolgt unmittelbar über die dafür vorgesehene Quelldatei und deren TL-Scope.

Beispiel:

```pulsar
import lib.io
import ./core/user

#env :
  max_memory : 1024
  max_time : 120

namespace application:
  // Definitionen und Anweisungen
```

## 1.3.6 Organisation und Verantwortlichkeit

[Quelldateien](../06_Umgebung/03_Dateimodule.md) sollten jeweils eine klare Aufgabe beziehungsweise Verantwortlichkeit besitzen und thematisch zusammengehörige Inhalte bündeln.

Sie sollten möglichst nicht als Sammelbecken für unterschiedliche, voneinander unabhängige Funktionalitäten dienen. Bei der Aufteilung und Organisation von Quelldateien sollte das Single-Responsibility-Principle (SRP) als Orientierung berücksichtigt werden.

Besonders umfangreiche Dateien sollten nach Möglichkeit in kleinere, sinnvoll abgegrenzte Dateien aufgeteilt werden. Dabei ist eine klare und nachvollziehbare Projektstruktur einer künstlichen Aufteilung vorzuziehen.

Umgekehrt sollten kleine Dateien nicht unnötig weiter untergliedert werden, wenn dadurch lediglich kleinteilige oder zusammenhangslose Mikrodateien entstehen.

Bibliotheken können bewusst mehrere thematisch zusammengehörige Funktionalitäten bündeln und sind von dieser Empfehlung nicht grundsätzlich ausgeschlossen.
