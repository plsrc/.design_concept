# 1.10 Ausdrücke und Anweisungen

## 1.10.1 Ausdrücke

Ein Ausdruck ist ein syntaktisches Konstrukt, dessen [Auswertung](../03_Funktionen/01_Auswertung.md) ein Ergebnis liefert. Ausdrücke können einfache Werte darstellen, aus mehreren Bestandteilen zusammengesetzt sein oder selbst weitere Ausdrücke enthalten.

Zu den Ausdrucksformen gehören insbesondere [Literale](../02_Datenstrukturen/01_Primitive.md), Bezeichner, Aufrufe, Zuweisungen, Zugriffe, [Operatorausdrücke](./09_Operatoren.md) und zusammengesetzte Ausdrücke. Auch [Blöcke](./04_Blockmodell.md) können als Bestandteile von Ausdrücken verwendet werden. `void`, `null` und `undefined` sind ebenfalls Ausdrucksformen, die jeweils ein spezielles Ergebnis liefern.

Ein Ausdruck kann eigenständig als Anweisung auftreten oder Bestandteil eines übergeordneten Ausdrucks sein. Seine konkrete Bedeutung ergibt sich aus der jeweiligen Ausdrucksform und den dafür geltenden Regeln.

Beispiele:

```pulsar
42
"Hallo"
name
calculate( 10, 20 )
a + b * c
value : 42
```

Ausdrücke können beliebig miteinander kombiniert werden. So kann beispielsweise ein Funktionsaufruf Bestandteil einer Berechnung sein, deren Ergebnis wiederum einer Variablen zugewiesen wird.

```pulsar
result : calculate( a + b, c * 2 ) / 5
```

## 1.10.2 Ausdrücke als Anweisungen

Nicht jeder Ausdruck darf eigenständig als Anweisung verwendet werden. Voraussetzung dafür ist, dass der Ausdruck selbst oder mindestens einer seiner Bestandteile Seiteneffektpotenzial besitzt.

Diese Regel ermöglicht es, neben Zuweisungen und Aufrufen auch komplexere Ausdrücke als Anweisungen zu verwenden, sofern sie eine potenziell wirksame Operation enthalten. Reine Berechnungen und Zugriffe ohne Seiteneffektpotenzial sind dagegen keine zulässigen eigenständigen Anweisungen.

### 1.10.2.1 Seiteneffektpotenzial

Seiteneffektpotenzial bezeichnet die Möglichkeit, dass die Auswertung eines Ausdrucks den Zustand des [Programms](../06_Umgebung/04_Programmausführung.md) oder seiner Umgebung beeinflusst. Entscheidend ist dabei die grundsätzliche Möglichkeit einer solchen Wirkung, nicht deren tatsächliches Eintreten bei einer konkreten Ausführung.

Insbesondere Zuweisungen, [Inkrement- und Dekrementoperationen](./09_Operatoren.md) sowie [Funktions- und Methodenaufrufe](../03_Funktionen/03_Funktionen.md) besitzen Seiteneffektpotenzial. Bei Zuweisungen umfasst dies sämtliche einfachen, zusammengesetzten und bedingten Zuweisungsformen.

Beispiele für Zuweisungen und mutierende Operationen:

```pulsar
x : 42
x +: 5
x++
--x
```

Auch Funktions- und Methodenaufrufe besitzen grundsätzlich Seiteneffektpotenzial. Das gilt unabhängig davon, ob die aufgerufene Funktion tatsächlich eine Zustandsänderung verursacht oder ausschließlich ein Ergebnis berechnet.

```pulsar
calculate( 10, 20 )
object.update()
```

Die bloße Erzeugung temporärer Werte und Datenstrukturen besitzt hingegen kein Seiteneffektpotenzial.

```pulsar
[ 1, 2, 3 ]
{ x : 10 }
a + b
```

### 1.10.2.2 Rekursive Prüfung

Das Seiteneffektpotenzial eines Ausdrucks wird anhand seiner Bestandteile bestimmt. Enthält ein Ausdruck an beliebiger Stelle einen Bestandteil mit Seiteneffektpotenzial, darf der gesamte Ausdruck eigenständig als Anweisung verwendet werden.

Die Prüfung erfolgt unabhängig von der syntaktischen Verschachtelung und berücksichtigt auch Bestandteile innerhalb zusammengesetzter Ausdrücke und eingebetteter Blöcke.

Beispiele:

```pulsar
[ x ]       -- unzulässig
[ x + 5 ]   -- unzulässig
[ [ 0 ] ]   -- unzulässig

[ x++ ]     -- zulässig
[ fn() ]    -- zulässig
[ x : 42 ]  -- zulässig
```

Auch bei tiefer verschachtelten Ausdrücken genügt ein einzelner Bestandteil mit Seiteneffektpotenzial:

```pulsar
{ x : { y : [ a++ ] } }

[ [ 0 ], [ 3 ], [ fn() ] ]
```

Im ersten Beispiel befindet sich die mutierende Operation innerhalb mehrerer verschachtelter Blöcke. Im zweiten Beispiel reicht der Funktionsaufruf innerhalb des letzten Elements aus, damit der gesamte Ausdruck als Anweisung zulässig ist.

### 1.10.2.3 Potenzielle und tatsächliche Seiteneffekte

Die Zulässigkeit einer Ausdrucksanweisung richtet sich nach dem Seiteneffektpotenzial und nicht danach, ob bei einer konkreten Auswertung tatsächlich eine Zustandsänderung eintritt.

Ein Funktionsaufruf bleibt deshalb auch dann als eigenständige Anweisung zulässig, wenn die aufgerufene Funktion nachweislich keine [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) verursacht. Ebenso ist ein Aufruf zulässig, dessen Ergebnis nicht weiterverwendet wird.

Beispiel:

```pulsar
fn () : void
fn()
```

Der Aufruf ist als eigenständige Anweisung zulässig, obwohl sein Ergebnis verworfen wird. Ob die Funktion tatsächlich eine Zustandsänderung verursacht, ist für diese Zulässigkeit nicht entscheidend.

Ein [Compiler](../07_Ökosystem/01_Compilerarchitektur.md) kann nachweislich wirkungslose Auswertungen optimieren oder entsprechende Hinweise ausgeben.

## 1.10.3 Zusammengesetzte Ausdrücke

Zusammengesetzte Ausdrücke bestehen aus mehreren Elementen, die gemeinsam einen übergeordneten Ausdruck bilden. Die einzelnen Elemente werden durch Kommata voneinander getrennt und können jeweils eigenständige Ausdrücke oder Blöcke enthalten.

Jedes Element eines zusammengesetzten Ausdrucks ist ein Block. Für diese Blöcke gelten die allgemeinen Regeln aus [Abschnitt 1.4](./04_Blockmodell.md). Insbesondere bestimmen diese Regeln, welchen Wert ein Element zum umgebenden Ausdruck beiträgt.

Ein Element kann aus einer einzelnen Anweisung oder aus mehreren Anweisungen bestehen. Dadurch können innerhalb eines zusammengesetzten Ausdrucks auch mehrere Verarbeitungsschritte ausgeführt werden, bevor das jeweilige Element sein Ergebnis liefert.

Beispiel:

```pulsar
result : [ 10, 20, calculate( 10, 20 ) ]
```

Die drei Elemente werden getrennt ausgewertet. Das Ergebnis jedes Elements geht entsprechend der jeweiligen Konstruktion in den zusammengesetzten Ausdruck ein.

Auch ein Block mit mehreren Anweisungen kann ein Element bilden:

```pulsar
result : [
  a : 10
  b : 20
  return a + b
]
```

Das Element führt zunächst beide Zuweisungen aus und liefert anschließend das Ergebnis der Berechnung.

### 1.10.3.1 Segmentierung zusammengesetzter Ausdrücke

Die Kommata legen die Grenzen der Elemente fest. Diese Trennung hat Vorrang vor der Interpretation einer enthaltenen Schreibweise als Mehrfachzuweisung. Soll eine Mehrfachzuweisung ein einzelnes Element bilden, muss sie entsprechend geklammert werden.

Beispiel:

```pulsar
a : 42
b <int>

x : [ a, b : 42 ]
x : [ ( a, b : 42 ) ]
```

Im ersten Ausdruck bilden `a` und `b : 42` zwei getrennte Elemente. Im zweiten Ausdruck bildet die geklammerte Mehrfachzuweisung ein einzelnes Element.

Mehrzeilige Ausdrucksfortsetzungen verändern die Elementstruktur nicht und eröffnen keine zusätzlichen Blockebenen. Die dafür geltenden Regeln sind in [Abschnitt 1.4.7](./04_Blockmodell.md#147-fortgesetzte-ausdrücke) festgelegt.

```pulsar
a : [
  1,
  2,
  calculate( 10, 20 )
]
```

## 1.10.4 Auswertung von Ausdrücken

Die Auswertung eines Ausdrucks bestimmt dessen Ergebnis anhand seiner syntaktischen Struktur und der Bedeutung seiner Bestandteile. Dabei gilt grundsätzlich eine Auswertungsreihenfolge von links nach rechts.

Zusammengesetzte und verschachtelte Ausdrücke folgen demselben Prinzip: Ihre Bestandteile werden entsprechend ihrer Position im Quellcode berücksichtigt. Jeder tatsächlich ausgewertete Teilausdruck wird dabei einmal ausgewertet. Ausdrücklich festgelegte Ausnahmen, beispielsweise durch Kurzschlussregeln, bleiben davon unberührt.

Die [Operatorpriorität](./09_Operatoren.md#192-priorität-der-operatoren) bestimmt die Gruppierung der Bestandteile, nicht deren zeitliche Auswertungsreihenfolge. So werden bei `foo() + bar() * baz()` zunächst die enthaltenen Aufrufe entsprechend ihrer Position berücksichtigt, auch wenn die Multiplikation aufgrund ihrer höheren Priorität zuerst mit ihren Operanden gruppiert wird. Seiteneffekte treten im Zuge der jeweiligen Auswertung auf und sind Bestandteil der allgemeinen Auswertungssemantik.

Beispiel:

```pulsar
a : 10
b : a++ + a++
```

Beide Inkrementoperationen werden jeweils einmal ausgewertet. Das Ergebnis hängt dabei von ihrer Reihenfolge innerhalb des Ausdrucks ab.

Konkrete Regeln sind im Abschnitt [Auswertung von Ausdrücken](../03_Funktionen/01_Auswertung.md) beschrieben.

## 1.10.5 Typinferenz

Der Typ eines Ausdrucks ergibt sich aus den möglichen Ergebnissen seiner Auswertung. Die [Typinferenz](./06_Typensystem.md#162-typangaben-und-typinferenz) berücksichtigt dabei sowohl die Ausdrucksform als auch die Typen der enthaltenen Bestandteile.

Bei einfachen Ausdrücken kann der Typ unmittelbar aus dem dargestellten Wert oder der vorhandenen Typinformation abgeleitet werden. Bei zusammengesetzten Ausdrücken ergibt er sich aus den Typen der einzelnen Elemente und deren Verwendung innerhalb der übergeordneten Konstruktion.

Können abhängig von der jeweiligen Konstruktion unterschiedliche Ergebnisse entstehen, müssen sämtliche möglichen Ergebnistypen berücksichtigt werden. Sind diese nicht identisch, werden sie zu einem [Union-Typ](./06_Typensystem.md#165-union-typen) zusammengefasst. Dabei werden gleiche Typen nicht mehrfach berücksichtigt.

Beispiel:

```pulsar
value : condition ? 42 : "Hallo"
```

Der Ausdruck kann abhängig von der Bedingung einen `int`- oder einen `string`-Wert liefern. Sein inferierter Typ ist daher `int|string`.

vgl. [1.6 Typsystem](./06_Typensystem.md)

### 1.10.5.1 Zusammengesetzte Ausdrücke

Dasselbe Prinzip gilt für verschachtelte Ausdrücke. Die möglichen Ergebnistypen eines enthaltenen Ausdrucks fließen in die Typbestimmung des übergeordneten Ausdrucks ein. Dadurch kann sich ein Union-Typ auch über mehrere Verschachtelungsebenen hinweg ergeben.

```pulsar
value : [
  condition ? 42 : "Hallo",
  anotherCondition ? true : 0
]
```

Die möglichen Ergebnistypen der einzelnen Elemente werden entsprechend ihrer jeweiligen Konstruktion berücksichtigt. Die Typbestimmung des zusammengesetzten Ausdrucks baut auf diesen Ergebnissen auf.

Im genannten Beispiel wird für `value` der Typ `arr<int|string|bool>` inferiert.
