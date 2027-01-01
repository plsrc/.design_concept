# 1.11 Muster

Muster (Patterns) ermöglichen die strukturierte Prüfung von Werten anhand festgelegter Bedingungen und Datenstrukturen. Sie können einzelne Werte vergleichen, Wertebereiche und Typen prüfen sowie die Struktur zusammengesetzter Daten untersuchen.

Muster können einzeln oder in Kombination verwendet und beliebig verschachtelt werden. Sie bilden eine gemeinsame Grundlage für verschiedene Sprachkonstrukte, insbesondere [Bedingungen](../04_Kontrollfluss/02_Bedingungen.md), [Schleifen](../04_Kontrollfluss/03_Schleifen.md) und [Musterabgleiche](../04_Kontrollfluss/04_Musterabgleich.md).

## 1.11.1 Grundlagen

Ein Muster beschreibt eine Bedingung, die ein geprüfter Wert erfüllen muss. Je nach Musterart erfolgt die Prüfung anhand eines konkreten Wertes, eines Wertebereichs, eines Vergleichs, eines Typs oder einer strukturellen Eigenschaft.

Die einzelnen Musterarten können miteinander kombiniert werden. Für logische Verknüpfungen gelten die regulären Operatoren und deren festgelegte Prioritäten aus [Abschnitt 1.9](./09_Operatoren.md).

Muster selbst legen weder den [Kontrollfluss](../04_Kontrollfluss/01_Kontrollfluss.md) noch die Ausführung nach einer erfolgreichen Prüfung fest. Das jeweilige Sprachkonstrukt bestimmt, wie ein Muster verwendet und auf ein erfolgreiches oder erfolgloses Ergebnis reagiert wird.

Werte können im Rahmen der Prüfung außerdem durch Blöcke an Namen gebunden werden. Diese Bindung ist keine eigene Musterart, sondern folgt den allgemeinen [Blockregeln aus Abschnitt 1.4](./04_Blöcke_und_Zeilen.md).

## 1.11.2 Musterarten

Die folgenden Musterarten stehen als allgemeine Sprachfunktion zur Verfügung. Sie können einzeln oder in Kombination verwendet werden.

### 1.11.2.1 Wert- und Konstantenmuster

Wertmuster vergleichen den geprüften Wert mit einem konkreten Wert. Dafür können [Literale und Konstanten](../02_Datenstrukturen/01_Primitive.md) verwendet werden.

```pulsar
0
42
"Hallo"
true
```

Für den Vergleich gelten die allgemeinen Regeln der Gleichheitsprüfung.

### 1.11.2.2 Bereichsmuster

Bereichsmuster prüfen, ob der geprüfte Wert innerhalb eines festgelegten Wertebereichs liegt. Dafür wird der Bereichsoperator `..` verwendet.

```pulsar
0..9
10..99
100..999
```

Die Grenzen eines Bereichs werden entsprechend der allgemeinen [Semantik des Bereichsoperators](./09_Operatoren.md#1918-bereichsoperator) behandelt.

### 1.11.2.3 Vergleichsmuster

Vergleichsmuster ermöglichen die Prüfung anhand relationaler Vergleichsoperatoren.

```pulsar
< 0
= 0
> 0
```

Es gelten die allgemeinen [Regeln für Vergleichsoperatoren](./09_Operatoren.md#1916-vergleichsoperatoren). Auch verkettete Vergleiche sind zulässig.

### 1.11.2.4 Mitgliedschaftsmuster

Mitgliedschaftsmuster prüfen mithilfe der Operatoren `in` und `not in`, ob ein Wert in einer zusammengesetzten Datenstruktur enthalten ist.

Bei [Tupeln](../02_Datenstrukturen/05_Tupel.md), [Tensoren](../02_Datenstrukturen/07_Tensoren.md), [Arrays und Sets](../02_Datenstrukturen/04_Arrays.md) wird die Mitgliedschaft anhand der enthaltenen Elemente geprüft. Bei [Objekten](../02_Datenstrukturen/06_Objekte.md) und Maps wird geprüft, ob ein bestimmter Schlüssel vorhanden ist.

```pulsar
in ( 1, 2, 3 )
in [ 1, 2, 3 ]
in { name = "Peter", age = 42 }
in map
in set
not in [ 0, 1, 2 ]
```

Für die Mitgliedschaftsprüfung gelten die allgemeinen [Regeln der Operatoren `in` und `not in`](./09_Operatoren.md#1917-zugehörigkeits--und-typprüfungsoperatoren).

### 1.11.2.5 Logische Musterverknüpfungen

Mehrere Bedingungen können mithilfe der logischen Operatoren miteinander kombiniert werden.

```pulsar
> 0 and < 100
= 0 or = 100
not in 0..100
```

Logische Verknüpfungen können beliebig mit anderen Musterarten kombiniert und verschachtelt werden. Insbesondere können strukturelle Muster Bestandteil einer logischen Verknüpfung sein.

### 1.11.2.6 Typmuster

Typmuster prüfen, ob der geprüfte Wert einem bestimmten Typ entspricht oder nicht entspricht. Dafür werden die Typprüfungsoperatoren `is` und `is not` verwendet.

```pulsar
is <int>
is <string|char>
is not <bool>
```

Für die Typprüfung und die anschließende Typverengung gelten die Regeln aus [Abschnitt 1.6](./06_Typensystem.md).

### 1.11.2.7 Regex-Muster

Regex-Muster prüfen Zeichenketten anhand eines regulären Ausdrucks. Dafür wird die in [Abschnitt 2.8](../02_Datenstrukturen/08_Regex.md) definierte Syntax für reguläre Ausdrücke verwendet.

```pulsar
r"\d+"g
r"(.+)-([^abc]+)$"i
```

Die Prüfung erfolgt anhand des jeweiligen regulären Ausdrucks und seiner Flags.

### 1.11.2.8 Tupelmuster

Tupelmuster prüfen die Struktur und die einzelnen Positionen eines Tupels. Die Positionen werden durch Kommata getrennt und können jeweils eigene Muster enthalten.

```pulsar
( 0, 0 )
( 0, > 0 )
( is <int>, is <string> )
```

Tupelmuster können beliebig verschachtelt werden. Vgl. [Abschnitt 2.5](../02_Datenstrukturen/05_Tupel.md) zur Syntax und Verwendung von Tupeln.

### 1.11.2.9 Array- und Tensormuster

Array- und Tensormuster prüfen die Struktur und die einzelnen Positionen einer geordneten Datenstruktur. Die Elemente können jeweils eigene Muster enthalten.

```pulsar
[]
[ 1 ]
[ 1, 2 ]
[ 1, > 0 ]
```

Die Syntax gilt gleichermaßen für Arrays und Tensoren.

Details zu Arrays in [Abschnitt 2.4](../02_Datenstrukturen/04_Arrays.md) und Tensoren in [Abschnitt 2.7](../02_Datenstrukturen/07_Tensoren.md).

### 1.11.2.10 Objektmuster

Objektmuster prüfen ausgewählte Eigenschaften eines [Objekts](../02_Datenstrukturen/06_Objekte.md). Die Eigenschaften werden anhand ihrer Namen angegeben und können jeweils mit eigenen Mustern geprüft werden.

```pulsar
{ name = "Peter", age >= 18 }
{ active = true, role = "admin" }
```

Es müssen nur die ausdrücklich angegebenen Eigenschaften vorhanden sein und den jeweiligen Mustern entsprechen. Weitere Eigenschaften des Objekts werden nicht berücksichtigt.

Auch Objektmuster können beliebig verschachtelte Muster enthalten.

## 1.11.3 Auslassungen und Restoperator

Bei Tupel-, Array- und Tensormustern können einzelne Positionen ausgelassen oder verbleibende Elemente mit dem Restoperator erfasst werden.

### 1.11.3.1 Ausgelassene Positionen

Eine ausgelassene Position wird durch zwei aufeinanderfolgende Kommata `, ,` gekennzeichnet. Das entsprechende Element wird übersprungen und nicht geprüft. Seine Position innerhalb der Datenstruktur bleibt dabei erhalten.

```pulsar
( 5, , > 0 )
[ 5, , > 0 ]
```

Das erste Element muss den Wert `5` besitzen. Das zweite Element wird nicht geprüft. Das dritte Element muss größer als `0` sein.

Ausgelassene Positionen können auch innerhalb verschachtelter Strukturen verwendet werden. Die Syntax gilt gleichermaßen für Tupel, Arrays und Tensoren.

### 1.11.3.2 Restoperator

Der Restoperator `...` kann innerhalb von Tupel-, Array- und Tensormustern am Ende verwendet werden. Er erfasst die verbleibenden Elemente, ohne diese auf weitere Bedingungen zu prüfen.

```pulsar
( 5, > 0, ... )
[ 5, > 0, ... ]
```

Die ersten beiden Elemente werden geprüft. Alle weiteren Elemente werden durch `...` erfasst und bleiben ungeprüft.

Der Restoperator ist optional. Ohne ihn muss die Anzahl der Elemente exakt mit der angegebenen Musterstruktur übereinstimmen.

## 1.11.4 Verschachtelung und Kombination

Die verschiedenen Musterarten können miteinander kombiniert und beliebig verschachtelt werden.

```pulsar
( is <int>, [ > 0, ... ] )
{ active = true, score = > 0 }
[ 5, > 0 ] and is <arr<int>>
```

Für logische Verknüpfungen gelten die allgemeinen Operatoren und deren festgelegte Prioritäten aus [Abschnitt 1.9](./09_Operatoren.md). Strukturelle Muster behalten innerhalb ihrer jeweiligen Datenstruktur ihre eigene Bedeutung.
