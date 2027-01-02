# 1.4 Blöcke und Zeilen

## 1.4.1 Allgemeines Blockmodell

Blöcke bilden die grundlegende strukturelle Einheit von Pulsar. Jeder Doppelpunkt (`:`) leitet ausnahmslos einen neuen Block ein. Auch jeder Operator, dessen Schreibweise mit `::` endet, leitet genau einen Block ein.

Die anschließende Einrückung bestimmt den Inhalt und die Verschachtelung des jeweiligen Blocks.

Für alle Blöcke gelten dieselben grundlegenden Regeln. Insbesondere bestehen keine unterschiedlichen Blocksemantiken für [Variablenzuweisungen](../03_Funktionen/02_Variablen.md), Konstanten- und [Funktionsdefinitionen](../03_Funktionen/03_Funktionen.md) oder andere Sprachkonstruktionen. Die jeweilige Konstruktion bestimmt die Bedeutung und Verwendung des Blocks, nicht aber eine abweichende Blocksyntax.
