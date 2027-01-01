# 1.12 Kommentare

## 1.12.1 Grundlagen

Kommentare dienen der Dokumentation, Erläuterung und Ergänzung des Quellcodes. Sie sind vollständig optional und können unabhängig voneinander eingesetzt werden. Es besteht keinerlei Verpflichtung, Definitionen, Argumente, Rückgabewerte oder andere Bestandteile vollständig zu dokumentieren.

Kommentare können sowohl freien Text als auch strukturierte Dokumentationsdirektiven enthalten. Die Direktiven ermöglichen eine maschinelle Auswertung, beispielsweise durch IDEs, Dokumentationsgeneratoren oder andere Entwicklungswerkzeuge.

Kommentare sind grundsätzlich nicht Bestandteil der [Programmausführung](../06_Umgebung/04_Programmausführung.md) und beeinflussen weder den Programmablauf noch die [Auswertungsreihenfolge](../03_Funktionen/01_Auswertung.md).

Dokumentationsdirektiven dienen der Ergänzung und Erläuterung des Quellcodes. Informationen, die bereits aus einer Definition hervorgehen, müssen nicht redundant dokumentiert werden. Optionale Angaben, insbesondere [Typinformationen](./06_Typensystem.md), dürfen dennoch ausdrücklich angegeben werden.

## 1.12.2 Kommentarsyntax

Einzeilige Kommentare beginnen mit `--` und erstrecken sich bis zum Ende der jeweiligen Zeile.

```pulsar
-- Dies ist ein Kommentar
a : 42 -- Ein Kommentar hinter einem Ausdruck
```

Ein weiterer Kommentarbeginn innerhalb derselben Zeile hat keine zusätzliche Bedeutung.

Ein Kommentarblock besteht aus einer oder mehreren unmittelbar aufeinanderfolgenden Kommentarzeilen. Eine vollständig leere Zeile beendet den bisherigen Kommentarblock. Ein neuer Kommentarblock beginnt anschließend unabhängig davon.

Leerzeilen zwischen einem Kommentarblock und einer nachfolgenden Definition unterbrechen die Zuordnung nicht. Die Beendigung eines Kommentarblocks und seine Zuordnung zu einer nachfolgenden Definition sind voneinander unabhängig.

```pulsar
-- Addiert zwei Integer
-- @arg a <int> Erster Wert
-- @arg b <int> Zweiter Wert
-- @ret <int> Ergebnis

add ( a <int>, b <int> ) : a + b
```

Ein Kommentarblock wird einer nachfolgenden Definition auf derselben Einrückungsebene zugeordnet. Dabei wird ausschließlich der nächstgelegene vorausgehende Kommentarblock berücksichtigt, sofern zwischen diesem und der Definition lediglich Leerzeilen liegen. Ein dazwischenliegender Quellcode oder ein weiterer Kommentarblock unterbricht die Zuordnung. Ist keine entsprechende Definition vorhanden, handelt es sich um einen gewöhnlichen, eigenständigen Kommentar.

```pulsar
-- Hilfsmethoden

-- Addiert zwei Integer
add ( a <int>, b <int> ) : a + b

-- Multipliziert zwei Integer
mul ( a <int>, b <int> ) : a * b
```

Der Kommentar `Hilfsmethoden` ist eigenständig. Die beiden folgenden Kommentarblöcke dokumentieren jeweils die nachfolgende Funktion.

Die allgemeinen Einrückungsregeln der Sprache gelten auch für Kommentare. Kommentarzeilen können keine Blockebenen eröffnen oder beenden.

### 1.12.2.1 Fortsetzung von Direktiven

Einzeilige Dokumentationsdirektiven können durch eingerückte Folgezeilen fortgesetzt werden. Die Fortsetzung endet mit der nächsten nicht eingerückten Kommentarzeile oder dem Ende des Kommentarblocks.

Die Einrückung einer Fortsetzungszeile wird nach dem Kommentarzeichen `--` berücksichtigt. Die Einrückungstiefe ist nicht festgelegt. Unterschiedliche Einrückungstiefen sind zulässig. Eine inkonsistente Einrückung kann jedoch einen Linter- oder Compiler-Hinweis auslösen.

Die zur Einrückung verwendeten Leerzeichen werden bei der Verarbeitung entfernt. Zeilenumbrüche innerhalb einer Direktivenfortsetzung werden bei der Verarbeitung des Beschreibungstextes als einzelne Leerzeichen behandelt.

```pulsar
-- @arg a <int> Zahl a
-- @arg opts? <Options> Dies ist eine sehr lange
--   Beschreibung für dieses Argument
-- @ret <int> Das Ergebnis
```

Die Fortsetzung gehört weiterhin zur ursprünglichen Direktive. Eine neue Direktive beginnt erst mit einer eigenständigen, nicht eingerückten Kommentarzeile.

Für Direktiven, die ausdrücklich einen mehrzeiligen Inhalt unterstützen, gelten die jeweils dafür festgelegten Regeln. Der allgemeine Fortsetzungsmechanismus für einzeilige Direktiven ersetzt diese Regeln nicht.

## 1.12.3 Dokumentationsdirektiven

Dokumentationsdirektiven beginnen mit `@`, gefolgt von ihrem Namen. Jede Direktive besitzt eine eigene Argumentstruktur. Die Reihenfolge ihrer Bestandteile ist festgelegt.

Optionale Bestandteile werden in der Syntaxbeschreibung durch eckige Klammern gekennzeichnet. Die eckigen Klammern selbst sind nicht Bestandteil der Schreibweise.

Freie Beschreibungstexte können Leerzeichen enthalten und erstrecken sich grundsätzlich bis zum Ende der jeweiligen Kommentarzeile, sofern eine Direktive nicht ausdrücklich mehrzeiligen Inhalt unterstützt. Bei einzeiligen Direktiven können eingerückte Folgezeilen gemäß [Abschnitt 1.12.2.1](#11221-fortsetzung-von-direktiven) an den Beschreibungstext angehängt werden.

### 1.12.3.1 Metadaten und Referenzen

**`@author`**

```pulsar
-- @author name
```

Gibt den Autor einer Definition oder eines Dokumentationsbereichs an.

**`@version`**

```pulsar
-- @version version
```

Gibt die Version einer Definition oder eines Dokumentationsbereichs an. Unterstützt wird die durch Semver definierte Schreibweise.

**`@since`**

```pulsar
-- @since version
```

Gibt an, ab welcher Version eine Definition oder Funktion verfügbar ist. Das Versionsformat entspricht `@version` bzw. der Semver-Schreibweise.

Ein Dokumentationsbereich ist ein eigenständiger Kommentarblock, der keiner nachfolgenden Definition zugeordnet wird. Metadaten können sich somit entweder auf eine konkrete Definition oder auf einen solchen Dokumentationsbereich beziehen.

**`@see`**

```pulsar
-- @see reference
```

Verweist auf eine andere Definition, Ressource oder Dokumentationsstelle. Die Direktive kann mehrfach innerhalb eines Kommentarblocks verwendet werden.

Referenzen auf Definitionen können direkt über deren Namen angegeben werden. Verschachtelte Member werden über die reguläre Membernotation mit `.` referenziert.

Beispiele:

```pulsar
-- @see #User
-- @see #User.name
-- @see lib.io
-- @see lib.math#Vector.normalize
-- @see http#Client.request
-- @see mypackage#Module.function
-- @see ./core/user
-- @see ./core/user#User
-- @see ./core/user#User.name
```

Es gelten folgende Konventionen:

- **Lokale Definitionen:** Direkte Namensreferenz mit vorangestelltem `#`, beispielsweise `#User.name`. Die Referenz bezieht sich auf eine Definition innerhalb derselben Quelldatei.
- **Projektdateien:** Relative Pfade, die mit `.` beginnen. Die Pfade werden relativ zur Quelldatei aufgelöst, in der die Direktive steht.
- **Standardbibliotheken:** Präfix `lib.`.
- **Installierte Pakete:** Der jeweilige Paketname.

Ein optionaler `#`-Anker bezeichnet eine bestimmte Definition innerhalb des referenzierten Moduls oder einer Quelldatei. Member innerhalb des Referenzziels können anschließend über `.` angegeben werden.

Die Referenzsyntax gilt einheitlich für lokale Definitionen, [Projektdateien](./03_Struktur.md), [Standardbibliotheken](../07_Ökosystem/03_Standardbibliotheken.md) und [installierte Pakete](../07_Ökosystem/05_Paketverwaltung.md).

**`@link`**

```pulsar
-- @link url
```

Verweist auf eine externe Ressource, beispielsweise eine URL. Die Direktive kann mehrfach verwendet werden.

**`@copyright`**

```pulsar
-- @copyright information
```

Gibt Copyright-Informationen an.

**`@license`**

```pulsar
-- @license license
```

Gibt die verwendete Lizenz an.

### 1.12.3.2 Generische Definitionen

**`@generic`**

```pulsar
-- @generic name [<type>] [description]
```

Dokumentiert einen generischen Parameter einer Definition.

Die Bestandteile sind:

- `name`: Name des generischen Parameters.
- `<type>`: optionale Typangabe beziehungsweise Einschränkung.
- `description`: optionale Beschreibung.

Beispiel:

```pulsar
-- Eine Funktion zur Addition von Integern und Floats
-- @generic T <int|float> Typ der Argumente und der Rückgabe
add <T extends int|float> ( a <T>, b <T> ) <T> : a + b
```

Die Typangabe darf gegenüber der tatsächlichen [Constraint-Deklaration](../03_Funktionen/06_Generics.md) verkürzt wiedergegeben werden. Sie darf die tatsächlichen Einschränkungen jedoch weder erweitern noch ihnen widersprechen. Die dokumentierten Typen müssen mit den tatsächlichen Einschränkungen übereinstimmen. Eine entsprechende Konsistenzprüfung kann beispielsweise durch einen Linter erfolgen.

Die Direktive kann für unterschiedliche generische Parameter jeweils einmal verwendet werden.

### 1.12.3.3 Argumente und Eigenschaften

**`@arg`**

```pulsar
-- @arg name [<type>] [default] [description]
```

Dokumentiert ein [Funktionsargument](../03_Funktionen/04_Argumente.md) oder einen Bestandteil eines Arguments.

Die Bestandteile sind:

- `name`: Name beziehungsweise Pfad des Arguments.
- `<type>`: optionale Typangabe.
- `default`: optionaler Standardwert in der Schreibweise `[=value]`.
- `description`: optionale Beschreibung.

Beispiel:

```pulsar
-- @arg user <User> Der Benutzer
-- @arg user.name <string> Vollständiger Name
-- @arg user.age <int> Alter
createUser ( user <User> ) : ...
```

Die Pfadangabe unterstützt verschachtelte Properties, Array- und Tupelindizes sowie beliebige Kombinationen daraus.

Beispiele:

```pulsar
-- @arg lines[0] <int> Die erste Zeile
-- @arg lines[3].name <string> Namensfeld der vierten Zeile

-- @arg users <arr<User>> Ein Array von Users
-- @arg users[] Ein einzelner User
-- @arg users[].name Der Name eines Users
-- @arg users[0].name Der Name des ersten Users

-- @arg users[].addresses[] <Address> Eine Adresse eines beliebigen Users
-- @arg users[].addresses[].city <string> Stadt der Adresse
```

Ein leerer Index `[]` bezeichnet ein beliebiges Element einer Sammlung. Ein numerischer Index bezeichnet ein konkretes Element.

Auch optionale Argumente und Properties können über die Pfadnotation dokumentiert werden:

```pulsar
-- @arg a? <int> [=5] Anzahl der Loops
```

### 1.12.3.4 Rückgabewerte

**`@ret`**

```pulsar
-- @ret [<type>] [description]
```

Dokumentiert den Rückgabewert einer Definition. Die Typangabe und Beschreibung sind optional.

Auch einzelne Bestandteile des Rückgabewerts können über Pfade dokumentiert werden. Hierfür wird ein relativer Pfad mit einem führenden Punkt verwendet.

```pulsar
-- @ret <User> Der erstellte Benutzer
-- @ret .id <int> Eindeutige Benutzer-ID
-- @ret .name <string> Vollständiger Name
createUser ( ... ) <User> : ...
```

Verschachtelte Properties und Indizes sind ebenfalls möglich.

### 1.12.3.5 Fehler

**`@throws`**

```pulsar
-- @throws [<type>] [description]
```

Dokumentiert Fehler und Ausnahmen, die bei der Ausführung einer Definition auftreten können.

Die Typangabe ist optional. Mehrere Einträge sind zulässig, beispielsweise für unterschiedliche Fehlertypen oder Fehlerursachen. Die konkreten Fehlerarten und ihre Behandlung richten sich nach den Regeln zur Fehlerbehandlung in [Abschnitt 4.6](../04_Kontrollfluss/06_Exceptions.md).

```pulsar
-- @throws <RangeError> Der Wert liegt außerhalb des gültigen Bereichs.
-- @throws <TypeError> Der übergebene Wert hat einen ungültigen Typ.
-- @throws Bei ungültigem Zustand der Verbindung.
```

### 1.12.3.6 Beispiele

**`@example`**

```pulsar
-- @example
-- add ( 2, 3 )
-- >> 5
```

Kennzeichnet ein Beispiel. Der Inhalt beginnt zwingend in der nächsten Kommentarzeile. Text direkt hinter `@example` ist unzulässig.

Der Inhalt erstreckt sich bis zur nächsten Direktive oder bis zum Ende des Kommentarblocks.

Mehrere Beispiele innerhalb eines Kommentarblocks sind zulässig.

### 1.12.3.7 Hinweise und zusätzliche Informationen

Die folgenden Direktiven unterstützen sowohl eine Beschreibung direkt hinter dem Direktivnamen als auch einen mehrzeiligen Beschreibungstext.

**`@todo`**

```pulsar
-- @todo description
```

oder:

```pulsar
-- @todo
-- Noch ausstehende Implementierung
-- Weitere notwendige Änderungen
```

Kennzeichnet noch ausstehende Arbeiten.

**`@note`**

```pulsar
-- @note description
```

oder:

```pulsar
-- @note
-- Zusätzlicher Hinweis
-- Weitere Erläuterungen
```

Kennzeichnet ergänzende Informationen.

**`@warn`**

```pulsar
-- @warn description
```

oder:

```pulsar
-- @warn
-- Besondere Vorsicht bei dieser Verwendung
```

Kennzeichnet Warnungen und potenzielle Probleme.

**`@deprecated`**

```pulsar
-- @deprecated [description]
```

oder:

```pulsar
-- @deprecated
-- Diese Funktion ist veraltet.
-- Stattdessen sollte die neue Implementierung verwendet werden.
```

Kennzeichnet eine veraltete Definition oder Funktion. Eine zusätzliche Beschreibung ist optional.

## 1.12.4 Pfadnotation

Die Direktiven `@arg` und `@ret` unterstützen eine einheitliche Pfadnotation. Damit können nicht nur vollständige Argumente und Rückgabewerte, sondern auch einzelne Bestandteile davon dokumentiert werden.

Ein Pfad kann beliebig viele Property-Zugriffe und Indizes kombinieren.

```pulsar
-- @arg users <arr<User>> Benutzer
-- @arg users[] Einzelner Benutzer
-- @arg users[].name Name eines beliebigen Benutzers
-- @arg users[0].name Name des ersten Benutzers
```

Die Pfadnotation orientiert sich an der regulären Zugriffssyntax von Pulsar. Die vollständigen Regeln für Memberzugriffe und Indexierung werden in [Abschnitt 2.11](../02_Datenstrukturen/11_Indexierung.md) festgelegt.

Jede Kombination aus Pfad und Typ darf innerhalb eines Kommentarblocks nur einmal vorkommen. Unterschiedliche Typvarianten desselben Pfades können hingegen separat dokumentiert werden.

```pulsar
-- @arg a <int> Ganzzahliger Wert
-- @arg a <float> Gleitkommazahl
test ( a <int|float> ) : ...
```

Alternativ können mehrere Typen gemeinsam angegeben werden:

```pulsar
-- @arg a <int|float> Zahl
test ( a <int|float> ) : ...
```

Eine Dokumentation ohne Typangabe ist ebenfalls zulässig:

```pulsar
-- @arg a Beschreibung des Arguments
```

## 1.12.5 Mehrfachverwendung und optionale Angaben

Die Direktiven unterscheiden sich hinsichtlich ihrer Wiederholbarkeit.

Mehrfach verwendbar sind insbesondere `@see`, `@link`, `@throws`, `@example`, `@todo`, `@note` und `@warn` sowie:

- `@arg` und `@ret` für unterschiedliche Argumente, Pfade oder Typvarianten
- `@generic` für unterschiedliche generische Parameter

`@arg` und `@ret` dürfen unterschiedliche Bestandteile desselben Arguments beziehungsweise Rückgabewerts dokumentieren. Auch mehrere Typvarianten desselben Pfades sind möglich, sofern jede Pfad-Typ-Kombination eindeutig bleibt.

Metadaten wie `@author`, `@version`, `@since`, `@copyright` und `@license` sind grundsätzlich einmal pro Kommentarblock vorgesehen. `@deprecated` ist ebenfalls einmal pro Definition vorgesehen.

Die Dokumentation muss nicht bzw. nicht vollständig sein. Es ist beispielsweise zulässig, nur ein einzelnes Argument, eine bestimmte Property oder einen Teil des Rückgabewerts zu beschreiben. Fehlende Dokumentation ist kein Fehler.

## 1.12.6 Umgang mit ungültigen und unbekannten Direktiven

Unbekannte oder syntaktisch ungültige Dokumentationsdirektiven erzeugen eine Warnung. Sie stellen keinen Fehler des Programmquellcodes dar und verhindern dessen Kompilierung nicht.

Unbekannte Direktiven können von Werkzeugen, die ausschließlich die offizielle Sprachreferenz unterstützen, nicht ausgewertet werden.

Die genaue Behandlung und Darstellung solcher Warnungen bleibt den jeweiligen Entwicklungswerkzeugen überlassen.
