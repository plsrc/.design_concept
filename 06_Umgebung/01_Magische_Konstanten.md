# 6.1 Magische Konstanten

## 6.1.1 Grundlagen

Magische Konstanten sind vordefinierte, unmittelbar verfügbare Werte, die Informationen über den aktuellen Quelltext, den [Ausführungskontext](../05_Erweitert/08_Runtime.md), das Programm und dessen Umgebung bereitstellen.

Sie müssen weder importiert noch explizit deklariert werden. Der Zugriff erfolgt direkt über ihren jeweiligen Namen. Die Konstanten stehen nach den Präambeldefinitionen in sämtlichen [Namenskontexten](../01_Grundlagen/05_Scope.md) zur Verfügung. Ihre Verfügbarkeit ist unabhängig davon, ob der Zugriff auf [Modulebene](./03_Dateimodule.md), innerhalb eines [Namespace](../05_Erweitert/01_Namensräume.md) oder innerhalb einer [Klasse](../03_Funktionen/07_OOP.md) erfolgt.

Alle magischen Konstanten sind unveränderlich. Bei zusammengesetzten Werten gilt dies rekursiv für sämtliche enthaltenen Elemente und Eigenschaften. Ein Objekt kann somit weder verändert noch durch das Hinzufügen, Entfernen oder Ersetzen einzelner Eigenschaften modifiziert werden. Entsprechendes gilt für Arrays und andere zusammengesetzte Datentypen.

Magische Konstanten stellen ausschließlich lesbare Werte bereit. Sie enthalten keine Funktionen oder Methoden.

Die bereitgestellten Werte unterscheiden sich hinsichtlich ihrer Ermittlung:

- **Statisch:** Der Wert steht bereits zur [Compilezeit](../07_Ökosystem/01_Compilerarchitektur.md) fest.
- **Kontextabhängig:** Der Wert ergibt sich aus dem jeweiligen Quelltext- oder Ausführungskontext.
- **Laufzeit:** Der Wert wird aus der tatsächlichen Ausführungsumgebung ermittelt.

## 6.1.2 Übersicht

| Konstante | Datentyp | Bereitstellung | Beschreibung |
|---|:-:|:-:|---|
| `__dir__` | `string` | Statisch | Verzeichnis der aktuellen Quelldatei |
| `__file__` | `string` | Statisch | Pfad der aktuellen Quelldatei |
| `__line__` | `int` | Kontextabhängig | Aktuelle Quelltextzeile |
| `__cwd__` | `string` | Laufzeit | Aktuelles Arbeitsverzeichnis |
| `__exe__` | `string` | Laufzeit | Pfad der ausführbaren Programmdatei |
| `__ns__` | `string` | Kontextabhängig | Aktueller Namespace |
| `__class__` | `string\|undefined` | Kontextabhängig | Name der aktuellen Klasse |
| `__fnc__` | `string\|undefined` | Kontextabhängig | Name der aktuellen Funktion |
| `__argc__` | `int` | Laufzeit | Anzahl der Kommandozeilenargumente |
| `__argv__` | `arr<string>` | Laufzeit | Kommandozeilenargumente |
| `__pid__` | `int` | Laufzeit | Prozess-ID |
| `__ppid__` | `int` | Laufzeit | Elternprozess-ID |
| `__task__` | `int\|undefined` | Kontextabhängig | Aktuelle Task-ID |
| `__tid__` | `int` | Kontextabhängig | Aktuelle Thread-ID |
| `__vers__` | `string` | Statisch | Pulsar-Version |
| `__build__` | `obj` | Statisch | Buildinformationen des Programms |
| `__os__` | `string` | Laufzeit | Betriebssystem |
| `__arch__` | `string` | Laufzeit | Prozessorarchitektur |
| `__host__` | `string` | Laufzeit | Hostname des Systems |
| `__path__` | `arr<string>` | Laufzeit | Suchpfade für ausführbare Programme |
| `__platform__` | `string` | Laufzeit | Plattformkennung |
| `__endian__` | `string` | Laufzeit | Byte-Reihenfolge |
| `__ptrbits__` | `int` | Laufzeit | Pointerbreite in Bit |
| `__env__` | `obj` | Laufzeit | Deklarierte Runtime-Konfiguration |
| `__cfg__` | `obj` | Laufzeit | Aufgelöste Konfigurationsinhalte |
| `__pkg__` | `obj\|undefined` | Statisch | Manifest des aktuellen Pakets |
| `__meta__` | `obj` | Laufzeit | Projekt-, Paket- und Runtime-Metadaten |

## 6.1.3 Quelldatei und Quelltext

Die Konstanten `__dir__` und `__file__` beziehen sich auf die Quelldatei, in der sich die jeweilige Zugriffsstelle befindet. `__dir__` liefert deren Verzeichnis, `__file__` den vollständigen Pfad.

`__line__` bezeichnet die aktuelle Zeile innerhalb der Quelldatei. Der Wert ist abhängig von der jeweiligen Quelltextposition.

Die Informationen beziehen sich auf den ursprünglichen Quelltext und nicht auf die Positionen innerhalb eines erzeugten Kompilats. Die konkrete Bereitstellung dieser Informationen im Kompilat bleibt der Implementierung überlassen.

## 6.1.4 Ausführungs- und Namenskontext

`__cwd__` liefert das aktuelle Arbeitsverzeichnis des laufenden Prozesses. Der Wert entspricht dem tatsächlichen Prozessarbeitsverzeichnis und berücksichtigt Änderungen während der [Programmausführung](./04_Programmausführung.md).

`__exe__` bezeichnet den Pfad der aktuell ausgeführten Programmdatei. Im Gegensatz zu `__file__` bezieht sich diese Konstante nicht auf eine Quelldatei, sondern auf das ausgeführte Programm.

`__ns__` liefert den Namen des aktuell geltenden [Namespace](../05_Erweitert/01_Namensräume.md). Verschachtelte Namespaces werden als vollständiger Namespace-Pfad angegeben. Auf der Modulebene (TL-Scope) lautet der Wert `global`.

`__class__` liefert den lokalen Namen der umschließenden [Klasse](../03_Funktionen/07_OOP.md). Innerhalb von Methoden einer solchen Definition bleibt der Wert auf die umschließende Definition bezogen.

`__fnc__` liefert den lokalen Namen der aktuell ausgeführten [Funktion](../03_Funktionen/03_Funktionen.md). Der Name wird nicht mit dem Namespace oder anderen Namensbestandteilen qualifiziert.

Vollständig qualifizierte Namen können bei Bedarf aus dem jeweiligen Namespace und dem lokalen Namen zusammengesetzt werden.

## 6.1.5 Programm- und Prozessinformationen

`__argc__` und `__argv__` stellen die beim Programmstart übergebenen [Kommandozeilenargumente](./05_Konfiguration.md) bereit. `__argc__` enthält deren Anzahl einschließlich des Programmeintrags. `__argv__` enthält die Argumente als unveränderliches Array von Strings. Der erste Eintrag `__argv__[0]` bezeichnet den Programmnamen beziehungsweise den übergebenen Programmpfad.

Die Verarbeitung und Auflösung von Kommandozeilenargumenten sowie deren Zusammenspiel mit der Präambeldeklaration `#argv` werden in [Abschnitt 6.5](./05_Konfiguration.md) beschrieben.

`__pid__` bezeichnet die Prozess-ID des aktuellen Programms. `__ppid__` bezeichnet die Prozess-ID des zugehörigen Elternprozesses.

`__task__` und `__tid__` beziehen sich auf den aktuellen Ausführungskontext. `__task__` liefert die Identität der aktuellen Runtime-Task, während `__tid__` die Identität des aktuellen Threads bezeichnet.

Tasks und Threads besitzen voneinander unabhängige Identitäten. Eine Task kann auf unterschiedlichen Threads ausgeführt werden, ohne dadurch ihre Task-Identität zu ändern. Umgekehrt können mehrere Tasks nacheinander oder nebenläufig auf demselben Thread ausgeführt werden, siehe [Abschnitt 5.5](../05_Erweitert/05_Nebenläufigkeit.md).

## 6.1.6 Versions- und Buildinformationen

`__vers__` stellt die verwendete Pulsar-Version als String bereit.

`__build__` liefert ein unveränderliches Objekt mit Informationen über den Build des aktuell ausgeführten Programms. Die enthaltenen Eigenschaften beschreiben den Build dieses Programms und nicht den Build der verwendeten Pulsar-Implementierung.

Die konkrete Struktur und die verfügbaren Eigenschaften des Objekts werden in [Abschnitt 7.2](../07_Ökosystem/02_Build.md) definiert.

## 6.1.7 System- und Plattforminformationen

`__os__` bezeichnet das Betriebssystem, auf dem das Programm ausgeführt wird. `__arch__` liefert die Prozessorarchitektur und `__host__` den Hostnamen des Systems.

`__path__` enthält die Suchverzeichnisse für ausführbare Programme. Der Wert wird als unveränderliches Array von Strings bereitgestellt und orientiert sich an der entsprechenden `PATH`-Konfiguration des Betriebssystems.

`__platform__` liefert eine standardisierte Plattformkennung, die Betriebssystem und Prozessorarchitektur kombiniert. Eine mögliche Schreibweise ist beispielsweise `linux-x86_64`.

`__endian__` bezeichnet die Byte-Reihenfolge des Systems. Die möglichen Werte sind `little` und `big`.

`__ptrbits__` gibt die Breite eines gewöhnlichen Datenpointers der verwendeten ABI in Bit an. Der Wert beschreibt die Pointerbreite des tatsächlich ausgeführten Programms und nicht lediglich die theoretische Adressbreite des Prozessors.

## 6.1.8 Projekt- und Runtime-Informationen

`__env__` stellt die über die Präambeldeklaration `#env` festgelegte Runtime-Konfiguration als unveränderliches Objekt bereit. Die enthaltenen Werte behalten ihre jeweiligen Datentypen. Betriebssystem-Umgebungsvariablen sind davon unabhängig und nicht Bestandteil dieser Konstante, siehe [Abschnitt 6.4](./04_Programmausführung.md).

`__cfg__` stellt die aufgelösten Konfigurationsinhalte des Programms bereit. Dazu gehören die durch das Konfigurationssystem ermittelten und zusammengeführten Konfigurationswerte. Einzelheiten zur Konfigurationsauflösung sind in [Abschnitt 6.5](./05_Konfiguration.md) festgelegt.

`__pkg__` enthält das Manifest des aktuellen Pakets als unveränderliches Objekt. Die Struktur und die Bedeutung der Manifestinhalte richten sich nach den [Regeln der Paketverwaltung](../07_Ökosystem/05_Paketverwaltung.md).

`__meta__` stellt übergreifende Metainformationen über das aktuelle Projekt, installierte Pakete und die Runtime bereit. Dadurch können beispielsweise Informationen über installierte Pakete und deren Versionen abgerufen werden, ohne die jeweiligen Pakete selbst importieren zu müssen.

Die Struktur und der Umfang der bereitgestellten Metadaten werden im Zusammenhang mit der [Paketverwaltung](../07_Ökosystem/05_Paketverwaltung.md) und der [Runtime](./04_Programmausführung.md) festgelegt.
