# 1.11 Muster

Muster (Patterns) ermöglichen die strukturierte Prüfung von Werten anhand festgelegter Bedingungen und Datenstrukturen. Sie können einzelne Werte vergleichen, Wertebereiche und Typen prüfen sowie die Struktur zusammengesetzter Daten untersuchen.

Muster können einzeln oder in Kombination verwendet und beliebig verschachtelt werden. Sie bilden eine gemeinsame Grundlage für verschiedene Sprachkonstrukte, insbesondere [Bedingungen](../04_Kontrollfluss/02_Bedingungen.md), [Schleifen](../04_Kontrollfluss/03_Schleifen.md) und [Musterabgleiche](../04_Kontrollfluss/04_Musterabgleich.md).

## 1.11.1 Grundlagen

Ein Muster beschreibt eine Bedingung, die ein geprüfter Wert erfüllen muss. Je nach Musterart erfolgt die Prüfung anhand eines konkreten Wertes, eines Wertebereichs, eines Vergleichs, eines Typs oder einer strukturellen Eigenschaft.

Die einzelnen Musterarten können miteinander kombiniert werden. Für logische Verknüpfungen gelten die regulären Operatoren und deren festgelegte Prioritäten aus [Abschnitt 1.9](./09_Operatoren.md).

Muster selbst legen weder den [Kontrollfluss](../04_Kontrollfluss/01_Kontrollfluss.md) noch die Ausführung nach einer erfolgreichen Prüfung fest. Das jeweilige Sprachkonstrukt bestimmt, wie ein Muster verwendet und auf ein erfolgreiches oder erfolgloses Ergebnis reagiert wird.

Werte können im Rahmen der Prüfung außerdem durch Blöcke an Namen gebunden werden. Diese Bindung ist keine eigene Musterart, sondern folgt den allgemeinen [Blockregeln aus Abschnitt 1.4](./04_Blöcke_und_Zeilen.md).
