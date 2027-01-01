# 6.2 Import und Export

Import und Export ermöglichen die explizite Bereitstellung und Verwendung von Definitionen über Dateigrenzen hinweg. Jede Quelldatei kann sowohl importieren als auch exportieren. Eine Unterscheidung zwischen Import- und Exportdateien besteht nicht.

Sämtliche Importe und Exporte müssen ausdrücklich angegeben werden. Es gibt weder automatische Importe noch automatische Exporte. Die Verknüpfung von [Dateimodulen](./03_Dateimodule.md) erfolgt ausschließlich über die hier beschriebenen Deklarationen.

## 6.2.1 Grundlagen

Jede Datei kann Definitionen exportieren und Definitionen aus anderen Dateien, [Paketen](../07_Ökosystem/05_Paketverwaltung.md) oder [Standardbibliotheken](../07_Ökosystem/03_Standardbibliotheken.md) importieren. Beide Möglichkeiten sind unabhängig voneinander und können innerhalb derselben Datei beliebig kombiniert werden.

Es gibt keine implizite Sichtbarkeit zwischen unterschiedlichen Dateimodulen. Eine Definition steht anderen Dateien ausschließlich dann zur Verfügung, wenn sie ausdrücklich exportiert wurde. Umgekehrt wird eine exportierte Definition erst durch einen entsprechenden Import im aufrufenden Dateimodul verfügbar.

Exportierbar sind sämtliche Definitionen, die unmittelbar auf Ebene des Top-Level-Scopes (TL-Scope) einer Datei stehen. Definitionen innerhalb untergeordneter lexikalischer Scopes können nicht unabhängig von ihrer umschließenden Definition exportiert werden.

Für Dateimodule gelten die allgemeinen Regeln zu Scopes und Namensauflösung aus [Abschnitt 1.5](../01_Grundlagen/05_Scope.md).

## 6.2.2 Export

Eine Definition kann auf zwei Arten exportiert werden. Beide Schreibweisen sind gleichwertig und können innerhalb derselben Datei beliebig miteinander kombiniert werden.

Eine Möglichkeit besteht darin, eine bereits definierte Definition über eine separate Exportdeklaration bereitzustellen. Dabei können mehrere Bezeichner innerhalb einer gemeinsamen Liste durch Kommata getrennt angegeben werden:

```pulsar
x : 42
calculate_sum ( a <int>, b <int> ) : a + b

export x, calculate_sum
```

Alternativ kann `export` unmittelbar vor der jeweiligen Definition angegeben werden:

```pulsar
export x : 42
export calculate_sum ( a <int>, b <int> ) : a + b
```

Beide Formen können beliebig kombiniert werden. Auch mehrere voneinander unabhängige Exportlisten innerhalb einer Datei sind zulässig.

Wird derselbe Bezeichner mehrfach exportiert, ist dies zulässig. Der Compiler gibt in diesem Fall lediglich einen Hinweis aus. Ein mehrfacher Export führt weder zu einer zusätzlichen Definition noch zu einer mehrfachen Bereitstellung des betreffenden Namens.

Beispielsweise:

```pulsar
export x : 42
export x
```

Die Angabe eines nicht existierenden Bezeichners innerhalb einer Exportdeklaration ist dagegen ein Compilerfehler.

Eine pauschale Exportdeklaration wie `export *` ist nicht vorgesehen. Jeder Export muss über einen oder mehrere konkrete Bezeichner ausdrücklich angegeben werden.

### 6.2.2.1 Bestandteile von Klassen und Namensräumen

Wird eine [Klasse](../03_Funktionen/07_OOP.md) oder ein [Namensraum](../05_Erweitert/01_Namensräume.md) exportiert, sind sämtliche zugehörigen Bestandteile automatisch Bestandteil des Exports unter dem Namen der jeweiligen Definition beziehungsweise des Namespace.

Die einzelnen Bestandteile müssen nicht zusätzlich exportiert werden. Sie bleiben über die umschließende Definition erreichbar und werden nicht als eigenständige Namen im exportierenden Dateimodul bereitgestellt.

Es gilt hier insbesondere die Sichtbarkeit der untergeordneten Definitionen, vgl. [](../03_Funktionen/10_Sichtbarkeit.md).

### 6.2.2.2 Veränderlichkeit exportierter Inhalte

Der Export verändert grundsätzlich nicht die Eigenschaften einer Definition. Insbesondere bleiben die Regeln zur Veränderlichkeit und Unveränderlichkeit vollständig erhalten.

Gewöhnliche Variablen bleiben veränderlich. Eigenschaften von Objekten und Elemente von Arrays sowie anderen zusammengesetzten Datentypen bleiben ebenfalls veränderlich, sofern sie nicht ausdrücklich als `readonly` gekennzeichnet sind.

Die übrigen exportierten Definitionen sind grundsätzlich nicht veränderlich.

### 6.2.2.3 Reexport

Bereits importierte Definitionen können wiederum exportiert werden. Dadurch können Dateimodule eine eigene öffentliche Schnittstelle bereitstellen, die Definitionen aus anderen Modulen weiterreicht.

Für den Reexport gelten dieselben Regeln und Schreibweisen wie für gewöhnliche Exporte.

Beispielsweise:

```pulsar
import lib.io.{print}

export print
```

Die ursprüngliche Definition wird dabei nicht erneut definiert. Der Export stellt lediglich die bereits importierte Definition unter dem lokalen Namen erneut zur Verfügung.

## 6.2.3 Import

Importdeklarationen binden Definitionen anderer Dateimodule in den [Namenskontext](../01_Grundlagen/05_Scope.md) der importierenden Datei ein.

Ein Import reserviert grundsätzlich genau einen Namen im TL-Scope der importierenden Datei. Die einzelnen exportierten Definitionen eines Moduls werden nicht automatisch als eigenständige Namen in diesem TL-Scope reserviert.

Ein vollständiger Modulimport stellt das importierte Modul unter einem gemeinsamen Namen bereit. Auf dessen exportierte Definitionen kann anschließend über diesen Namen und die entsprechenden qualifizierten Namenspfade zugegriffen werden.

Beispielsweise:

```pulsar
import lib.io

io.print( 'Hallo Welt' )
```

Der Importname `io` wird im TL-Scope reserviert. Die einzelnen Definitionen des Moduls werden nicht zusätzlich als eigenständige Namen eingebunden.

Ein Modul muss mindestens eine exportierte Definition bereitstellen, um über `import` importiert werden zu können. Der Import eines Moduls ohne Exporte ist ein Compilerfehler.

Die Ausführung eines Moduls unabhängig von der Übernahme seiner Exporte sowie die damit verbundenen Seiteneffekte und die Modulinitialisierung werden in [Abschnitt 6.3](./03_Dateimodule.md) behandelt.

## 6.2.4 Importquellen

Pulsar unterscheidet grundsätzlich drei Importquellen. Die Schreibweise bestimmt eindeutig, aus welcher Quelle ein Import aufgelöst wird.

### 6.2.4.1 Standardbibliotheken

[Standardbibliotheken](../07_Ökosystem/03_Standardbibliotheken.md) werden über den reservierten Namensraum `lib` angesprochen.

```pulsar
import lib.io
import lib.math
```

Standardbibliotheken sind Bestandteil der Pulsar-Umgebung und müssen nicht separat installiert werden.

### 6.2.4.2 Installierte Pakete

Installierte [Pakete](../07_Ökosystem/05_Paketverwaltung.md) werden über ihren jeweiligen Paketnamen importiert. Einzelne Einstiegspunkte eines Pakets können über einen qualifizierten Namen angesprochen werden.

```pulsar
import http
import my_package

import http.fetch
import http.query
```

Die verfügbaren Einstiegspunkte eines Pakets müssen ausdrücklich im jeweiligen [Paketmanifest](../07_Ökosystem/05_Paketverwaltung.md) definiert sein. Ein Import kann ausschließlich auf dort deklarierte Einstiegspunkte zugreifen.

Pakete können mit einer konkreten Version importiert werden. Die Versionsangabe erfolgt über `@` und eine vollständige Versionsnummer im Semver-Format `X.Y.Z`.

```pulsar
import http@2.1.0
import http@3.3.6
```

Damit können unterschiedliche Versionen desselben Pakets innerhalb eines Projekts verwendet werden. Die daraus entstehenden Namenskollisionen richten sich nach den allgemeinen Regeln zur Namensauflösung und werden in [Abschnitt 6.2.5](#625-namensauflösung) behandelt.

### 6.2.4.3 Projekteigene Dateien

[Dateien](./03_Dateimodule.md) innerhalb des eigenen Projekts werden ausschließlich über relative Pfade importiert.

Ein relativer Importpfad muss immer mit `.` oder `..` beginnen. Dadurch ist eine Verwechslung mit Standardbibliotheken oder installierten Paketen ausgeschlossen.

```pulsar
import ../core/Database
import ../core/User
import ../utils/formatter
import ./calculations
```

Die Dateiendung wird bei Importen nicht angegeben. Sie ist nicht Bestandteil des Modulnamens.

Eine automatische Auflösung über eine Datei namens `index.puls` findet nicht statt. Der angegebene Pfad muss eindeutig auf eine vorhandene Quelldatei aufgelöst werden können.

Nicht auflösbare Importe sind grundsätzlich Compilerfehler. Das gilt gleichermaßen für nicht vorhandene Dateien, Standardbibliotheken, nicht installierte Pakete und nicht deklarierte Paketeinstiegspunkte.

## 6.2.5 Namensauflösung

Der lokale Name eines Imports ergibt sich grundsätzlich aus dem letzten Namensbestandteil des Importpfads beziehungsweise Paketnamens.

Dabei wird der letzte Bestandteil nach dem jeweiligen Trennzeichen verwendet:

| Import | Lokaler Name |
|---|---|
| `import lib.io` | `io` |
| `import http` | `http` |
| `import http.fetch` | `fetch` |
| `import ./modules/User` | `User` |
| `import ../utils/formatter` | `formatter` |

Der lokale Name wird unabhängig von der Importquelle nach dieser Regel bestimmt.

Es gelten die Regeln aus den [Abschnitten 1.2](../01_Grundlagen/02_Namenskonventionen.md) und [1.3](../01_Grundlagen/03_Struktur.md).

### 6.2.5.1 Aliase

Über `as` kann ein eigener lokaler Name angegeben werden. Der Alias ersetzt den automatisch ermittelten Namen vollständig.

```pulsar
import my_package as p
import ../core/Database as db
```

Für Aliase gelten uneingeschränkt die allgemeinen Namensregeln aus [Abschnitt 1.2](../01_Grundlagen/02_Namenskonventionen.md).

Bei versionsabhängigen Paketimporten ist ein Alias insbesondere dann erforderlich, wenn mehrere Versionen desselben Pakets gleichzeitig eingebunden werden:

```pulsar
import http@2.1.0 as http2
import http@3.3.6 as http3
```

Ohne unterschiedliche Aliase würden beide Importe denselben lokalen Namen `http` reservieren und dadurch einen Compilerfehler verursachen.

### 6.2.5.2 Namenskollisionen

Jeder Importname muss innerhalb des TL-Scopes eindeutig sein. Doppelte Namen führen unmittelbar zu einem Compilerfehler.

Dabei ist unerheblich, ob der Name automatisch aus dem Importpfad abgeleitet oder ausdrücklich über einen Alias vergeben wurde.

Die allgemeinen Regeln zum Shadowing und zur Namensauflösung bleiben davon unberührt, vgl. [Abschnitt 1.5](../01_Grundlagen/05_Scope.md).

### 6.2.5.3 Globaler Import

Mit `global` können sämtliche exportierten Definitionen eines Moduls unmittelbar in den TL-Scope der importierenden Datei eingebunden werden.

```pulsar
import global lib.io
import global http
import global ../core/Database
```

Im Gegensatz zu einem gewöhnlichen Modulimport wird dabei nicht der Modulname reserviert. Stattdessen werden alle exportierten Definitionen des importierten Moduls unter ihren jeweiligen Namen im TL-Scope verfügbar gemacht.

Die Schreibweise ist für sämtliche Importquellen zulässig. Sie unterliegt denselben Regeln zur Namensauflösung und zu Namenskollisionen wie gewöhnliche Definitionen und Importe.

Da ein globaler Import zahlreiche Namen im TL-Scope reservieren kann, ist seine Verwendung mit [besonderer Sorgfalt](../01_Grundlagen/13_Codeformatierung.md) abzuwägen. Insbesondere können zusätzliche Exporte eines importierten Moduls bei späteren Änderungen zu Namenskollisionen führen.

Der Compiler kann deshalb einen Hinweis auf mögliche Wartbarkeitsprobleme und die Risiken eines globalen Imports ausgeben. Ein solcher Hinweis verhindert die Kompilierung nicht.

## 6.2.6 Explizite Elementimporte

Neben dem Import eines vollständigen Moduls können einzelne exportierte Definitionen unmittelbar importiert werden.

Dazu werden die gewünschten Bezeichner innerhalb geschweifter Klammern angegeben. Mehrere Definitionen werden durch Kommata voneinander getrennt.

```pulsar
import lib.io.{print}
import lib.fs.{read, write}
import http.{fetch}
```

Bei dieser Schreibweise werden ausschließlich die ausdrücklich angegebenen Definitionen unter ihren jeweiligen Namen im TL-Scope reserviert. Der Name des übergeordneten Moduls wird nicht zusätzlich eingebunden.

Ein Alias kann für jedes importierte Element unabhängig angegeben werden:

```pulsar
import lib.io.{print as out}

out( 42 )
```

Die Regeln zur Namensauflösung und zu Namenskollisionen gelten auch für Elementimporte uneingeschränkt.

Ein Alias für die gesamte Elementimportliste ist nicht vorgesehen. Folgende Schreibweise ist deshalb unzulässig:

```pulsar
import http.{fetch} as x
```

Der Alias muss unmittelbar innerhalb der Importliste dem jeweiligen Bezeichner zugeordnet werden:

```pulsar
import http.{fetch as x}
```

### 6.2.6.1 Umfang von Importen

Standardmäßig sollte möglichst nur das importiert werden, was tatsächlich benötigt wird. Explizite Elementimporte ermöglichen eine genaue Angabe der benötigten Definitionen und machen Abhängigkeiten unmittelbar sichtbar.

Pulsar unterstützt grundsätzlich Tree Shaking für Standardbibliotheken, installierte Pakete und projektinterne Module. Der Compiler erkennt nicht benötigte Bestandteile und kann diese bei der Kompilierung entfernen.

Auch vollständige Modulimporte bleiben zulässig. Sie sollten jedoch möglichst vermieden werden, wenn tatsächlich nur einzelne Definitionen benötigt werden.

Der Compiler kann einen Hinweis ausgeben, wenn beispielsweise aus einem Modul mit 300 exportierten Definitionen lediglich eine Hand voll Definition verwendet wird. Der Hinweis soll zur Verwendung eines gezielteren Elementimports anregen.

Tree Shaking bleibt unabhängig von der gewählten Importform möglich. Auch ein vollständiger Modulimport oder ein globaler Import verhindert die Erkennung und Entfernung nicht benötigter Bestandteile nicht.

## 6.2.7 Typimporte

Eigene [Typdefinitionen](../05_Erweitert/10_Typensystem.md) können ebenso wie andere Definitionen exportiert und importiert werden. Für Typimporte gelten grundsätzlich dieselben Regeln zur Namensauflösung, zu Aliases und zur Sichtbarkeit.

Dies gilt sowohl für Typdefinitionen innerhalb gewöhnlicher Quelldateien mit der Endung `.puls` als auch für reine Typdateien mit der Endung `.pult`.

### 6.2.7.1 Typen innerhalb von Elementimporten

Bei expliziten Elementimporten wird das Schlüsselwort `type` unmittelbar vor dem jeweiligen Typnamen angegeben.

```pulsar
import http.{fetch, get, type Request, type Response}
```

Typen und gewöhnliche Definitionen können innerhalb derselben Importliste beliebig miteinander kombiniert werden.

Die getrennte Angabe von Typ- und Runtime-Importen ist jedoch ausdrücklich zulässig und insbesondere bei umfangreichen Importlisten zu bevorzugen.

Beispielsweise:

```pulsar
import type http.{Request, Response}
import http.{fetch, get, request}
```

Beide Schreibweisen sind gleichwertig. Die Trennung dient ausschließlich der besseren Strukturierung und Übersichtlichkeit.

### 6.2.7.2 Reine Typimporte

Wenn ausschließlich Typdefinitionen importiert werden, wird `type` unmittelbar vor der Importquelle angegeben.

```pulsar
import type http
import type ./types/core
```

Diese Schreibweise gilt sowohl für reine Typimporte aus `.puls`-Dateien als auch für den Import von `.pult`-Dateien.

Reine Typimporte stellen ausschließlich Typinformationen für die Compilezeit bereit. Sie lösen keinen Runtimecode aus und verursachen daher keine [Laufzeitseiteneffekte](../05_Erweitert/06_Seiteneffekte.md).

Fehlt bei einem reinen Typimport die erforderliche Kennzeichnung durch `type`, gibt der Compiler eine Warnung aus.

Eine doppelte Typkennzeichnung ist dagegen unzulässig. Wird bereits der gesamte Import als Typimport gekennzeichnet, darf innerhalb der zugehörigen Elementimportliste kein weiteres `type` angegeben werden.

Beispielsweise:

```pulsar
import type http.{type Request}
```

Diese Schreibweise führt zu einem Compilerfehler.

## 6.2.8 Zirkuläre Importe

Zirkuläre Importe sind grundsätzlich nur dann zulässig, wenn sämtliche beteiligten Importe reine Typimporte sind.

Reine Typimporte können sich gegenseitig referenzieren, da sie ausschließlich der Compilezeit dienen und keinen Runtimecode ausführen.

Sobald ein Import Seiteneffektpotential besitzt, sind zirkuläre Abhängigkeiten unzulässig. Dies betrifft insbesondere gewöhnliche Modulimporte und Importe, die eine [Modulinitialisierung](./03_Dateimodule.md) zur Laufzeit erforderlich machen.

Ein erkannter zirkulärer Import mit Seiteneffektpotential ist ein Compilerfehler.

## 6.2.9 Sortierung und Compiler-Hinweise

Importdeklarationen innerhalb einer Datei müssen einer festgelegten Reihenfolge folgen. Die Sortierung erfolgt grundsätzlich in drei aufeinanderfolgenden Kategorien:

1. Standardbibliotheken
2. Installierte Pakete
3. Projekteigene Dateien

Innerhalb jeder Kategorie werden die Importe alphabetisch nach ihrem Namen sortiert. Bei projektinternen Importen erfolgt die Sortierung anhand der üblichen lexikalischen Pfadsortierung.

Auch die einzelnen Bezeichner innerhalb einer Elementimportliste müssen lexikalisch sortiert werden.

Beispielsweise:

```pulsar
import lib.fs.{read, write}
import lib.io.{print, read, write}

import http.{fetch, get, post}
import type http.{Request, Response}
```

Abweichungen von der vorgesehenen Reihenfolge können vom Compiler mit einem Hinweis quittiert werden.

Mehrere Importdeklarationen aus derselben Quelle sind grundsätzlich zulässig, sollten jedoch nach Möglichkeit zusammengefasst werden.

Beispielsweise:

```pulsar
import http.{fetch, get}
import http.{request}
```

Der Compiler gibt für solche Mehrfachimporte einen Hinweis aus und kann eine Zusammenfassung vorschlagen:

```pulsar
import http.{fetch, get, request}
```

Die getrennte Angabe von Typ- und Runtime-Importen bleibt davon ausdrücklich unberührt und kann insbesondere bei umfangreichen Importlisten sinnvoll sein. Der Compiler kann auch hier eine entsprechende Strukturierung empfehlen.

Compiler-Hinweise zur Importstruktur dienen ausschließlich der [Verbesserung von Lesbarkeit, Übersichtlichkeit und Wartbarkeit](../01_Grundlagen/13_Codeformatierung.md). Sie verhindern die Kompilierung nicht.
