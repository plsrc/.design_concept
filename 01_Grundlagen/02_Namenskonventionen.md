# 1.2 Namenskonventionen

## 1.2.1 Zeichen und Aufbau von Bezeichnern

Gewöhnliche Bezeichner dürfen ausschließlich folgende ASCII-Zeichen enthalten:

- Großbuchstaben `A-Z`
- Kleinbuchstaben `a-z`
- Ziffern `0-9`
- Unterstrich `_`

Ein Bezeichner muss mit einem Buchstaben oder einem Unterstrich beginnen und mindestens einen Buchstaben enthalten.

Ein einzelner Unterstrich am Anfang ist zulässig. Mehrere unmittelbar aufeinanderfolgende Unterstriche am Anfang sind nicht erlaubt. Der alleinstehende Unterstrich `_` ist ebenfalls unzulässig.

Unicode-Zeichen und sonstige Sonderzeichen sind in gewöhnlichen Bezeichnern nicht zulässig.

Für Bezeichner ist keine maximale Länge festgelegt.

## 1.2.2 Groß- und Kleinschreibung

Pulsar unterscheidet bei Bezeichnern zwischen Groß- und Kleinschreibung (case-sensitive).

Bezeichner, die sich ausschließlich durch ihre Groß- und Kleinschreibung unterscheiden, gelten als unterschiedliche Namen.

Beispielsweise sind folgende Bezeichner voneinander verschieden:

```text
test
Test
tEst
teSt
tesT
TEst
TEST
```

## 1.2.3 Reservierte Schlüsselwörter

Schlüsselwörter sind reservierte Namen und dürfen nicht als gewöhnliche Bezeichner verwendet werden.

Ihre Reservierung gilt unabhängig von der Groß- und Kleinschreibung. Beispielsweise sind `if`, `If` und `IF` gleichermaßen reserviert.

Folgende Schlüsselwörter sind reserviert:

```text
abstract, and, as, assert, async, await, break, case,
catch, class, const, continue, def, default, defer,
delete, do, each, elif, else, enum, exit, export, extends,
fail, fall, false, finally, for, global, if, implements,
import, in, is, kill, lazy, match, nand, namespace, new,
nor, not, null, of, or, pause, private, protected, pure,
readonly, resume, return, self, spawn, strict, super,
switch, task, this, throw, true, try, type, undefined,
use, void, while, xor, xnor, yield
```

Die Liste der reservierten Schlüsselwörter kann im Zuge der Sprachentwicklung ergänzt oder angepasst werden.

## 1.2.4 Namensklassen

Pulsar unterscheidet anhand der Schreibweise zwischen zwei Namensklassen für [Variablenbindungen](../03_Funktionen/02_Variablen.md). Die Zuordnung zu einer Namensklasse bestimmt, ob eine Variablenbindung nach ihrer Definition erneut zugewiesen werden kann.

### 1.2.4.1 Konstanten-Namensklasse

Bezeichner, die ausschließlich aus Großbuchstaben, Ziffern und Unterstrichen bestehen, gehören zur Konstanten-Namensklasse. Sie dürfen keinen Kleinbuchstaben enthalten.

Diese Regel gilt auch für Bezeichner mit einem führenden Unterstrich.

Beispiele:

```pulsar
PI : 3.141592653589793
MAX_RETRIES : 5
DEFAULT_TIMEOUT : 30
_INTERNAL_CACHE : []
```

Variablenbindungen dieser Namensklasse sind unveränderlich. Eine erneute Zuweisung nach der Definition ist nicht zulässig.

Die Unveränderlichkeit betrifft ausschließlich die Variablenbindung selbst. Die darüber gebundenen Werte werden dadurch nicht automatisch unveränderlich. Eigenschaften von [Objekten](../02_Datenstrukturen/06_Objekte.md) und Elemente von [Arrays](../02_Datenstrukturen/04_Arrays.md) bleiben grundsätzlich veränderlich.

Diese Schreibweise darf ausdrücklich nur in Verbindung mit Konstanten genutzt werden.

### 1.2.4.2 Gewöhnliche Namensklasse

Bezeichner, die mindestens einen Kleinbuchstaben enthalten, gehören zur gewöhnlichen Namensklasse.

Variablenbindungen dieser Namensklasse sind veränderlich und können nach ihrer Definition erneut zugewiesen werden.

Beispiele:

```pulsar
pi : 3.14
counter : 0
current_user : null

counter : counter + 1
```

Die Namensklasse bestimmt somit unmittelbar die Veränderlichkeit der Variablenbindung. Eine zusätzliche Kennzeichnung durch ein eigenes Schlüsselwort ist dafür nicht erforderlich.

## 1.2.5 Namen nicht-variabler Definitionen

Nicht-variable Definitionen müssen Namen aus der gewöhnlichen Namensklasse verwenden. Ihre Bezeichner müssen daher mindestens einen Kleinbuchstaben enthalten.

Dies betrifft insbesondere:

- [Funktionen](../03_Funktionen/03_Funktionen.md)
- Methoden
- [Namensräume](../05_Erweitert/01_Namensräume.md)
- [Dateimodule](../06_Umgebung/03_Dateimodule.md)
- [Typen](../05_Erweitert/10_Typensystem.md)
- [Klassen](../03_Funktionen/07_OOP.md)
- [Enums](../02_Datenstrukturen/10_Enums.md)

Beispiele:

```pulsar
test () : print( 'Hallo Welt' )
calculate_sum ( a <int>, b <int> ) : a + b
```

Bezeichner aus der Konstanten-Namensklasse sind für diese Definitionen nicht zulässig.

## 1.2.6 Führender Unterstrich

Ein führender Unterstrich sollte zur Kennzeichnung interner oder implementationsspezifischer Bezeichner verwendet werden.

Beispiele:

```text
_internal_value
_calculate_hash
_InternalNamespace
```

Der führende Unterstrich stellt ausschließlich eine Namenskonvention dar. Er begründet keine eigene Sichtbarkeits- oder Zugriffsregel und sollte generell sparsam eingesetzt werden.

## 1.2.7 Schreibkonventionen

Für die Benennung unterschiedlicher Arten von Bezeichnern werden folgende Schreibweisen empfohlen:

**Snake Case**

Namensräume, Variablen und Funktionen sollten in Snake Case geschrieben werden. Einzelne Wörter werden dabei durch Unterstriche getrennt.

Beispiele:

```text
eine_variable
current_user
berechne_summe
load_configuration
```

Camel Case sollte für diese Bezeichner vermieden werden.

**Pascal Case**

Typen, Klassen und Enums sollten in Pascal Case geschrieben werden. Dabei beginnt jedes Wort mit einem Großbuchstaben.

Beispiele:

```text
EinTyp
UserAccount
DatabaseConnection
Gender
```

Ein führender Unterstrich kann auch bei diesen Bezeichnern verwendet werden, um einen internen Namen zu kennzeichnen.

## 1.2.8 Lesbarkeit und Sprache der Bezeichner

Bezeichner sollten aussagekräftig und gut lesbar, gleichzeitig aber möglichst kurz gehalten werden. Übermäßig lange Namen ohne zusätzlichen Informationswert sollten vermieden werden.

Beispielsweise ist:

```text
user_name
```

einem unnötig langen Namen wie:

```text
dies_ist_kein_besonders_guter_name_einer_variable
```

vorzuziehen.

In geeigneten Kontexten sind kurze Bezeichner wie `i`, `j`, `k` oder `x` längeren Namen vorzuziehen. Dies gilt beispielsweise für Schleifenvariablen oder interne Zähler.

Bezeichner sollten nach Möglichkeit in englischer Sprache gewählt werden. Dies gilt gleichermaßen für [Datei- und Verzeichnisnamen](./03_Projektstruktur.md) sowie für Variablen, Funktionen, Namensräume, Typen, Klassen, Enums und Konstanten.

Insbesondere bei veröffentlichtem Code sollte eine einheitliche englische Benennung angestrebt werden, um die internationale Verständlichkeit und Zugänglichkeit zu verbessern.
