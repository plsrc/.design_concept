# 1.9 Operatoren

Operatoren dienen zur Verknüpfung, Verarbeitung und Veränderung von Werten. Sie ermöglichen arithmetische Berechnungen, logische und bitweise Operationen, Vergleiche sowie Zuweisungen.

Pulsar verwendet sowohl ein- als auch mehrstellige Operatoren. Ihre Priorität, Assoziativität und Auswertungsreihenfolge sind fest definiert.

## 1.9.1 Übersicht der Operatoren

Die folgende Übersicht listet alle in Pulsar unterstützten Operatoren.

### 1.9.1.1 Arithmetische Operatoren

Arithmetische Operatoren führen mathematische Berechnungen durch.

| Operator | Beschreibung |
|:-:|---|
| `+` | Addition |
| `-` | Subtraktion |
| `*` | Multiplikation |
| `/` | Division |
| `%` | Modulo beziehungsweise Rest einer Division |
| `**` | Potenzierung |

### 1.9.1.2 Unäres Plus und Minus

Das unäre Plus und Minus sind eigenständige Präfixoperatoren.

| Operator | Beschreibung |
|:-:|---|
| `+a` | Übernimmt den Wert des Operanden mit positivem Vorzeichen |
| `-a` | Kehrt das Vorzeichen des Operanden um |

Vorzeichen sind keine Bestandteile numerischer Literale, sondern werden durch die entsprechenden unären Operatoren gebildet.

### 1.9.1.3 Inkrement- und Dekrementoperatoren

Die Operatoren verändern den Wert ihres Operanden um eins.

| Typ | Operator | Beschreibung |
|---|:-:|---|
| Post-Inkrement | `a++` | Erhöht den Wert von `a` um eins und liefert den vorherigen Wert von `a`. |
| Post-Dekrement | `a--` | Verringert den Wert von `a` um eins und liefert den vorherigen Wert von `a`. |
| Prä-Inkrement | `++a` | Erhöht den Wert von `a` um eins und liefert den neuen Wert von `a`. |
| Prä-Dekrement | `--a` | Verringert den Wert von `a` um eins und liefert den neuen Wert von `a`. |

Präfix- und Postfixvarianten folgen der klassischen Semantik.

### 1.9.1.4 Bitweise Operatoren

Bitweise Operatoren arbeiten auf der binären Darstellung ihrer Operanden.

| Operator | Beschreibung |
|:-:|---|
| `&` | Bitweises AND |
| `\|` | Bitweises OR |
| `^` | Bitweises XOR |
| `~` | Bitweise Negation |
| `<<` | Linksverschiebung |
| `>>` | Rechtsverschiebung |

### 1.9.1.5 Logische Operatoren

Logische Operatoren verknüpfen oder negieren Wahrheitswerte.

| Operator | Beschreibung |
|:-:|---|
| `not`, `!` | Logische Negation |
| `and` | Logisches AND |
| `or` | Logisches OR |
| `nand` | Negiertes AND |
| `nor` | Negiertes OR |
| `xor` | Exklusives OR |
| `xnor` | Negiertes exklusives OR |

`!` ist eine alternative, kompaktere Schreibweise für `not`. Beide Schreibweisen sind semantisch gleichwertig und ausschließlich als Präfixoperatoren zulässig.

`nand` und `nor` sind eigenständige binäre Operatoren. Ihre semantischen Äquivalenzen lauten:

```pulsar
a nand b
```

entspricht:

```pulsar
not ( a and b )
```

Entsprechend:

```pulsar
a nor b
```

entspricht:

```pulsar
not ( a or b )
```

### 1.9.1.6 Vergleichsoperatoren

Vergleichsoperatoren prüfen die Beziehung zwischen zwei Werten.

| Operator | Beschreibung |
|:-:|---|
| `<` | kleiner als |
| `<=` | kleiner oder gleich |
| `>` | größer als |
| `>=` | größer oder gleich |
| `=` | einfache Gleichheit |
| `!=` | einfache Ungleichheit |
| `===` | strikte Gleichheit |
| `!==` | strikte Ungleichheit |
| `<=>` | Drei-Wege-Vergleich (Spaceship-Operator) |

Der Drei-Wege-Vergleich liefert ein Ergebnis, das die Reihenfolge der beiden Operanden zueinander beschreibt: `-1`, wenn der linke Operand kleiner ist, `0`, wenn beide Operanden gleich sind, und `1`, wenn der linke Operand größer ist.

Vergleichsoperatoren können beliebig miteinander verkettet werden. Für solche Vergleichsketten gelten die besonderen Regeln aus [Abschnitt 1.9.6](#196-vergleichsverkettung-und-einmalige-auswertung).

### 1.9.1.7 Zugehörigkeits- und Typprüfungsoperatoren

| Operator | Beschreibung |
|:-:|---|
| `in` | Prüft, ob ein Wert in einer Sammlung oder einem Bereich enthalten ist. |
| `not in` | Prüft, ob ein Wert nicht enthalten ist. |
| `is` | Prüft, ob ein Wert einem bestimmten Typ entspricht. |
| `is not` | Prüft, ob ein Wert nicht einem bestimmten Typ entspricht. |

`not in` und `is not` sind festgelegte zusammengesetzte Schreibweisen. Die Reihenfolge ihrer Bestandteile ist verbindlich.

Die Typprüfungen mit `is` und `is not` unterstützen die Eingrenzung möglicher Typen innerhalb entsprechender Kontexte, siehe [Type Narrowing](./06_Typensystem.md).

### 1.9.1.8 Bereichsoperator

Der Bereichsoperator bildet einen Wertebereich zwischen zwei Grenzen.

```pulsar
4..8
```

Bereiche können beispielsweise zusammen mit `in` und `not in` verwendet werden:

```pulsar
if x in 4..8 : ...
if y not in 0..10 : ...
```

Die genaue Semantik eines Bereichs, insbesondere die Behandlung seiner Grenzen, richtet sich nach der Definition des jeweiligen Bereichstyps.

### 1.9.1.9 Fallback-Operatoren

Beide Operatoren stellen einen alternativen Wert bereit, wenn der linke Operand eine bestimmte Bedingung erfüllt.

| Operator | Beschreibung |
|:-:|---|
| `??` | Nullish Coalescing Operator |
| `\|\|` | Logischer Fallback |

Der Nullish Coalescing Operator `??` verwendet den rechten Operanden, wenn der linke Operand `undefined` oder `void` ist.

Das logische Fallback `||` verwendet den rechten Operanden, wenn der linke Operand falsy ist.

`null` löst bei `??` ausdrücklich keinen Fallback aus. Die [Truthy- und Falsy-Eigenschaften](../03_Funktionen/01_Auswertung.md) richten sich nach den Auswertungsregeln für Ausdrücke.

### 1.9.1.10 Ternärer Operator

Der ternäre Operator wählt abhängig vom Ergebnis einer Bedingung zwischen zwei alternativen Werten.

```text
condition ? value_if_true : value_if_false
```

Zunächst wird die Bedingung ausgewertet. Anschließend wird ausschließlich der entsprechende Zweig ausgewertet.

Die beiden Zweige bilden jeweils einen eigenen Block und Scope. Details dazu stehen in [Abschnitt 4.3](../04_Kontrollfluss/03_Bedingungen.md).

### 1.9.1.11 Zuweisungsoperatoren

Zuweisungsoperatoren weisen einem Ziel einen Wert zu oder verändern dessen bisherigen Wert.

#### 1.9.1.11.1 Einfache Zuweisung

Die einfache Zuweisung weist dem linken Operanden das Ergebnis des rechten Blocks zu.

```pulsar
x : 42
```

Der Doppelpunkt leitet dabei einen Block ein. Die allgemeine Blocksemantik ist in [Abschnitt 1.4](./04_Blöcke_und_Zeilen.md) definiert.

#### 1.9.1.11.2 Zusammengesetzte Zuweisungen

```text
+:  -:  *:  /:  %:  **:
&:  |:  ^:  <<:  >>:
```

Zusammengesetzte Zuweisungen verbinden eine Operation mit der anschließenden Zuweisung ihres Ergebnisses.

Beispielsweise entspricht:

```pulsar
x +: 5
```

semantisch:

```pulsar
x : x + 5
```

Die Schreibweisen stehen jeweils für die entsprechende arithmetische oder bitweise Operation mit anschließender Zuweisung.

Das Zuweisungsziel wird dabei nur einmal ausgewertet. Dies gilt auch dann, wenn der Ausdruck des Ziels [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) besitzt.

#### 1.9.1.11.3 Bedingte Zuweisungen

```text
?:  !:
```

Bedingte Zuweisungen führen eine Zuweisung abhängig von einer Bedingung aus:

- `?:` – weist nur dann einen Wert zu, wenn der bisherige Wert der linken Seite `undefined` oder `void` ist.
- `!:` – weist nur dann einen Wert zu, wenn der rechte Operand definiert ist.

Bei `!:` gelten `undefined` und `void` als nicht definiert. `null` ist davon ausdrücklich ausgenommen.

#### 1.9.1.11.4 Bedingte zusammengesetzte Zuweisungen

```text
+::  -::  *::  /::  %::  **::
&::  |::  ^::  <<::  >>::
```

Bedingte zusammengesetzte Zuweisungen verbinden die bedingte Zuweisung mit einer arithmetischen oder bitweisen Operation.

Sie sind Kurzschreibweisen für eine bedingte Zuweisung mit anschließender Operation.

Beispielsweise:

```pulsar
x +:: a
```

entspricht semantisch:

```pulsar
if x :
  x +: a
else :
  x : a
```

Die Bedingung entscheidet, ob die Operation mit dem bisherigen Wert ausgeführt oder der rechte Operand direkt zugewiesen wird.

Das Zuweisungsziel wird nur einmal ausgewertet. Der bisherige Wert wird für die Bedingungsprüfung und gegebenenfalls für die anschließende Operation verwendet. Der rechte Operand wird nur im tatsächlich ausgeführten Zweig ausgewertet.

Jeder Operator, dessen Schreibweise mit `:` oder `::` endet, leitet genau einen Block ein. Die allgemeine Blocksemantik richtet sich nach [Abschnitt 1.4](./04_Blöcke_und_Zeilen.md).

## 1.9.2 Priorität der Operatoren

Die Operatoren besitzen eine festgelegte Priorität. Operatoren mit höherer Priorität werden stärker an ihre Operanden gebunden als Operatoren mit niedrigerer Priorität.

Die folgende Tabelle definiert die vollständige Rangfolge. Priorität `20` ist die höchste, Priorität `0` die niedrigste.

| Priorität | Operatoren | Kategorie |
|---:|---|---|
| 20 | `a++`, `a--` | Postfix-Inkrement und -Dekrement |
| 19 | `**` | Potenzierung |
| 18 | `+a`, `-a` | Unäres Plus und Minus |
| 17 | `++a`, `--a`, `~a` | Präfix-Inkrement, -Dekrement und bitweise Negation |
| 16 | `*`, `/`, `%` | Multiplikation, Division und Modulo |
| 15 | `+`, `-` | Addition und Subtraktion |
| 14 | `<<`, `>>` | Bitweise Verschiebung |
| 13 | `..` | Bereichsbildung |
| 12 | `<`, `<=`, `>`, `>=`, `in`, `not in`, `is`, `is not`, `<=>` | Relationale und typbezogene Vergleiche |
| 11 | `=`, `!=`, `===`, `!==` | Gleichheitsvergleiche |
| 10 | `&` | Bitweises AND |
| 9 | `^` | Bitweises XOR |
| 8 | `\|` | Bitweises OR |
| 7 | `!`, `not` | Logische Negation |
| 6 | `and`, `nand` | Logisches AND |
| 5 | `xor`, `xnor` | Logisches XOR und XNOR |
| 4 | `or`, `nor` | Logisches OR |
| 3 | `??` | Nullish Fallback |
| 2 | `\|\|` | Logischer Fallback |
| 1 | `condition ? value_if_true : value_if_false` | Ternärer Operator |
| 0 | `:`, `?:`, `!:`, `+:`, `-:`, `*:`, `/:`, `%:`, `**:`, `&:`, `\|:`, `^:`, `<<:`, `>>:`, `+::`, `-::`, `*::`, `/::`, `%::`, `**::`, `&::`, `\|::`, `^::`, `<<::`, `>>::` | Zuweisungen |

Die Priorität bestimmt die Gruppierung eines Ausdrucks. Sie legt nicht fest, in welcher Reihenfolge dessen Operanden ausgewertet werden.

Für zusammenhängende Vergleichsketten gelten die besonderen Gruppierungsregeln aus [Abschnitt 1.9.6](#196-vergleichsverkettung-und-einmalige-auswertung). Sie haben Vorrang vor einer isolierten Anwendung der Prioritätsstufen auf einzelne Vergleichsoperatoren innerhalb einer solchen Kette.

## 1.9.3 Assoziativität

Die Operatoren verwenden grundsätzlich die klassische Assoziativität. Arithmetische Operatoren gleicher Priorität sowie andere binäre Operatoren werden linksassoziativ gruppiert. Potenzierung und Zuweisungsoperatoren sind rechtsassoziativ.

Präfixoperatoren werden entsprechend ihrer Verschachtelung von rechts nach links gruppiert. Postfixoperatoren werden entsprechend ihrer Verschachtelung von links nach rechts gruppiert.

Die Gruppierung legt nicht die tatsächliche Auswertungsreihenfolge fest. Diese richtet sich nach [Abschnitt 1.9.4](#194-auswertungsreihenfolge) und den jeweiligen Sonderregeln.

Verkettete Vergleichsoperatoren bilden eine Ausnahme. Sie werden als zusammenhängende Vergleichskette behandelt und nicht entsprechend einer gewöhnlichen binären Assoziativität gruppiert.

## 1.9.4 Auswertungsreihenfolge

Operanden werden grundsätzlich von links nach rechts ausgewertet.

Bei binären Operatoren wird somit zuerst der linke und anschließend der rechte Operand ausgewertet.

Die durch Priorität und Klammerung festgelegte Gruppierung bleibt davon unberührt. Die Auswertungsreihenfolge bestimmt lediglich, wann die einzelnen Operanden ausgewertet werden.

Operatoren mit bedingter oder kurzschließender Auswertung folgen den dafür festgelegten Sonderregeln.

vgl. [3.1 Auswertung von Ausdrücken](../03_Funktionen/01_Auswertung.md)

## 1.9.5 Kurzschluss- und bedingte Auswertung

Einige Operatoren werten ihre Operanden nicht grundsätzlich vollständig aus. Die Auswertung weiterer Operanden hängt vom Ergebnis bereits ausgewerteter Operanden ab.

### 1.9.5.1 Logische Operatoren

Die Operatoren `and`, `or`, `nand` und `nor` verwenden bei skalaren Operanden Kurzschlussauswertung.

| Operator | Kurzschlussbedingung |
|:-:|---|
| `and` | Ist der linke Operand `false`, wird der rechte Operand nicht ausgewertet. |
| `or` | Ist der linke Operand `true`, wird der rechte Operand nicht ausgewertet. |
| `nand` | Ist der linke Operand `false`, wird der rechte Operand nicht ausgewertet. |
| `nor` | Ist der linke Operand `true`, wird der rechte Operand nicht ausgewertet. |

Bei `xor` und `xnor` werden grundsätzlich beide Operanden ausgewertet, da beide Werte für die Bestimmung des Ergebnisses erforderlich sind.

Die bitweisen Operatoren werten ebenfalls beide Operanden aus.

Bei Tensoroperationen gelten die besonderen Regeln aus [Abschnitt 1.9.8](). Die Kurzschlussauswertung erfolgt dort nicht elementweise.

### 1.9.5.2 Fallback-Operatoren

Der rechte Operand des Nullish Coalescing `??` wird nur ausgewertet, wenn der linke Operand `undefined` oder `void` ist.

Der rechte Operand des logischen Fallbacks `||` wird nur ausgewertet, wenn der linke Operand falsy ist.

### 1.9.5.3 Ternärer Operator

Beim ternären Operator wird zunächst die Bedingung ausgewertet. Anschließend wird ausschließlich der ausgewählte Zweig ausgewertet. Der jeweils andere Zweig bleibt unausgewertet.

vgl. [4.2 Bedingungen](../04_Kontrollfluss/02_Bedingungen.md)

### 1.9.5.4 Vergleichsverkettung

Verkettete Vergleiche werden von links nach rechts ausgewertet. Sobald ein Teilvergleich `false` ergibt, wird die weitere Auswertung abgebrochen.

Zwischenoperanden werden dabei nur einmal ausgewertet.

## 1.9.6 Vergleichsverkettung und einmalige Auswertung

Vergleichsoperatoren können beliebig miteinander verkettet werden. Eine zusammenhängende Vergleichskette wird als eine logische Einheit ausgewertet.

```pulsar
5 <= a < 10
```

Eine solche Vergleichskette entspricht logisch:

```pulsar
5 <= a and a < 10
```

Der Zwischenoperand `a` wird dabei nur einmal ausgewertet.

Auch unterschiedliche Vergleichsoperatoren können innerhalb derselben Kette kombiniert werden:

```pulsar
a < b <= c != d
```

Die Vergleichsoperatoren einer zusammenhängenden Kette werden unabhängig von ihren jeweiligen Prioritätsstufen in der geschriebenen Reihenfolge miteinander verknüpft. Die Prioritätsunterschiede zwischen relationalen und Gleichheitsoperatoren führen innerhalb einer solchen Kette nicht zu einer Aufteilung in getrennte Ausdrücke.

Die Auswertung erfolgt von links nach rechts. Jeder Operand wird höchstens einmal ausgewertet. Sobald ein Teilvergleich `false` ergibt, wird die restliche Kette nicht weiter ausgewertet.

Allgemein gilt für die Operatorauswertung, dass Operanden nicht unbeabsichtigt mehrfach ausgewertet werden dürfen. Insbesondere bei zusammengesetzten und bedingten Zuweisungen muss sichergestellt sein, dass ein Operand mit möglichen Seiteneffekten nicht durch die Operatorimplementierung mehrfach ausgewertet wird.

Weitere Muster und die Möglichkeit zur Verknüpfung unterschiedlicher Operatoren zum Musterabgleich oder der Gleichheitsprüfung finden sich im Abschnitt [1.11 Muster](./11_Muster.md).

## 1.9.7 Seiteneffekte

Die meisten Operatoren führen ausschließlich Wertberechnungen durch und verändern selbst keinen Zustand.

Seiteneffekte entstehen insbesondere bei:

- Prä- und Post-Inkrement sowie Dekrement.
- Einfachen und zusammengesetzten Zuweisungen.
- Bedingten und bedingten zusammengesetzten Zuweisungen.

Prä- und Post-Inkrement sowie Dekrement verändern den Wert ihres Operanden. Ihr unterschiedliches Rückgabeverhalten ist in [Abschnitt 1.9.1](#1913-inkrement--und-dekrementoperatoren) beschrieben.

Zuweisungsoperatoren verändern den Zustand ihres Ziels. Die bedingten Zuweisungsoperatoren führen diese Veränderung nur aus, wenn ihre jeweilige Bedingung erfüllt ist.

Das Ziel einer Zuweisung wird nur einmal ausgewertet. Auch die Auswertung weiterer Operanden richtet sich nach den jeweiligen Regeln zur bedingten und kurzschließenden Auswertung.

vgl. [3.1 Auswertung von Ausdrücken](../03_Funktionen/01_Auswertung.md) und [5.6 Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md)

## 1.9.8 Operationen zwischen Skalaren und Tensoren

Pulsar unterstützt grundsätzlich Operationen zwischen Skalaren und [Tensoren](../02_Datenstrukturen/07_Tensoren.md) in allen Kombinationen:

- Skalar mit Skalar
- Skalar mit Tensor
- Tensor mit Skalar
- Tensor mit Tensor

Vektoren, Matrizen und höherdimensionale Tensoren basieren auf einer gemeinsamen grundlegenden Datenstruktur. Die Anzahl der Dimensionen ist nicht auf zwei beschränkt.

### 1.9.8.1 Elementweise Operatoranwendung

Reguläre Operatoren werden bei Tensoren grundsätzlich elementweise angewendet.

Das gilt sowohl für die Kombination eines Tensors mit einem Skalar als auch für die Kombination zweier kompatibler Tensoren.

Beispiele:

```pulsar
a : [ 1, 2, 3, 4 ]

a + 5
-- [ 6, 7, 8, 9 ]

a * 2
-- [ 2, 4, 6, 8 ]

a > 2
-- [ false, false, true, true ]

a and true
-- [ true, true, true, true ]
```

Auch geeignete Zuweisungsoperatoren und die übrigen regulären Operatoren folgen diesem Prinzip.

Bei Operationen zwischen zwei Tensoren müssen deren Dimensionen miteinander kompatibel sein. Andernfalls entsteht ein Fehler.

Typprüfungen mit `is` und `is not` werden nicht elementweise ausgeführt.

### 1.9.8.2 Logische Tensoroperationen

Logische Operatoren werden bei Tensoren elementweise angewendet. Die Kurzschlussauswertung skalarer logischer Operatoren wird dabei nicht auf einzelne Elemente eines Tensors übertragen.

Beide Operanden einer logischen Tensoroperation werden als vollständige Werte ausgewertet. Anschließend wird der Operator auf die jeweils korrespondierenden Elemente angewendet.

Dies gilt auch dann, wenn einzelne Elemente des linken Operanden bereits ein Ergebnis bestimmen würden, bei dem eine skalare Kurzschlussauswertung den rechten Operanden überspringen könnte.

Ein rechter Operand mit möglichen Seiteneffekten wird daher bei einer logischen Tensoroperation entsprechend den allgemeinen Auswertungsregeln vollständig ausgewertet und nicht abhängig von einzelnen Elementen des linken Tensors übersprungen.

### 1.9.8.3 Besondere mathematische Operationen

Operationen mit einer speziellen mathematischen Bedeutung werden nicht durch eine abweichende Interpretation regulärer Operatoren umgesetzt.

Stattdessen stehen dafür eigene Funktionen oder Memberfunktionen zur Verfügung.

Die konkrete Datenstruktur, Dimensionskompatibilität und speziellen mathematischen Operationen werden in [Abschnitt 2.7](../02_Datenstrukturen/07_Tensoren.md) behandelt.

## 1.9.9 Typspezifische Operatorsemantik

Die konkrete Wirkung eines Operators kann vom Typ seiner Operanden abhängen.

Die hier definierten Operatoren und allgemeinen Auswertungsregeln gelten unabhängig von einer konkreten Typimplementierung. Typabhängige Besonderheiten, zulässige Operandenkombinationen und gegebenenfalls erforderliche [Typumwandlungen](../05_Erweitert/11_Casting.md) werden in den jeweiligen Abschnitten des [Typensystems](./06_Typensystem.md) und der betreffenden Datenstrukturen festgelegt.

Insbesondere die Semantik einfacher und strikter Gleichheit sowie die Abgrenzung von Wertvergleichen und Typprüfungen richtet sich nach den Regeln des Typensystems.

Spezielle mathematische Operationen werden nicht durch eine abweichende Bedeutung regulärer Operatoren eingeführt.
