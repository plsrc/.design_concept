# 1.4 Blöcke und Zeilen

## 1.4.1 Allgemeines Blockmodell

Blöcke bilden die grundlegende strukturelle Einheit von Pulsar. Jeder Doppelpunkt (`:`) leitet ausnahmslos einen neuen Block ein. Auch jeder Operator, dessen Schreibweise mit `::` endet, leitet genau einen Block ein.

Die anschließende Einrückung bestimmt den Inhalt und die Verschachtelung des jeweiligen Blocks.

Für sämtliche Blöcke gelten dieselben grundlegenden syntaktischen Regeln. Ihre semantische Bedeutung richtet sich jedoch nach der jeweiligen Sprachkonstruktion. Dabei wird grundsätzlich zwischen zwei Arten von Konstruktionen unterschieden:

### 1.4.1.1 Blockarten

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
