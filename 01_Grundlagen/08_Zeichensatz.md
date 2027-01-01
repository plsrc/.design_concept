# 1.8 Zeichensatz

## 1.8.1 Zeichenkodierung

Pulsar verwendet UTF-8 als verbindliche Zeichenkodierung für Quelldateien und als Grundlage der internen String-Repräsentation.

Alle Quelldateien müssen grundsätzlich als UTF-8 ohne Byte Order Mark (BOM) vorliegen.

Ein vorhandenes UTF-8-BOM am Anfang einer Quelldatei wird vom Compiler entfernt. In diesem Fall gibt der Compiler eine Warnung aus. Die Verwendung von BOMs wird grundsätzlich nicht empfohlen.

Die konkrete interne Speicherrepräsentation von [Strings](../02_Datenstrukturen/03_Zeichenketten.md) ist implementierungsabhängig. Das beobachtbare Verhalten muss jedoch den festgelegten UTF-8- und Unicode-Regeln entsprechen.

Andere Zeichenkodierungen werden nicht implizit verarbeitet oder konvertiert. Ihre Verarbeitung und Konvertierung erfolgt ausdrücklich über dafür vorgesehene Funktionen der Standardbibliothek.

## 1.8.2 Unicode und Codepoints

Pulsar verwendet Unicode zur Repräsentation von Textzeichen.

Ein Unicode-Codepoint bezeichnet eine eindeutige Position im Unicode-Zeichenraum. Codepoints werden üblicherweise in der Schreibweise `U+XXXX` angegeben.

Für die Verarbeitung einzelner Zeichen unterscheidet Pulsar zwischen Unicode-Codepoints und UTF-8-Bytes. Ein Codepoint kann abhängig von seinem Wert durch ein bis vier UTF-8-Bytes dargestellt werden.

Als gültige Zeichenwerte gelten ausschließlich Unicode Scalar Values. Der Bereich der reservierten Surrogate-Codepoints `U+D800` bis `U+DFFF` ist ausgeschlossen.

## 1.8.3 Zeichentyp `<char>`

Der elementare Datentyp `<char>` repräsentiert genau einen gültigen Unicode Scalar Value.

Ein Wert dieses Typs entspricht somit genau einem Unicode-Codepoint und nicht notwendigerweise einem einzelnen, vom Menschen wahrgenommenen Zeichen.

Graphemcluster, die aus mehreren Codepoints bestehen können, sind kein Bestandteil des elementaren Zeichentyps. Ihre Erkennung und Verarbeitung gehört zur weiterführenden String-Verarbeitung.

## 1.8.4 Strings und Codepoint-Verarbeitung

Ein `<string>` entspricht auf Sprachebene einer geordneten Sequenz von `<char>`-Werten und damit konzeptionell einem `<char>[]`. Jeder String enthält ausschließlich gültige UTF-8-Daten.

Die grundlegenden String-Operationen orientieren sich an dieser Sequenz:

- **Indexierung:** Der Zugriff auf eine String-Position liefert einen einzelnen `<char>`-Wert.
- **Iteration:** Die Iteration über einen String liefert nacheinander dessen einzelne `<char>`-Werte.
- **Länge:** Die normale String-Länge entspricht der Anzahl enthaltener `<char>`-Werte.
- **Zerlegung:** Die Zerlegung eines Strings auf Zeichenebene liefert ein Array vom Typ `<char>[]`.

Die konkrete interne Repräsentation und Verarbeitung von Strings bleibt implementierungsabhängig. Das beobachtbare Verhalten muss jedoch der beschriebenen Sequenzsemantik entsprechen.

Die Anzahl der `<char>`-Werte entspricht nicht zwangsläufig der Anzahl der UTF-8-Bytes oder der Anzahl der wahrgenommenen Zeichen (Graphemcluster).

## 1.8.5 Unicode-Normalisierung

Pulsar führt keine automatische Unicode-Normalisierung durch.

Die ursprüngliche Codepointfolge eines Strings bleibt unverändert erhalten. Auch dann, wenn unterschiedliche Codepointfolgen bei der Darstellung identisch oder nahezu identisch erscheinen.

Die verschiedenen Unicode-Normalisierungsformen NFC, NFD, NFKC und NFKD können ausdrücklich über Funktionen der [Standardbibliothek](../07_Ökosystem/03_Standardbibliotheken.md) angewendet werden.

## 1.8.6 Ungültige Zeichen- und Bytefolgen

Werte vom Typ `<char>` dürfen ausschließlich gültige Unicode Scalar Values enthalten. Strings müssen ausschließlich gültige UTF-8-Daten enthalten.

Beliebige Bytefolgen können unabhängig davon verarbeitet werden. Die Umwandlung einer Bytefolge in einen String setzt jedoch eine gültige UTF-8-Kodierung voraus.

Enthält eine Bytefolge ungültige UTF-8-Sequenzen, schlägt die reguläre Konvertierung fehl. Eine automatische Ersetzung ungültiger Sequenzen durch das Unicode-Ersatzzeichen `U+FFFD` findet nicht statt.

Eine alternative Konvertierung mit Ersetzungsstrategie kann ausdrücklich über Funktionen der Standardbibliothek erfolgen.

## 1.8.7 Weiterführende Zeichen- und String-Verarbeitung

Weiterführende Funktionen zur Verarbeitung von Text und Unicode werden durch die Standardbibliothek bereitgestellt.

Dazu zählen insbesondere:

- Zugriff auf die UTF-8-Bytefolge und deren Länge.
- Graphemsegmentierung und Verarbeitung von Graphemclustern.
- Unicode-Normalisierung.
- Verarbeitung und Konvertierung anderer Zeichenkodierungen.
- Konvertierung ungültiger UTF-8-Daten mit alternativen Fehler- und Ersetzungsstrategien.
