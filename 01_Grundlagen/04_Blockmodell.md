# 1.4 Blöcke und Zeilen

## 1.4.1 Allgemeines Blockmodell

Blöcke bilden die grundlegende strukturelle Einheit von Pulsar. Jeder Doppelpunkt (`:`) leitet ausnahmslos einen neuen Block ein. Auch jeder Operator, dessen Schreibweise mit `::` endet, leitet genau einen Block ein.

Die anschließende Einrückung bestimmt den Inhalt und die Verschachtelung des jeweiligen Blocks.

Für sämtliche Blöcke gelten dieselben grundlegenden syntaktischen Regeln. Ihre semantische Bedeutung richtet sich jedoch nach der jeweiligen Sprachkonstruktion.

### 1.4.1.1 Blockarten

Pulsar unterscheided grundsätzlich zwischen zwei Blockarten:

- **Wertbildende Konstruktionen:** Sie erzeugen einen Wert oder übernehmen das Ergebnis ihres Blocks. Dazu gehören insbesondere [Variablen- und Konstantendefinitionen](../03_Funktionen/02_Variablen.md), [Funktionen](../03_Funktionen/03_Funktionen.md) und Methoden, `match`, der ternäre Operator sowie `each`.
- **Kontrollflusskonstruktionen:** Sie steuern die Ausführung und deren Ablauf, erzeugen aber selbst keine implizite Rückgabe. Dazu gehören insbesondere `if` und `else`, `switch`, `try` mit `catch` und `finally` sowie Schleifenkonstruktionen wie `while` und `for`.

Diese Unterscheidung wirkt sich insbesondere auf die implizite Rückgabe und die Behandlung expliziter Rückgaben aus.

Wertbildende Konstruktionen bilden Rückgabegrenzen. [Kontrollflusskonstruktionen](../04_Kontrollfluss/01_Kontrollfluss.md) bilden dagegen keine eigenen Rückgabegrenzen und leiten explizite Rückgaben an den umschließenden wertbildenden Block weiter (propagierendes `return`).

### 1.4.1.2 Blockauswertung

Die jeweilige Konstruktion bestimmt somit die semantische Rolle ihres Blocks, nicht aber eine abweichende Blocksyntax.

Die vorangestellten `()` bestimmen, wann ein Block ausgewertet wird:

- Blöcke ohne vorangestellte `()` werden unmittelbar ausgewertet.
- Blöcke mit vorangestellten `()` werden zunächst definiert und erst durch einen entsprechenden Aufruf ausgewertet.

Beispiele:

```pulsar
x : 42

add ( a <int>, b <int> ) : a + b
```

Im ersten Beispiel wird der Block unmittelbar ausgewertet und sein Ergebnis `x` zugewiesen. Im zweiten Beispiel wird eine Funktion definiert, deren Block erst bei einem Aufruf ausgewertet wird.

### 1.4.1.3 Scope

Auch verschachtelte Blöcke und Blöcke innerhalb zusammengesetzter Datenstrukturen folgen demselben Prinzip. Es gibt keine gesonderte Blocksyntax für [Objekte](../02_Datenstrukturen/06_Objekte.md) oder andere Konstruktionen.

Jeder eröffnete Block bildet zugleich einen neuen, tieferliegenden Scope. Die Regeln für Gültigkeitsbereiche und Namensauflösung werden in [Abschnitt 1.5](./05_Scope.md) festgelegt.

## 1.4.2 Ein- und mehrzeilige Blöcke

Ein Block kann unmittelbar nach dem einleitenden Doppelpunkt einzeilig oder durch einen Zeilenumbruch mehrzeilig geschrieben werden.

Beide Schreibweisen sind semantisch gleichwertig:

```pulsar
a : 42

b :
  42
```

Die Formatierung ist grundsätzlich dem Entwickler überlassen. Es besteht keine Verpflichtung, bestimmte Sprachkonstruktionen ein- oder mehrzeilig zu schreiben. Eine kompakte Schreibweise wird grundsätzlich bevorzugt, sofern sie die Lesbarkeit nicht beeinträchtigt. Dies gilt ausdrücklich auch für Funktionen und andere Definitionen, vgl. [Abschnitt 1.13](./13_Codeformatierung.md).

Beispielsweise sind beide Schreibweisen zulässig:

```pulsar
add ( a <int>, b <int> ) <int> :
  a + b

sub ( a <int>, b <int> ) <int> : a - b
```

Die Anzahl der physischen Zeilen bestimmt weder die semantische Rolle eines Blocks noch dessen Rückgabeverhalten.

Insbesondere kann ein einzeiliger Block sowohl zu einer wertbildenden als auch zu einer Kontrollflusskonstruktion gehören. Ebenso können beide Arten beliebig komplexe verschachtelte Blöcke enthalten.

Entscheidend ist die jeweilige Sprachkonstruktion. Ein einzeiliger Schleifenrumpf wird beispielsweise nicht allein aufgrund seiner Einzeiligkeit zu einer impliziten Rückgabe.

### 1.4.2.1 Mindestinhalt eines Blocks

Jeder Block muss mindestens einen [zulässigen Ausdruck oder eine zulässige Anweisung](./10_Ausdrücke.md) enthalten. Ein Block ohne einen solchen Inhalt ist syntaktisch ungültig und verursacht einen Syntaxfehler. Leerzeilen und Kommentare gelten nicht als Blockinhalt.

Der Ausdruck `void` und die Anweisung `return` sind zulässige Blockinhalte. Ein Block muss somit keinen konkreten Wert hervorbringen, darf aber nicht vollständig leer sein.

Beispiele:

```pulsar
x : void
y : return
z : return void
```

Alle drei Beispiele sind gültig. Ein Block ohne Inhalt ist dagegen unzulässig:

```pulsar
a :
```

Wenn ausdrücklich kein Rückgabewert hervorgebracht werden soll, ist `void` die bevorzugte Schreibweise. Bei einem alleinstehenden `return` ohne Rückgabewert kann der Compiler oder Linter darauf hinweisen, dass `void` die Absicht direkter ausdrückt. Bei `return void` kann ein Hinweis auf das redundante `return` ausgegeben werden.

Solche Hinweise betreffen ausschließlich die [Codequalität](./13_Codeformatierung.md) und ändern nichts an der syntaktischen Gültigkeit der jeweiligen Schreibweise.

## 1.4.3 Blockwerte und Rückgaben

Wertbildende Konstruktionen können einen Wert aus ihrem Block übernehmen. Kontrollflusskonstruktionen erzeugen dagegen keine implizite Rückgabe.

Die Rückgabesemantik richtet sich somit nicht ausschließlich nach der Anzahl der enthaltenen Anweisungen, sondern berücksichtigt zusätzlich die semantische Rolle der jeweiligen Konstruktion.

### 1.4.3.1 Implizite Rückgabe

Ein wertbildender Block mit genau einer geeigneten Anweisung übernimmt deren Ergebnis unmittelbar als eigenen Blockwert. Der Compiler behandelt dies semantisch wie eine explizite Rückgabe.

Ein zusätzliches `return` ist dafür nicht erforderlich und wird vom Compiler als redundanter Code erkannt.

```pulsar
x : 42

add ( a <int>, b <int> ) :
  a + b

hello () : print( "Hallo Welt" )
```

Die implizite Rückgabe gilt unabhängig davon, ob die jeweilige Anweisung einen gewöhnlichen Wert oder `void` liefert.

Auch eine Definition, deren einzige Anweisung selbst einen umfangreichen Block enthält, benötigt kein zusätzliches `return`.

Kontrollflusskonstruktionen lösen diese implizite Rückgabe dagegen nicht aus. Selbst wenn ein Kontrollflussblock die einzige Anweisung eines umschließenden wertbildenden Blocks darstellt, wird er nicht automatisch zurückgegeben.

```pulsar
fn ( x <int> ) : while x > 0 : for i in 0..10 : y *: i + x
```

Die Funktion enthält ausschließlich Kontrollflusskonstruktionen. Die darin ausgeführten Zuweisungen und sonstigen Seiteneffekte bleiben vollständig erhalten. Da keine Rückgabe erfolgt, besitzt die Funktion den Rückgabewert `void`.

### 1.4.3.2 Mehrere Anweisungen

Ein wertbildender Block mit mehreren [Anweisungen](./10_Ausdrücke.md) benötigt ein explizites `return`, wenn er einen non-`void`-Wert zurückgeben soll.

Ohne ein entsprechendes `return` besitzt der Block den Wert `void`.

```pulsar
y :
  a : 1
  a++
  return --a
```

Das explizite `return` beendet den unmittelbar zugehörigen wertbildenden Block und liefert dessen Ergebnis.

Kontrollflusskonstruktionen innerhalb dieses Blocks bilden keine eigenen Rückgabegrenzen. Ein darin ausgeführtes `return` wird deshalb an den umschließenden wertbildenden Block weitergegeben.

```pulsar
x () : if true : return 42
```

Hier beendet `return 42` den Funktionsblock. Die dazwischenliegende Kontrollflusskonstruktion `if` fängt die Rückgabe nicht ab.

Die Rückgabewirkung richtet sich somit nach der nächsten umschließenden wertbildenden Blockgrenze, nicht nach der nächsten syntaktischen Blockgrenze.

### 1.4.3.3 Rückgabegrenzen und Kontrollfluss

Wertbildende Konstruktionen bilden Rückgabegrenzen. Eine explizite Rückgabe innerhalb eines solchen Blocks beendet diesen Block unmittelbar. Sie wird nicht über dessen Grenze hinaus weitergegeben.

Kontrollflusskonstruktionen bilden dagegen keine Rückgabegrenzen. Eine explizite Rückgabe innerhalb ihrer Blöcke wird durch diese Konstruktionen hindurch weitergegeben, bis eine wertbildende Blockgrenze erreicht wird.

Damit wird insbesondere zwischen dem regulären Abschluss eines inneren Blocks und einer Rückgabe aus einem übergeordneten Block unterschieden.

Beispiel:

```pulsar
while true :
  x : 42
```

Die Variablendefinition `x` ist eine wertbildende Konstruktion. Ihre implizite Rückgabe beendet ausschließlich den Block der Definition und liefert `42` an `x`.

Die umschließende `while`-Konstruktion ist dagegen eine Kontrollflusskonstruktion. Sie fängt keine Rückgabe ab und bildet selbst keine Rückgabegrenze. Da das `return` bereits innerhalb des Blocks von `x` abgeschlossen wurde, wird die Schleifenausführung anschließend regulär fortgesetzt.

Diese Unterscheidung gilt unabhängig von der Verschachtelungstiefe. Kontrollflusskonstruktionen können beliebig tief ineinander verschachtelt sein, ohne dadurch die Rückgabewirkung eines expliziten `return` zu verändern.

### 1.4.3.4 Void-Rückgaben

Eine explizite Rückgabe von `void` ist uneingeschränkt zulässig.

`void` kann außerdem dazu verwendet werden, einen Rückgabewert zu verwerfen, ohne die zugehörige Definition oder Ausführung aufzuheben.

```pulsar
void x <int>
```

Dabei wird lediglich der Rückgabewert verworfen. `x` bleibt als Integer definiert und besitzt zunächst den Wert `undefined`.

Auch eine einzeilige Funktion kann ausdrücklich auf die Übernahme eines Rückgabewerts verzichten:

```pulsar
s <int>

add ( a <int> ) : void s +:: a
```

Die Addition wird ausgeführt und ihre Seiteneffekte bleiben erhalten. Ein Ergebnis wird jedoch nicht als Funktionsrückgabewert übernommen. Die Funktion liefert `void`.

Die Definition und die allgemeine Bedeutung des Typs `void` werden im [Abschnitt 1.6](./06_Typensystem.md) behandelt.

## 1.4.4 Seiteneffekte

Der Rückgabewert eines Blocks ist unabhängig von den [Seiteneffekten](../05_Erweitert/06_Seiteneffekte.md), die während seiner Auswertung entstehen.

Seiteneffekte werden unabhängig davon ausgeführt, ob ein Block einen non-`void`-Wert oder `void` zurückgibt.

```pulsar
y, z : 0

a :
  y++
  z--

b : void y++
```

Nach der Auswertung gilt:

- `a` besitzt den Wert `void`.
- `b` besitzt den Wert `void`.
- `y` besitzt den Wert `2`.
- `z` besitzt den Wert `-1`.

Die Seiteneffekte der jeweiligen Anweisungen bleiben vollständig erhalten. Das Verwerfen eines Rückgabewerts verhindert nicht die Ausführung der zugehörigen Anweisungen.

Auch Kontrollflusskonstruktionen können innerhalb wertbildender Blöcke Seiteneffekte auslösen, ohne dadurch selbst einen Rückgabewert zu erzeugen.

## 1.4.5 Operatoren mit `::`

Operatoren, deren Schreibweise mit `::` endet, leiten ebenso wie der gewöhnliche Doppelpunkt einen Block ein.

Sie sind [besondere Operatoren](./09_Operatoren.md#191114-bedingte-zusammengesetzte-zuweisungen), die zusätzlich zur jeweiligen Operatorwirkung eine zustandsabhängige Verarbeitung des Operanden ermöglichen.

Beispiel:

```pulsar
x <int>

add ( a <int> ) : x +:: a

add( 5 )
>> x=5

add( 5 )
>> x=10
```

Der durch `::` eingeleitete Block unterliegt denselben grundlegenden Blockregeln wie jeder andere Block. Auch hier kann der Block einzeilig oder mehrzeilig sein und beliebig komplexe Anweisungen enthalten.

## 1.4.6 Zeilen und Anweisungen

Zeilen besitzen grundsätzlich keinen eigenen Wert. Es gibt keine implizite Rückgabe eines Zeilenwerts und insbesondere keine automatische Rückgabe der letzten Zeile eines Blocks.

Die Rückgabesemantik ergibt sich ausschließlich aus den Regeln für Blöcke, deren semantische Rolle und deren [Anweisungen](./10_Ausdrücke.md).

Zeilenumbrüche dienen der Formatierung und Lesbarkeit und bestimmen nicht grundsätzlich die Anzahl oder Abgrenzung syntaktischer Anweisungen.

Eigenständige Ausdrucksanweisungen sind grundsätzlich eingeschränkt. Reine Wertberechnungen und [Literale](../02_Datenstrukturen/01_Primitive.md) ohne eine ausführbare Anweisung sind nicht zulässig.

Beispiele für unzulässige eigenständige Anweisungen:

```pulsar
42
"Hans"
true

add () :
  [ 1, 2, 3 ]
  false
  5 + 40
```

[Funktions- und Methodenaufrufe](../03_Funktionen/03_Funktionen.md) sind dagegen als eigenständige Anweisungen zulässig. Auch Aufrufe über aufrufbare Variablen oder andere aufrufbare Werte sind davon umfasst.

Zuweisungen und andere entsprechende Konstruktionen, die selbst Blöcke darstellen, sind keine gewöhnlichen Ausdrucksanweisungen.

Pulsar verwendet keine Semikolons als Abschlusszeichen oder Trenner zwischen Anweisungen.

## 1.4.7 Fortgesetzte Ausdrücke

Bestimmte syntaktische Konstruktionen können über mehrere Zeilen fortgesetzt werden, ohne dadurch neue Blockebenen zu eröffnen.

Dazu gehören insbesondere:

- Mehrzeilige Ausdrücke innerhalb von Klammern `()`, `[]` und `{}`.
- Mehrzeilige Funktionsaufrufe.
- [Verkettungen](../03_Funktionen/09_Funktionsverkettung.md) über den Member-Operator `.` am Beginn einer Folgezeile.
- Mehrzeilige [Typdefinitionen](./06_Typensystem.md) innerhalb von `<>`.
- Weitere syntaktisch zusammengehörige Ausdrucksfortsetzungen.

Solche Zeilenumbrüche unterbrechen die normale Block- und Einrückungslogik nicht. Sie dienen ausschließlich der Formatierung und Fortsetzung des jeweiligen Ausdrucks.

Beispiel:

```pulsar
results <
  arr<
    int
  >
> : [
  ...a,
  ...b
]
  .filter( ... )
  .sort( ... )
  .slice( ... )
```

Die fortgesetzten Zeilen gehören weiterhin zum selben Ausdruck und eröffnen keine neuen Blockebenen.

## 1.4.8 Einrückung

Die Blockstruktur wird anhand der Einrückungstiefe bestimmt.

Für die Einrückung gelten folgende Regeln:

- Es sind ausschließlich Leerzeichen zulässig; Tabs sind ausdrücklich untersagt.
- Zwei Leerzeichen pro Ebene sind der empfohlene Standard.
- Die konkrete Anzahl der Leerzeichen pro Ebene ist frei wählbar.
- Eine neue Einrückungstiefe eröffnet eine neue Blockebene.
- Beim Verlassen eines Blocks muss exakt auf eine zuvor eröffnete Einrückungsebene zurückgekehrt werden.
- Ein Rücksprung auf eine nicht existierende Einrückungsebene verursacht einen Syntaxfehler.
- Die Verschachtelungstiefe ist unbegrenzt.

Zeilen, die einen fortgesetzten Ausdruck bilden, eröffnen keine neuen Blockebenen und unterliegen daher nicht der gewöhnlichen Blockeinrückung.

Ungültige Einrückungen, insbesondere die Verwendung von Tabs und Rücksprünge auf nicht existierende Einrückungsebenen, verursachen Syntaxfehler.

## 1.4.9 Leerzeilen und Whitespace

Pulsar unterstützt sowohl LF (`\n`) als auch CRLF (`\r\n`) als Zeilenumbruch. Beide Darstellungen sind gleichwertig und werden vom Compiler intern auf eine einheitliche Zeilenumbruchdarstellung normalisiert. Alleinstehende CR-Zeichen (`\r`) werden nicht als Zeilenumbruch unterstützt.

Vollständig leere Zeilen sind innerhalb und außerhalb von Blöcken uneingeschränkt zulässig. Sie werden bei der syntaktischen Verarbeitung ignoriert und beeinflussen weder die Blockstruktur noch die Auswertung.

Leerzeilen dürfen keinerlei Leerzeichen oder andere Whitespace-Zeichen enthalten. Bereits ein einzelnes Leerzeichen in einer ansonsten leeren Zeile verursacht einen Syntaxfehler.

Auch am Ende einer nicht leeren Zeile sind nach dem letzten Zeichen des Quelltexts keine Leerzeichen oder anderen Whitespace-Zeichen zulässig. Die unterschiedlichen Zeilenumbruchdarstellungen werden dabei als Zeilenbegrenzung behandelt und nicht als abschließende Whitespace-Zeichen der vorherigen Zeile.

vgl. [1.13 Codeformatierung](./13_Codeformatierung.md)
