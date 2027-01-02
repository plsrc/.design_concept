# 1.10 Ausdrücke und Anweisungen

## 1.10.1 Ausdrücke und Anweisungen

Ausdrücke und Anweisungen sind grundlegende, voneinander zu unterscheidende Bestandteile eines [Programms](../06_Umgebung/04_Programmausführung.md).

Ein **Ausdruck** (expression) ist ein syntaktisches Konstrukt, dessen [Auswertung](../03_Funktionen/01_Auswertung.md) ein Ergebnis liefert. Dieses Ergebnis besitzt einen [Typ](./06_Typensystem.md) und kann – abhängig von der jeweiligen Ausdrucksform – als Wert in einem übergeordneten Ausdruck oder einer anderen Sprachkonstruktion verwendet werden.

Eine **Anweisung** (statement) ist dagegen eine syntaktische Einheit, die einen Verarbeitungsschritt oder eine auszuführende Aktion festlegt. Eine Anweisung bildet für sich genommen keinen Ausdruckswert, der als Bestandteil einer umgebenden Berechnung weiterverwendet wird. Sie kann jedoch Ausdrücke enthalten, deren Auswertung für die Ausführung der Anweisung erforderlich ist.

Die Unterscheidung richtet sich somit nicht danach, ob ein Quelltextstück eine einzelne Zeile einnimmt oder ob es während seiner Ausführung eine Wirkung entfaltet. Entscheidend ist seine syntaktische und semantische Rolle:

- Ein Ausdruck liefert ein Auswertungsergebnis.
- Eine Anweisung legt eine auszuführende Operation oder einen Verarbeitungsschritt fest.
- Ein Ausdruck kann Bestandteil einer Anweisung sein.
- Bestimmte Ausdrücke dürfen in Pulsar eigenständig als Ausdrucksanweisungen verwendet werden. Ihr Ergebnis wird in diesem Fall nicht weiterverwendet.

Pulsar verwendet beide Formen. Neben gewöhnlichen Anweisungen können insbesondere Ausdrücke mit [Seiteneffektpotenzial](#1103-seiteneffektpotenzial) eigenständig ausgeführt werden. Nicht jeder Ausdruck ist deshalb automatisch auch als eigenständige Anweisung zulässig.

## 1.10.2 Ausdrucksformen

Zu den Ausdrucksformen gehören insbesondere:

- [Literale](../02_Datenstrukturen/01_Primitive.md) und spezielle Werte wie `void`, `null` und `undefined`.
- Bezeichner und Zugriffe auf [Variablen](../03_Funktionen/02_Variablen.md), Eigenschaften oder Elemente.
- [Funktions- und Methodenaufrufe](../03_Funktionen/03_Funktionen.md).
- [Operatorausdrücke](./09_Operatoren.md) und Vergleiche.
- Zuweisungs- und Mutationsausdrücke.
- Zusammengesetzte Ausdrücke und Datenstrukturen.
- Wertbildende Sprachkonstruktionen und Ausdrücke, die [Blöcke](./04_Blockmodell.md) enthalten.

Ein Ausdruck kann aus einem einzelnen Bestandteil bestehen oder beliebig viele weitere Ausdrücke enthalten. Seine Auswertung ergibt sich aus der Bedeutung seiner Bestandteile und der jeweiligen Sprachkonstruktion.

Beispiele:

```pulsar
42
"Hallo"
name
calculate( 10, 20 )
a + b * c
value : 42
```

Ausdrücke können beliebig miteinander kombiniert werden. Das Ergebnis eines Teilausdrucks kann beispielsweise als Argument eines Funktionsaufrufs dienen, der seinerseits Bestandteil einer Berechnung und einer Variablendefinition ist.

```pulsar
result : calculate( a + b, c * 2 ) / 5
```

Ein Ausdruck kann außerdem selbst eine wertbildende Blockkonstruktion enthalten. Für die Blockstruktur und die Rückgabe gelten dabei die allgemeinen Regeln aus [Abschnitt 1.4](./04_Blockmodell.md).

## 1.10.3 Anweisungen und Ausdrucksanweisungen

Ein Block enthält Anweisungen. Dazu gehören insbesondere Definitionen, [Kontrollflusskonstruktionen](../04_Kontrollfluss/01_Kontrollfluss.md) und explizite Steuerungsanweisungen wie `return`, `break` und `continue`. Die jeweilige Sprachkonstruktion bestimmt, welche Bestandteile sie enthält und welche Wirkung sie auf die Ausführung hat.

Daneben können bestimmte Ausdrücke unmittelbar als Anweisungen auftreten. In diesem Fall handelt es sich um **Ausdrucksanweisungen** (expression statements): Der Ausdruck wird vollständig ausgewertet, sein Ergebnis wird jedoch nicht als Wert eines übergeordneten Ausdrucks übernommen.

Pulsar schränkt diese Verwendung ein. Ein Ausdruck darf nur dann eigenständig als Ausdrucksanweisung auftreten, wenn er selbst oder mindestens einer seiner Bestandteile [Seiteneffektpotenzial](#1103-seiteneffektpotenzial) besitzt.

Reine Werte, Zugriffe und Berechnungen ohne Seiteneffektpotenzial sind daher keine zulässigen eigenständigen Anweisungen.

Unzulässig sind beispielsweise:

```pulsar
42
"Hallo"
name
a + b
[ 1, 2, 3 ]
{ x : 10 }
```

Zulässig sind dagegen unter anderem:

```pulsar
calculate( 10, 20 )
object.update()
x++
x +: 5
```

Die Zulässigkeit als Ausdrucksanweisung ändert nichts daran, dass die jeweilige Konstruktion ein Ausdruck bleibt. Sie wird lediglich in einem Anweisungskontext verwendet und ihr Ergebnis wird dort verworfen.

### 1.10.3.1 Seiteneffektpotenzial

Seiteneffektpotenzial bezeichnet die Möglichkeit, dass die Auswertung eines Ausdrucks den Zustand des Programms oder seiner Umgebung beeinflusst. Entscheidend ist die grundsätzliche Möglichkeit einer solchen Wirkung, nicht deren tatsächliches Eintreten bei einer konkreten Ausführung.

Insbesondere besitzen folgende Ausdrucksformen Seiteneffektpotenzial:

- Zuweisungen und mutierende Operationen.
- Inkrement- und Dekrementoperationen.
- Funktions- und Methodenaufrufe.
- Weitere Ausdrücke, deren Auswertung eine solche Operation enthalten kann.

Bei Zuweisungen umfasst dies sämtliche einfachen, zusammengesetzten und bedingten Zuweisungsformen.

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

Die bloße Erzeugung temporärer Werte und Datenstrukturen besitzt hingegen kein Seiteneffektpotenzial:

```pulsar
[ 1, 2, 3 ]
{ x : 10 }
a + b
```

### 1.10.3.2 Rekursive Prüfung

Das Seiteneffektpotenzial eines Ausdrucks wird anhand seiner Bestandteile bestimmt. Enthält ein Ausdruck an beliebiger Stelle einen Bestandteil mit Seiteneffektpotenzial, darf der gesamte Ausdruck eigenständig als Anweisung verwendet werden.

Die Prüfung erfolgt rekursiv und unabhängig von der syntaktischen Verschachtelung. Sie berücksichtigt insbesondere Bestandteile innerhalb von [Argumentlisten](../03_Funktionen/04_Argumente.md), zusammengesetzten Datenstrukturen, Operatorausdrücken und eingebetteten wertbildenden Konstruktionen.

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

Im ersten Beispiel befindet sich die mutierende Operation innerhalb mehrerer verschachtelter Konstruktionen. Im zweiten Beispiel reicht der Funktionsaufruf innerhalb des letzten Elements aus, damit der gesamte Ausdruck als Ausdrucksanweisung zulässig ist.

### 1.10.3.3 Potenzielle und tatsächliche Seiteneffekte

Die Zulässigkeit einer Ausdrucksanweisung richtet sich nach dem Seiteneffektpotenzial und nicht danach, ob bei einer konkreten Auswertung tatsächlich eine Zustandsänderung eintritt.

Ein Funktionsaufruf bleibt deshalb auch dann als eigenständige Anweisung zulässig, wenn die aufgerufene Funktion nachweislich keine [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) verursacht. Ebenso ist ein Aufruf zulässig, dessen Ergebnis nicht weiterverwendet wird.

Beispiel:

```pulsar
fn () : void
fn()
```

Der Aufruf ist als eigenständige Anweisung zulässig, obwohl sein Ergebnis verworfen wird. Ob die Funktion tatsächlich eine Zustandsänderung verursacht, ist für diese Zulässigkeit nicht entscheidend.

Ein [Compiler](../07_Ökosystem/01_Compilerarchitektur.md) kann nachweislich wirkungslose Auswertungen optimieren oder entsprechende Hinweise ausgeben. Die statische Zulässigkeit der Ausdrucksanweisung bleibt davon unberührt.

## 1.10.4 Zusammengesetzte Ausdrücke

Zusammengesetzte Ausdrücke bestehen aus mehreren Elementen, die gemeinsam einen übergeordneten Ausdruck bilden. Die einzelnen Elemente werden durch Kommata voneinander getrennt und können jeweils eigenständige Ausdrücke enthalten.

Jedes Element wird entsprechend seiner Position innerhalb der zusammengesetzten Konstruktion ausgewertet. Das Ergebnis jedes Elements geht gemäß der jeweiligen Konstruktion in den übergeordneten Ausdruck ein. Die Elemente sind dabei Bestandteile des zusammengesetzten Ausdrucks und keine eigenständigen Blöcke.

Beispiel:

```pulsar
result : [ 10, 20, calculate( 10, 20 ) ]
```

Die drei Elemente werden getrennt ausgewertet. Die umschließenden eckigen Klammern bilden die zusammengesetzte Datenstruktur; sie eröffnen nicht automatisch eigene Blöcke oder [Scopes](./05_Scope.md).

### 1.10.4.1 Segmentierung zusammengesetzter Ausdrücke

Die Kommata legen die Grenzen der Elemente fest. Diese Trennung hat Vorrang vor der Interpretation einer enthaltenen Schreibweise als Mehrfachzuweisung. Soll eine Mehrfachzuweisung ein einzelnes Element bilden, muss sie entsprechend geklammert werden.

Beispiel:

```pulsar
a : 42
b <int>

x : [ a, b : 42 ]
x : [ ( a, b : 42 ) ]
```

Im ersten Ausdruck bilden `a` und `b : 42` zwei getrennte Elemente. Im zweiten Ausdruck bildet die geklammerte Mehrfachzuweisung ein einzelnes Element.

Mehrzeilige Ausdrucksfortsetzungen verändern die Elementstruktur nicht. Die dafür geltenden Regeln sind in [Abschnitt 1.4.7](./04_Blockmodell.md#147-fortgesetzte-ausdrücke) festgelegt.

## 1.10.5 Auswertung von Ausdrücken

Die Auswertung eines Ausdrucks bestimmt dessen Ergebnis anhand seiner syntaktischen Struktur und der Bedeutung seiner Bestandteile. Dabei gilt grundsätzlich eine Auswertungsreihenfolge von links nach rechts.

Zusammengesetzte und verschachtelte Ausdrücke folgen demselben Prinzip: Ihre Bestandteile werden entsprechend ihrer Position im Quellcode berücksichtigt. Jeder tatsächlich ausgewertete Teilausdruck wird dabei einmal ausgewertet. Ausdrücklich festgelegte Ausnahmen, beispielsweise durch Kurzschlussregeln, bleiben davon unberührt.

Die [Operatorpriorität](./09_Operatoren.md#192-priorität-der-operatoren) bestimmt die Gruppierung der Bestandteile, nicht deren zeitliche Auswertungsreihenfolge. So werden bei `foo() + bar() * baz()` die enthaltenen Aufrufe zunächst entsprechend ihrer Position berücksichtigt, auch wenn die Multiplikation aufgrund ihrer höheren Priorität zuerst mit ihren Operanden gruppiert wird. [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) treten im Zuge der jeweiligen Auswertung auf und sind Bestandteil der allgemeinen Auswertungssemantik.

Beispiel:

```pulsar
a : 10
b : a++ + a++
```

Beide Inkrementoperationen werden jeweils einmal ausgewertet. Das Ergebnis berücksichtigt ihre festgelegte Auswertungsreihenfolge.

Die konkreten Regeln sind im Abschnitt [3.1 Auswertung von Ausdrücken](../03_Funktionen/01_Auswertung.md) beschrieben.

## 1.10.6 Typinferenz

Der Typ eines Ausdrucks ergibt sich aus den möglichen Ergebnissen seiner Auswertung. Die [Typinferenz](./06_Typensystem.md#162-typangaben-und-typinferenz) berücksichtigt dabei sowohl die Ausdrucksform als auch die Typen der enthaltenen Bestandteile.

Bei einfachen Ausdrücken kann der Typ unmittelbar aus dem dargestellten Wert oder der vorhandenen Typinformation abgeleitet werden. Bei zusammengesetzten Ausdrücken ergibt er sich aus den Typen der einzelnen Elemente und deren Verwendung innerhalb der übergeordneten Konstruktion.

Können abhängig von der jeweiligen Konstruktion unterschiedliche Ergebnisse entstehen, müssen sämtliche möglichen Ergebnistypen berücksichtigt werden. Sind diese nicht identisch, werden sie zu einem [Union-Typ](./06_Typensystem.md#165-union-typen) zusammengefasst. Dabei werden gleiche Typen nicht mehrfach berücksichtigt.

Beispiel:

```pulsar
value : condition ? 42 : "Hallo"
```

Der Ausdruck kann abhängig von der Bedingung einen `int`- oder einen `string`-Wert liefern. Sein inferierter Typ ist daher `int|string`.

### 1.10.6.1 Zusammengesetzte Ausdrücke

Dasselbe Prinzip gilt für verschachtelte Ausdrücke. Die möglichen Ergebnistypen eines enthaltenen Ausdrucks fließen in die Typbestimmung des übergeordneten Ausdrucks ein. Dadurch kann sich ein Union-Typ auch über mehrere Verschachtelungsebenen hinweg ergeben.

```pulsar
value : [
  condition ? 42 : "Hallo",
  anotherCondition ? true : 0
]
```

Die möglichen Ergebnistypen der einzelnen Elemente werden entsprechend ihrer jeweiligen Konstruktion berücksichtigt. Die Typbestimmung des zusammengesetzten Ausdrucks baut auf diesen Ergebnissen auf.

Im genannten Beispiel wird für `value` der Typ `arr<int|string|bool>` inferiert.

Die Typinferenz erfolgt grundsätzlich anhand der statisch bestimmbaren Eigenschaften eines Ausdrucks. Die konkreten Regeln zur Ableitung des Typs einzelner Sprachkonstrukte werden in den jeweiligen Abschnitten festgelegt.

### 1.10.6.2 Kontrollflussabhängige Ergebnistypen

Bei wertbildenden Konstruktionen können enthaltene [Kontrollflussstrukturen](../04_Kontrollfluss/01_Kontrollfluss.md) beeinflussen, welche Ergebnisse die Konstruktion hervorbringen kann.

Kann eine wertbildende Konstruktion abhängig vom Kontrollfluss entweder einen Wert eines bestimmten Typs liefern oder ohne einen solchen Wert regulär abgeschlossen werden, muss `void` in den inferierten Typ aufgenommen werden.

Beispiel:

```pulsar
value :
  if condition :
    return 42
```

Der inferierte Typ von `value` umfasst in diesem Fall sowohl `int` als auch `void`, da die Rückgabe abhängig von der Bedingung erfolgen kann oder die Konstruktion ohne Rückgabewert abgeschlossen wird.

Die Typinferenz berücksichtigt somit nicht nur die ausdrücklich angegebenen Rückgabewerte, sondern auch mögliche reguläre Abschlüsse ohne Rückgabewert. Die genaue Bedeutung und das Verhalten der beteiligten Kontrollflussstrukturen werden in Kapitel 4 festgelegt.
