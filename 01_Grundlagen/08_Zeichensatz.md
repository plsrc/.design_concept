# 1.8 Zeichensatz

## 1.8.1 Zeichenkodierung

Pulsar verwendet UTF-8 als verbindliche Zeichenkodierung für Quelldateien und als Grundlage der internen String-Repräsentation.

Alle Quelldateien müssen grundsätzlich als UTF-8 ohne Byte Order Mark (BOM) vorliegen.

Ein vorhandenes UTF-8-BOM am Anfang einer Quelldatei wird vom Compiler entfernt. In diesem Fall gibt der Compiler eine Warnung aus. Die Verwendung von BOMs wird grundsätzlich nicht empfohlen.

Die konkrete interne Speicherrepräsentation von Strings ist implementierungsabhängig. Das beobachtbare Verhalten muss jedoch den festgelegten UTF-8- und Unicode-Regeln entsprechen.

Andere Zeichenkodierungen werden nicht implizit verarbeitet oder konvertiert. Ihre Verarbeitung und Konvertierung erfolgt ausdrücklich über dafür vorgesehene Funktionen der Standardbibliothek.
